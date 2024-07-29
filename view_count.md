# :eyes:조회수기능 및 중복처리

## 개요

조회수는 게시글의 인기도를 알수있는 중요한기능입니다, 

기능을 구현하는것은 그다지 어렵지않지만 GET요청이 올때마다 조회수가 늘어날시

조회수 어뷰징이라던지 문제가 생길수있어서 여러가지 고민을 많이해보고 구현하였습니다.

## 테이블 설계

```sql
Table article {
  id bigint [primary key]
  author_id bigint 
  title varchar(255)
  content text
  created_at timestamp [default: `now()`]
  updated_at timestamp [default: `now()`]
  view integer [default: 0]
} 
```

article table에 view 라는 속성을 추가해서 각각의 Records 마다 unique 한 view 필드를 가질 수 있도록 하였습니다

## 쿠키설정

```java
private static final String COOKIE_NAME = "article_view";

public static void setViewCookie(HttpServletRequest request, HttpServletResponse response, Long articleId) {
        Set<Long> viewedArticleIds = getCurrentViewedArticles(request);

        viewedArticleIds.add(articleId);

        String updatedViewArticles = viewedArticleIds.stream()
                .map(String::valueOf)
                .collect(Collectors.joining(","));
        String encodedValue = Base64.getUrlEncoder().encodeToString(updatedViewArticles.getBytes());
        addCookie(response, COOKIE_NAME, encodedValue, 60*30); //쿠키 만료시간 30분으로 지정
    }

    private static Set<Long> getCurrentViewedArticles(HttpServletRequest request) {
        Set<Long> viewedArticleIds = new HashSet<>();
        Cookie[] cookies = request.getCookies();

        if (cookies == null) {
            return viewedArticleIds;
        }
        for (Cookie cookie : cookies) {
            if (COOKIE_NAME.equals(cookie.getName())) {
                String cookieValue = cookie.getValue();
                if (cookieValue != null && !cookieValue.isEmpty()) {
                    String decodedValue = new String(Base64.getUrlDecoder().decode(cookieValue));
                    viewedArticleIds.addAll(
                            Arrays.stream(decodedValue.split(","))
                                    .map(Long::parseLong)
                                    .collect(Collectors.toSet())
                    );
                }
                break;
            }
        }
        return viewedArticleIds;
    }

    public static boolean checkIfViewed(HttpServletRequest request, Long articleId) {
        Set<Long> viewedArticleIds = getCurrentViewedArticles(request);
        return viewedArticleIds.contains(articleId);
    }
```  

쿠키로 조회수 중복집계를 막기위해 메서드들을 정의하였습니다 

checkIfViewed메서드로 HttpRequest에서 쿠키를 추출해 article_view 라는 쿠키 가 있는지 검증해주는 로직을 만들었고  

setViewCookie메서드로 쿠키가없을시 쿠키를 클라이언트에게 응답해주는 로직을 만들었습니다, 

## 구현

### controller
```java
@GetMapping("/articles/{id}")
public String getArticle(HttpServletRequest request, HttpServletResponse response,
                             Model model) {
        boolean isView = CookieUtil.checkIfViewed(request,id);
        if (!isView) {
            articleService.updateView(id);
            CookieUtil.setViewCookie(request,response,id);
        }

       ...
    }
```
글하나를 읽을때 article_view이름의 쿠키가 없을시에만 조회수가 증가되고 쿠키를 셋팅되도록 만들었습니다

### 비즈니스 계층

```javq 

@Transactional
    public int updateView(Long id) {
        if (!articleRepository.existsById(id)) {
            throw new ArticleNotFoundException();
        }
        return articleRepository.updateView(id);
    }
```
조회수기능은 동시성 관련한 이슈가 있을수있으므로 @Transactional 애너테이션을 붙여 하나의 트랜잭션으로 묶어서 관리하였습니다

### 퍼시스턴스 계층

```java
@Modifying
    @Transactional
    @Query("update Article p set p.view = p.view + 1 where p.id = :id")
    int updateView(@Param("id") Long id);
```

jpa 쿼리메서드도 또한 변경감지를 통해 조회수를 증가해줄수있으나 조회수증가 기능은 read , write 두개의 쿼리를 사용하므로 동시성 문제가 발생할 가능성이 높습니다,

예를 들어, 동시에 여러 트랜잭션이 동일한 글의 조회수를 증가시키려 하면, Race Condition이 발생하여 최종 조회수가 올바르게 계산되지 않을 수 있습니다

그래서 정확한 데이터를 예측할수있도록 DB레벨에서조회수를 증가하도록 구현하였습니다


## 완료

![쿠키](https://github.com/user-attachments/assets/94783975-2427-4867-871b-d483ba1ddbc3)

이제 글을 read할시 조회수가 증가되고 쿠키를 사용자의 local에 저장해 조회수중복도 방지하였습니다


## 문제점


그러나 현재 문제점은 하나의 쿠키에 여러개의 글의 id가 저장됩니다,

그래서 쿠키를 30분으로 설정해둿지만 1번글을 읽고 29분 뒤에 2번글을 읽을시 1번글의 쿠키는 59분뒤에 삭제되서

30분마다 사용자가 글을 읽을시 1번글의 쿠키는 영원히 사라지지 않는 문제도 있을수있습니다

그렇다고 글마다 쿠키를 생성하면 한사이트에 저장할수있는 쿠키의 한계가 20개뿐이라 21번째 글부턴 조회수 중복문제가 생길수있습니다

## 트러블 슈팅

쿠키로 중복처리를 하지말고 ip나 mac 주소를 이용할까 고민도 해봣으나 그러면 db 자원을 사용해야 한다는 문제점이있엇고

Redis를 통해 캐시메모리를 사용할까도 고민해봣는데

쿠키의 만료시간을 하루의 마지막시간 - 현재시간으로 설정해두면 모든 value가 다음날 00시 이후에 초기화될수있으므로

쿠키가 사라지지않는 문제를 해결할수있다 생각하였습니다.

```java
long todayEndSecond = LocalDate.now().atTime(LocalTime.MAX).toEpochSecond(ZoneOffset.UTC);
        long currentSecond = LocalDateTime.now().toEpochSecond(ZoneOffset.UTC);
        addCookie(response, COOKIE_NAME, encodedValue, (int)(todayEndSecond-currentSecond))
```

그래서 CookieUtil 클래스의 쿠키를 셋팅해주는 setViewCookie메서드에 만료시간을 변경하였고
 
다음날 00시에 모든 쿠키가 사라져서 하루에 한번씩만 조회수가 업데이트될수 있습니다.