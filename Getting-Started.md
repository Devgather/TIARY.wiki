# 실행 방법

애플리케이션이 정상적으로 동작하려면 추가적인 설정이 필요하며, 관련 내용은 [Configuration](https://github.com/Devgather/TIARY/wiki/Configuration) 문서를 참고하세요. 다음 명령어를 실행하면 설정된 프로파일에 따라 애플리케이션이 실행됩니다:

``` sh
./gradlew bootRun --args='--spring.profiles.active=<profile>'
```

> [!TIP]
> local 프로파일의 경우 브라우저에서 [http://localhost:8080/h2-console](http://localhost:8080/h2-console)에 접속하면 데이터베이스를 확인할 수 있습니다.

| 설정 항목 | 값 |
| - | - |
| Driver Class | org.h2.Driver |
| JDBC URL | jdbc:h2:mem:tiary;MODE=MYSQL |
| User Name | sa |
| Password | |

## 프로파일

다음과 같은 프로파일을 사용할 수 있으며, 프로파일을 설정하지 않으면 local 프로파일이 기본으로 적용됩니다.

| 프로파일 | 데이터베이스 | 특징 |
| - | - | - |
| local | H2 (in-memory), Redis (embedded) | 로컬 환경 프로파일, 데이터베이스 자동 초기화, SQL 출력 활성화 |
| development | MySQL, Redis | 개발 환경 프로파일 |
| production | MySQL, Redis | 프로덕션 환경 프로파일 |

<br/>

# 빌드

다음 명령어를 실행하면 jar 파일이 빌드 되며, 결과물은 `build/libs` 디렉터리에 생성됩니다:

``` sh
./gradlew build
```

> [!TIP]
> 애플리케이션을 실행하려면 다음 명령어를 실행하세요:

``` sh
java -jar -Dspring.profiles.active=<profile> TIARY-x.y.z.jar
```