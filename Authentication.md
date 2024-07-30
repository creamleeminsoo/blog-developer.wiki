# :lock: 인증
## 개요
이번 프로젝트에서는 Spring Security와 JWT 토큰을 활용한 토큰 기반 인증을 선택했습니다. 그 이유는 다음과 같습니다:

- **서버 자원 절약**: 세션 기반 인증을 사용할 경우 서버가 사용자 상태를 계속 관리해야 하므로 서버 자원을 많이 소모합니다
- **소셜 로그인 연동**: 구글, 네이버, 카카오 등의 소셜 로그인 기능을 추가하기 용이합니다.
- **보안 강화**: 토큰을 해싱하여 암호화하므로, 토큰의 한 글자만 변경되어도 서버는 유효하지 않은 토큰으로 인식합니다.
- **사용자 경험 개선**: 토큰을 사용자 쿠키에 저장할 수 있어 불필요한 인증을 반복하지 않아도 됩니다. 이는 사용자 경험을 향상시키고, 서버에서 불필요한 인증 및 인가 과정을 줄여줍니다.

이와 같은 여러 가지 장점을 고려하여 토큰 기반 인증을 선택하였습니다.

## 문제점

그러나 토큰 기반 인증에는 몇 가지 문제점도 존재합니다:



-**토큰 탈취 위험**: 토큰이 탈취될 경우 서버는 사용자의 상태를 저장하지 않기 때문에,

 탈취된 토큰을 사용한 요청을 정상적인 사용자 요청인지 식별할 수 없습니다.




이를 해결하기 위해, AccessToken의 유효 시간을 매우 짧게 설정하고, 

유효 시간이 끝나면 refreshToken을 사용하여 새로운 AccessToken을 받는 로직을 구현하였습니다. 

이로 인해 사용자 경험이 다소 불편할 수 있지만, 보안성을 높일 수 있습니다.


## 결과

### 로그인할시 리프레쉬 토큰 발급

![로그인할시 리프레쉬 토큰 발급](https://github.com/user-attachments/assets/39a9747d-2e2d-4b03-a7df-9f30cdb300e1)

인증에 성공할 시, 서버는 쿠키로 refreshToken과 AccessToken을 전송합니다.

- **RefreshToken**: 보안이 매우 중요하므로 HTTP-Only 쿠키에 저장하여 클라이언트에서 직접 접근하지 못하도록 하였으며, 

XSS 공격을 방지할 수 있습니다.
- **AccessToken**: 유효 기간이 짧고, 클라이언트에서 매번 요청마다 사용해야 하므로 

접근이 쉬운 Local Storage에 저장했습니다.

### 리프레쉬 토큰으로 accessToken발급

![리프레쉬 토큰으로 accessToken발급](https://github.com/user-attachments/assets/85a2ccfa-eea5-430c-870d-ec43c5386348)

AccessToken의 유효 기간이 만료된 경우, 다음과 같이 새로운 AccessToken을 발급받습니다:

```java 

@PostMapping("/api/token")
    public ResponseEntity<CreateAccessTokenResponse> createNewAccessToken(@RequestBody CreateAccessTokenRequest request) {
        String newAccessToken = tokenService.createNewAccessToken(request.getRefreshToken());

        return ResponseEntity.status(HttpStatus.CREATED)
                .body(new CreateAccessTokenResponse(newAccessToken));
    } 
```

서버는 HTTP 요청 헤더에서 쿠키를 확인하여 refreshToken이 유효한지 검증하고, 유효하다면 새로운 AccessToken을 발급합니다.


![로그아웃할시 리프레쉬토큰 쿠키에서 삭제](https://github.com/user-attachments/assets/055d4ad0-19d0-4756-80d7-b0589c0531c7)


또한, 로그아웃할 때 refreshToken을 삭제하여 다시 인증을 받아야 합니다.
