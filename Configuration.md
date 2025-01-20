# Amazon Web Services

기본 프로필 사진을 제공하려면 Amazon S3 버킷의 `common/profile` 디렉터리에 `picture.png` 파일을 업로드해야 합니다. 해당 설정을 변경하고 싶다면 [Profile](https://github.com/Devgather/TIARY/blob/main/src/main/java/me/tiary/domain/Profile.java) 클래스의 `BASIC_PICTURE` 값을 수정하세요.

<br/>

# 데이터베이스

development 프로파일이나 production 프로파일을 이용하려면 데이터베이스를 먼저 생성해야 합니다. 데이터베이스 생성에 필요한 파일은 [src/main/resources/database](https://github.com/Devgather/TIARY/tree/main/src/main/resources/database)에서 확인할 수 있습니다.

> [!IMPORTANT]
> TIARY는 MySQL 데이터베이스에 최적화되어 있습니다. 다른 데이터베이스를 사용하려면 테이블 구조, 데이터베이스 드라이버, [application-development.yml](https://github.com/Devgather/TIARY/blob/main/src/main/resources/application-development.yml) 파일, [application-production.yml](https://github.com/Devgather/TIARY/blob/main/src/main/resources/application-production.yml) 파일을 수정해야 합니다.

<br/>

# Redis

development 프로파일이나 production 프로파일에서 캐싱 기능을 사용하려면 Redis를 별도로 구축해야 합니다.

> [!TIP]
> local 프로파일을 사용하는 경우 [Embedded Redis](https://github.com/codemonstur/embedded-redis)가 자동으로 실행됩니다. 만약 실행 중 SSL/TLS 오류가 발생한다면 [OpenSSL](https://www.openssl.org/)를 별도로 설치해야 합니다.

<br/>

# 환경 변수

애플리케이션이 원활하게 동작하려면 아래에 명시된 환경 변수를 설정해 주어야 합니다.

## Amazon Web Services

프로필 사진과 같은 파일들을 Amazon S3에 저장하도록 구현되었기 때문에, 관련 기능이 정상적으로 동작하려면 다음과 같은 환경 변수를 설정해 주어야 합니다.

| 환경 변수 | 기본값 | 설명 |
| - | - | - |
| AWS_ACCESS_KEY | aws-access-key | AWS 액세스 키 |
| AWS_SECRET_KEY | aws-secret-key | AWS 비밀 액세스 키 |
| AWS_S3_BUCKET | aws-s3-bucket | Amazon S3 버킷 이름 |
| AWS_STORAGE_URL | https://example.com | 파일 저장소 URL |

## 데이터베이스

development 프로파일이나 production 프로파일을 이용하는 경우, 데이터베이스를 사용하기 위해 다음과 같은 환경 변수를 설정해 주어야 합니다.

| 환경 변수 | 설명 |
| - | - |
| SPRING_DATASOURCE_URL_HOST | 데이터베이스 호스트 |
| SPRING_DATASOURCE_URL_PORT | 데이터베이스 포트 |
| SPRING_DATASOURCE_URL_DATABASE | 데이터베이스 이름 |
| SPRING_DATASOURCE_USERNAME | 데이터베이스 사용자명 |
| SPRING_DATASOURCE_PASSWORD | 데이터베이스 비밀번호 |

## Redis

Redis를 활용한 캐싱 기능을 사용하려면 다음과 같은 환경 변수를 설정해 주어야 합니다.

| 환경 변수 | 기본값 | 설명 |
| - | - | - |
| REDIS_HOST | localhost | Redis 호스트 |
| REDIS_PORT | 6379 | Redis 포트 |

## JSON Web Token

JWT를 이용하여 인증과 인가가 이루어지기 때문에, 서명을 위해 다음과 같은 환경 변수를 설정해 주어야 합니다.

| 환경 변수 | 기본값 | 설명 |
| - | - | - |
| JWT_ACCESS_TOKEN_SECRET_KEY | jwt-access-token-secret-key | 액세스 토큰 비밀 키 |
| JWT_REFRESH_TOKEN_SECRET_KEY | jwt-refresh-token-secret-key | 리프레시 토큰 비밀 키 |

## 메일

사용자가 이메일로 회원가입할 경우, 인증 메일 발송을 위해 다음과 같은 환경 변수를 설정해 주어야 합니다.

| 환경 변수 | 기본값 | 설명 |
| - | - | - |
| SPRING_MAIL_HOST | smtp.example.com | SMTP 서버 URL |
| SPRING_MAIL_PORT | 587 | SMTP 포트 |
| SPRING_MAIL_USERNAME | username@example.com | 메일 사용자명 |
| SPRING_MAIL_PASSWORD | password | 메일 비밀번호 |

## OAuth

OAuth를 통한 회원가입 및 로그인을 사용하려면 다음과 같은 환경 변수를 설정해 주어야 합니다.

| 환경 변수 | 기본값 | 설명 |
| - | - | - |
| SPRING_SECURITY_OAUTH2_CLIENT_REGISTRATION_GOOGLE_CLIENT_ID | test | 구글 OAuth 클라이언트 ID |
| SPRING_SECURITY_OAUTH2_CLIENT_REGISTRATION_GOOGLE_CLIENT_SECRET | test | 구글 OAuth 클라이언트 보안 비밀번호 |

## Spring Security

CORS 정책을 설정하기 위해 다음과 같은 환경 변수를 설정해 주어야 합니다.

| 환경 변수 | 기본값 | 설명 |
| - | - | - |
| SECURITY_CORS_ALLOWED_ORIGINS | http://localhost:8080 | CORS 허용 URL |

<br/>

# CI/CD

GitHub Actions를 이용하여 CI/CD를 수행하려면 아래에 명시된 설정을 해주어야 합니다.

## Amazon Web Services

Amazon ECR과 Amazon ECS를 통해 배포하도록 설정되어 있으므로, 배포 이전에 해당 AWS 환경을 먼저 구성해야 합니다. 또한 개발 환경과 프로덕션 환경이 분리되어 있으므로, GitHub에서 `development`와 `production` 배포 환경을 만들고 다음과 같은 Secrets를 각각 생성해 주어야 합니다.

| 비밀 이름 | 설명 |
| - | - |
| AWS_ACCESS_KEY_ID | AWS 액세스 키 |
| AWS_SECRET_ACCESS_KEY | AWS 비밀 액세스 키 |
| AWS_REGION | AWS 리전 |
| AWS_ECR_REPOSITORY | Amazon ECR 리포지토리 이름 |
| AWS_ECR_IMAGE_TAG | 도커 이미지 태그 |
| DOCKERFILE | 도커 파일 경로 |
| AWS_ECS_CLUSTER | Amazon ECS 클러스터 이름 |
| AWS_ECS_SERVICE | Amazon ECS 서비스 이름 |
| AWS_ECS_TASK_DEFINITION | Amazon ECS 작업 정의 이름 |

> [!TIP]
> 배포에 사용되는 기본 도커 파일은 [docker](https://github.com/Devgather/TIARY/tree/main/docker) 디렉터리에서 확인할 수 있습니다.

## SonarQube

main, develop, feature-* 브랜치에 Push나 Pull Request가 발생하였을 경우, SonarQube를 통해 정적 분석을 수행하도록 설정되어 있습니다. 해당 기능을 사용하려면 먼저 GitHub에 다음과 같은 Secrets를 생성하고, [build.gradle](https://github.com/Devgather/TIARY/blob/main/build.gradle) 파일의 `sonarqube` 속성을 프로젝트 환경에 맞게 수정해야 합니다.

| 비밀 이름 | 설명 |
| - | - |
| SONAR_TOKEN | SonarQube 토큰 |