# :eyes:조회수기능 및 중복처리

## 개요

조회수는 게시글의 인기도를 알수있는 중요한기능입니다, 

기능을 구현하는것은 그다지 어렵지않지만 GET요청이 올때마다 조회수가 늘어날시

조회수 어뷰징이라던지 문제가 생길수있어서 여러가지 고민을 많이해보고 구현하였습니다.

## 설계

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

먼저 article table에 view 라는 속성을 추가해서 각각의 Records 마다 unique 한 view 필드를 가질 수 있도록 하였습니다

## 구현

먼저   
