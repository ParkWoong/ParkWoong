# Backend Engineering

Java와 Spring 기반 기술 예제, API 연동 프로젝트를 주제별로 정리했습니다.

## Skills

| 분야 | 기술 |
| --- | --- |
| 언어 | Java · JavaScript · SQL |
| 프레임워크·라이브러리 | Spring Boot · Spring MVC · Spring WebFlux · JPA · MyBatis |
| DB·캐시 | Oracle · MySQL · Redis · Ehcache |
| 컨테이너·플랫폼 | Docker · Kubernetes · OpenShift (OCP) |
| 인증·API Gateway | Red Hat SSO · OAuth 2.0 · JWT · 3scale API Gateway |
| 기타 | SFTP · GitLab · GitHub · SVN · Jenkins |

## Certifications

정보처리기사 · SQLD · 리눅스마스터 2급 · JLPT N1 · TOEIC Speaking AL

## Languages

한국어 (Native) · 일본어 (Advanced) · 영어 (Intermediate)

## Projects

기술 예제 저장소에는 프로젝트 구조, 실행 방법, 테스트 API를 정리했습니다.
전체 내용을 화면과 API 예시로 살펴보려면 [백엔드 포트폴리오](https://github.com/ParkWoong/backend-portfolio)를 참고할 수 있습니다.

### DB·캐시

| 저장소 | 핵심 내용 |
| --- | --- |
| [spring-mybatis-dual-pool-test](https://github.com/ParkWoong/spring-mybatis-dual-pool-test) | MyBatis 업무·로그 HikariCP 풀 분리 |
| [spring-mybatis-test](https://github.com/ParkWoong/spring-mybatis-test) | MyBatis 조회와 로그 저장 |
| [spring-jpa-json-converter-test](https://github.com/ParkWoong/spring-jpa-json-converter-test) | JPA Map 필드의 JSON 변환 |
| [spring-ehcache-test](https://github.com/ParkWoong/spring-ehcache-test) | JPA 엔티티의 Ehcache 적용 |
| [spring-config-cache-test](https://github.com/ParkWoong/spring-config-cache-test) | DB 설정값의 메모리 캐시와 갱신 |
| [spring-webclient-redis-token-filter-test](https://github.com/ParkWoong/spring-webclient-redis-token-filter-test) | Redis 토큰 재사용과 WebClient 필터 |

### 인증·데이터 변환·HTTP 연계

| 저장소 | 핵심 내용 |
| --- | --- |
| [spring-oauth2-token-request-test](https://github.com/ParkWoong/spring-oauth2-token-request-test) | OAuth 2.0 토큰 요청 폼 구성 |
| [java-jwt-validation-test](https://github.com/ParkWoong/java-jwt-validation-test) | JWT 서명과 만료 검증 |
| [java-json-mapping-test](https://github.com/ParkWoong/java-json-mapping-test) | Java 객체와 JSON 변환 |
| [spring-http-proxy-test](https://github.com/ParkWoong/spring-http-proxy-test) | Spring MVC HTTP 요청 전달 |

### 웹 요청 처리

| 저장소 | 핵심 내용 |
| --- | --- |
| [spring-mvc-body-filter-test](https://github.com/ParkWoong/spring-mvc-body-filter-test) | Servlet 요청·응답 본문 재사용 |
| [spring-mvc-exception-handler-test](https://github.com/ParkWoong/spring-mvc-exception-handler-test) | MVC 공통 오류 응답 |
| [spring-bean-validation-test](https://github.com/ParkWoong/spring-bean-validation-test) | 요청 DTO의 커스텀 검증 |
| [spring-webflux-filter-test](https://github.com/ParkWoong/spring-webflux-filter-test) | WebFlux 요청 추적과 기록 필터 |
| [spring-webflux-error-handler-test](https://github.com/ParkWoong/spring-webflux-error-handler-test) | WebFlux 공통 오류 응답 |

### 자동화·외부 연동

| 저장소 | 핵심 내용 |
| --- | --- |
| [spring-async-audit-test](https://github.com/ParkWoong/spring-async-audit-test) | 비동기 요청 감사 로그 |
| [spring-scheduling-test](https://github.com/ParkWoong/spring-scheduling-test) | `@Scheduled` 정기 작업과 실행 상태 API |
| [spring-slack-notification-test](https://github.com/ParkWoong/spring-slack-notification-test) | Slack Incoming Webhook 알림 |
| [spring-webflux-sftp-test](https://github.com/ParkWoong/spring-webflux-sftp-test) | SFTP 파일 업로드·다운로드 |

### 기타 저장소

[byPassWebFlux](https://github.com/ParkWoong/byPassWebFlux) ·
[test_webflux](https://github.com/ParkWoong/test_webflux) ·
[coading_test](https://github.com/ParkWoong/coading_test)

### 서비스·API 실험

| 저장소 | 핵심 내용 |
| --- | --- |
| [upbit](https://github.com/ParkWoong/upbit) | 시장 데이터 조회, JWT 인증, 주문 응답과 거래 이력 저장 |
| [binance](https://github.com/ParkWoong/binance) | REST·WebSocket 시세 처리와 Telegram 알림 |
