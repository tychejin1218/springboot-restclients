# springboot-restclients

Spring에서 외부 API를 호출하는 세 가지 방법을 비교한 예제입니다.
폴더마다 독립된 Gradle 프로젝트이고, 자세한 설명은 각 폴더의 README에 있습니다.

| 폴더 | 내용 | 환경 |
|---|---|---|
| [springboot-resttemplate](springboot-resttemplate) | RestTemplate으로 HTTP 요청 | Spring Boot 3.3 · JDK 17 |
| [springboot-restclient](springboot-restclient) | RestClient로 HTTP 요청, 타임아웃 설정 | Spring Boot 3.4 · JDK 17 |
| [springboot-httpinterface](springboot-httpinterface) | HttpInterface로 인터페이스 선언만으로 HTTP 요청 | Spring Boot 3.3 · JDK 17 |

## 실행

각 폴더에서 테스트를 실행해 동작을 확인합니다.

```bash
./gradlew test
```
