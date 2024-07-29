# :camera: 이미지 기능
## 개요

이미지 업로드 및 관리는 웹서비스에서 중요한 기능중 하나라고 생각하므로 이미지 업로드 조회및 삭제를 구현하였습니다,

추후 이 서비스를 AWS등 클라우딩서비스에서 배포를 한다면 S3같은 파일 스토리지 서비스를 이용할것이고

현재는 제 로컬 파일시스템에 클라이언트가 업로드한 이미지를 저장해서 관리하였습니다.


## 테이블 설계

```sql
Table articleImage {
  id bigint [primary key]
  article_id bigint [not null, foreign key references article(id)]
  url varchar(255) [not null]
}

```

article테이블에 만약 이미지관련 속성을 넣지않고 새롭게 articleImage라는 테이블을 정의해 일대다 관계를 맺게 만들어주고
article을 읽을때 조인을하도록 설계하였습니다.

## 구현

### Controller

먼저 계층간 이미지파일을 전달해줄 dto를 만들었고

```java
public class ArticleImageUpload {
    @NotNull
    @Size(min = 1, message = "최소 하나 이상의 이미지를 업로드해야 합니다.")
    private List<MultipartFile> images;
}
``` 
java bean validation으로 최소한 하나의 파일을 업로드하도록 값 검증을 했습니다, 만약 이걸 안하면


빈파일을 업로드해서 서버 파일시스템에 저장되는 문제점이있엇습니다


```java
@PostMapping("/api/articles/image")
    public ResponseEntity<String> addArticleImage(@ModelAttribute @Validated ArticleImageUpload imageUpload, @RequestParam("articleId") Long articleId) {
        List<MultipartFile> images = imageUpload.getImages();
        for (MultipartFile image : images) {
            if (image.isEmpty()) {
                return ResponseEntity.badRequest().body("빈 파일은 업로드할 수 없습니다.");
            }
        }
        articleService.saveArticleImages(images, articleId);
        return ResponseEntity.status(HttpStatus.CREATED).build();
    }
``` 

controller 메서드에서도 개별적인 파일이 실제로 비어있진않은지 추가적으로 확인한뒤 

### 비즈니스 계층

``` java
public void saveArticleImages(List<MultipartFile> images, Long articleId) {
        Article article = articleRepository.findById(articleId).orElseThrow(ArticleNotFoundException::new);
        authorizeArticleAuthor(article);
        if (images != null && !images.isEmpty()) {
            for (MultipartFile file : images) {
                UUID uuid = UUID.randomUUID();
                String imageFileName = uuid + "_" + file.getOriginalFilename();
                File destinationFile = new File(uploadFolder + imageFileName);

                try {
                    file.transferTo(destinationFile);
                } catch (IOException e) {
                    throw new RuntimeException(e);
                }

                ArticleImage articleImage = ArticleImage.builder()
                        .url("/articleImages/" + imageFileName)
                        .article(article)
                        .build();

                imageRepository.save(articleImage);
            }
        }
    }
```
서버에 저장할 파일명을 uuid를 통해 랜덤값과 실제파일네임을 합쳐서 지정한뒤

지정한 파일시스템 url에 저장하고 articleImage 테이블에 url은 "/articleImages/" + imageFileName 로 저장하도록 만들었습니다

나중에 이미지를 가져올땐 "/articleImages/"를 실제 디렉터리 url로 변환시킬 예정입니다.

### 마무리

``` HTML
<img th:each="image : ${article.images}"
                             th:src="@{/articleImages/{filename}(filename=${image.filename})}"
                             class="img-thumbnail"
                             alt="Article Image">
```

사용자에게 이미지를 랜더링해주기위해 article.html을 읽을시 클라이언트에서 자동으로 엔드포인트에 요청을 보내게 만들고

이미지를 제공하는 엔드포인트는 다음과 같습니다:
``` java
@GetMapping("/articleImages/{filename}")
    @ResponseBody
    public ResponseEntity<Resource> serveFile(@PathVariable("filename") String filename) {
        try {
            Path imageDir = Paths.get(imageDirPath);
            Path file = imageDir.resolve(filename).normalize();
            Resource resource = new FileSystemResource(file.toFile());

            if (resource.exists() && resource.isReadable()) {
                String contentType = Files.probeContentType(file);
                if (contentType == null) {
                    contentType = "application/octet-stream";
                }
                HttpHeaders headers = new HttpHeaders();
                headers.setContentType(MediaType.parseMediaType(contentType));
                return new ResponseEntity<>(resource, headers, HttpStatus.OK);
            } else {
                return new ResponseEntity<>(HttpStatus.NOT_FOUND);
            }
        } catch (IOException e) {
            e.printStackTrace();
            return new ResponseEntity<>(HttpStatus.INTERNAL_SERVER_ERROR);
        }
    } 
``` 

이 메서드는 파일 이름을 바탕으로 파일 시스템에서 파일을 찾아 클라이언트에게 제공합니다. 파일이 존재하고 읽을 수 있다면, 해당 파일을 Resource 객체로 반환합니다. 파일이 존재하지 않거나 읽을 수 없으면 404 Not Found 상태 코드를 반환하고, 예외가 발생하면 500 Internal Server Error 상태 코드를 반환합니다.

![화면 캡처 2024-07-20 134150](https://github.com/user-attachments/assets/8ea7cfb2-ed6c-4b38-873b-8fb9ec94e8c2)



## 문제점

만약 클라이언트에서 용량이 너무 큰 이미지파일을 보내면 서버에 부담을 줄수있으나 현재 파일 크기제한 같은 설정이 되어있지않고

업로드된 파일형식이 실제로 이미지파일인지 알수없어서 그것을 검증해야합니다

## 트러블 슈팅

 
파일을 파일시스템에 저장하기전 확장자가 PNG 또는 JPEG 인 파일만 업로드할수있도록 검증하는 로직을 만들었습니다

```java
public void saveArticleImages(List<MultipartFile> images, Long articleId) {
        Article article = articleRepository.findById(articleId).orElseThrow(ArticleNotFoundException::new);
        authorizeArticleAuthor(article);
        if (images != null && !images.isEmpty()) {
            for (MultipartFile file : images) {
                if (!isValidImageFile(file)) { // 추가된 부분
                    throw new IllegalArgumentException("PNG또는 JPEG 확장자파일만 업로드 가능합니다");
                }
                UUID uuid = UUID.randomUUID();
                String imageFileName = uuid + "_" + file.getOriginalFilename();
                File destinationFile = new File(uploadFolder + imageFileName);

                try {
                    file.transferTo(destinationFile);
                } catch (IOException e) {
                    throw new RuntimeException(e);
                }

                ArticleImage articleImage = ArticleImage.builder()
                        .url("/articleImages/" + imageFileName)
                        .article(article)
                        .build();

                imageRepository.save(articleImage);
            }
        }
    }
public boolean isValidImageFile(MultipartFile file) {
        String contentType = file.getContentType();
        return contentType.equals(MediaType.IMAGE_JPEG_VALUE) || contentType.equals(MediaType.IMAGE_PNG_VALUE);
    }
```

이제 파일을 저장할땐 이미지파일이 아닐경우 예외를 발생시키고 PNG , JPEG 확장자만 업로드 할수있도록 변경하였습니다.

![텍스트문서 업로드 실패](https://github.com/user-attachments/assets/ad4fb847-1507-4706-b9ab-91b678b198a8)


그 다음 너무 큰 용량의 파일을 업로드 할수없도록 설정을 변경시켜야하는데 왠만한 이미지파일은 10~20kb고 

고해상도나 압축되지않은 jpeg확장자 파일같은 경우라도 2MB를 넘진않겟다 생각해서 2MB의 파일업로드 제한을 설정해뒀습니다.


```java 
@Configuration
public class AppConfig {

    @Bean
    public MultipartConfigElement multipartConfigElement() {
        MultipartConfigFactory factory = new MultipartConfigFactory();
        factory.setMaxFileSize(DataSize.ofMegabytes(2));
        factory.setMaxRequestSize(DataSize.ofMegabytes(2));
        return factory.createMultipartConfig();
    }
}

```

Spring Boot 에선 MultipartConfigElement 라는것을 사용하면 파일업로드의 크기를 제한할수있단것을 배워

설정해두었고 이설정으로 인해 서블릿 컨테이너가 파일업로드 요청하기전에 2MB이상의 파일인지 아닌지 처리 할수있어

문제점을 해결했습니다 
