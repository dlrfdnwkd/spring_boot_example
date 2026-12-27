<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/banner-dark.svg">
  <img src="docs/images/banner-light.svg" alt="스프링 부트 연습. MyBatis와 JPA를 한 프로젝트에서 함께. Java · Spring Boot · MySQL" width="100%">
</picture>

# 스프링 부트 연습

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![JPA](https://img.shields.io/badge/JPA-59666C?style=flat-square&logo=hibernate&logoColor=white) ![MyBatis](https://img.shields.io/badge/MyBatis-B22222?style=flat-square)

스프링 부트로 API를 만들며 **MyBatis와 JPA를 한 프로젝트에서 함께** 써 본 예제입니다. 2021년에 만들었습니다.

## 해 본 것

| 메서드 | 주소 | 연습한 것 |
|---|---|---|
| `GET` | `/` | JSP 화면 보여 주기 |
| `GET` | `/todo/counter` | JSON 응답 |
| `POST` | `/todo/title` | 요청 값 받기 |
| `POST` | `/todo/status` | 응답 상태 코드 정하기 |
| `POST` | `/user/findByName`, `/user/find` | 사용자 조회 |
| `GET` | `/user/readUsers` | 사용자 목록 조회 |

## 버전
Spring Boot 2.5.2, Java 1.8, MyBatis 스타터 2.2.0, Swagger 2.9.2, MySQL 8.0.25, JSTL 1.2

## 실행
MySQL에 `testspringboot` 데이터베이스를 만들고, `src/main/resources/application.properties`의 접속 정보를 자신의 환경에 맞게 바꿉니다.

```bash
cd springbootexample
./mvnw spring-boot:run
```

## 알아 둘 점
당시 버전을 그대로 둔 학습 기록입니다. Spring Boot 2.5는 지원이 끝났으므로 새 프로젝트의 바탕으로 쓰지 않습니다.
