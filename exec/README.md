# Mango 포팅 메뉴얼

날짜: 2025/09/25
공개여부: No

# 💡개발환경

## 🔧백엔드

- **Java**: OpenJDK 21
- **Spring Boot**: 3.5.5
- **Spring Framework**: Data JPA, MongoDB, Redis, Web, WebSocket, Security, Validation
- **JWT**: JJWT 0.13.0
- **Hibernate Spatial**: 7.1.0.Final
- **JTS Core**: 1.20.0
- **Firebase Admin SDK**: 9.2.0
- **Springdoc OpenAPI**: 2.2.0

## 📱앱

- **React Native**: 0.79.6
- **React**: 19.0.0
- **Expo SDK**: ~53.0.22
- **TypeScript**: ~5.8.3
- **Navigation**: React Navigation 7.x
- **State Management**: Zustand 5.0.8
- **HTTP Client**: Axios 1.11.0
- **Maps**: @mj-studio/react-native-naver-map 2.6.2
- **UI**: NativeWind 4.1.23 (Tailwind CSS)

## 🌐랜딩페이지

- **React**: 19.1.1
- **TypeScript**: ~5.8.3
- **Vite**: 7.1.2
- **Tailwind CSS**: 4.1.13
- **React Router**: 7.9.1
- **Chart.js**: 4.5.0

## 🤖AI

- **FastAPI**: 0.116.1
- **Uvicorn**: 0.35.0
- **NumPy**: 2.3.3
- **Pandas**: 2.3.2
- **Pydantic**: 2.11.0

## 🗄️DB

- **MySQL**: 8.4.3
- **MongoDB**: 6.0.16
- **Redis**: latest

## 🚀Infra

- **Docker**: 26.1.4
- **Docker Compose**: 2.27.0
- **Jenkins**: LTS
- **Node.js**: 22.x
- **Prometheus**: latest
- **Grafana**: latest

# 💡환경변수 설정

## 백엔드 `application.yml`

```groovy
spring:
  application:
    name: Backend
  profiles:
    active: ${SPRING_PROFILES_ACTIVE}
server:
  port: 8080
management:
  endpoints:
    web:
      exposure:
        include: health,info,prometheus
external:
  api:
    base-url: https://j13a408.p.ssafy.io
---

# ## local 프로필 설정

spring:
  config:
    activate:
      on-profile: local
  sql:
    init:
      mode: always
  datasource:
    driver-class-name: com.mysql.cj.jdbc.Driver
    url: jdbc:mysql://localhost:${MYSQL_HOST_PORT}/${MYSQL_DATABASE}?serverTimezone=UTC&characterEncoding=UTF-8
    username: ${MYSQL_USER}
    password: ${MYSQL_PASSWORD}
  jpa:
    hibernate:
      ddl-auto: update
    properties:
      hibernate:
        dialect: org.hibernate.dialect.MySQLDialect
        format_sql: true
        show_sql: true
    defer-datasource-initialization: true

  data:
    mongodb:
      uri: mongodb://${MONGO_DB_USER}:${MONGO_DB_PASSWORD}@localhost:${MONGO_HOST_PORT}/${MONGO_DB_NAME}?authSource=admin
    redis:
      host: localhost
      port: ${REDIS_HOST_PORT}
logging:
  level:
    org.springframework.data.mongodb.core.MongoTemplate: DEBUG

upload:
  dir: C:/ssafy/dev/uploads
  base-url: http://localhost:8080/api/v1/photos/

custom:
  service:
    url: "http://localhost:8080/"

springdoc:
  api-docs:
    enabled: true
  swagger-ui:
    enabled: true
    path: /api/v1/swagger-ui

jwt:
  secret: ${JWT_SECRET}
  expiration: ${JWT_EXPIRATION}

firebase:
  type: ${FCM_TYPE}
  project-id: ${FCM_PROJECT_ID}
  private-key-id: ${FCM_PRIVATE_KEY_ID}
  private-key: ${FCM_PRIVATE_KEY}
  client-email: ${FCM_CLIENT_EMAIL}
  client-id: ${FCM_CLIENT_ID}
  auth-uri: ${FCM_AUTH_URI}
  token-uri: ${FCM_TOKEN_URI}
  auth-provider-x509-cert-url: ${FCM_AUTH_PROVIDER_X509_CERT_URL}
  client-x509-cert-url: ${FCM_CLIENT_X509_CERT_URL}
  universe-domain: ${FCM_UNIVERSE_DOMAIN}

---

spring:
  config:
    activate:
      on-profile: dev
  sql:
    init:
      mode: always
  datasource:
    url: jdbc:mysql://${MYSQL_CONTAINER_NAME}:3306/${MYSQL_DATABASE}?serverTimezone=UTC&characterEncoding=UTF-8
    username: root
    password: ${MYSQL_ROOT_PASSWORD}
    driver-class-name: com.mysql.cj.jdbc.Driver
  jpa:
    hibernate:
      ddl-auto: update
    properties:
      hibernate:
        dialect: org.hibernate.dialect.MySQLDialect
        format_sql: false
        show_sql: false
    defer-datasource-initialization: true

  data:
    mongodb:
      uri: mongodb://${MONGO_DB_USER}:${MONGO_DB_PASSWORD}@${MONGO_CONTAINER_NAME}:27017/${MONGO_DB_NAME}?authSource=admin
    redis:
      host: ${REDIS_CONTAINER_NAME}
      port: 6379
      password: ${REDIS_PASSWORD}
logging:
  level:
    root: INFO

upload:
  dir: /app/uploads/dev/
  base-url: https://j13a408.p.ssafy.io/dev/api/v1/photos/
custom:
  service:
    url: ${BACKEND_URL}

jwt:
  secret: ${JWT_SECRET}
  expiration: ${JWT_EXPIRATION}

springdoc:
  api-docs:
    enabled: true
    path: /api/v1/api-docs
  swagger-ui:
    enabled: true
    path: /api/v1/swagger-ui

firebase:
  type: ${FCM_TYPE}
  project-id: ${FCM_PROJECT_ID}
  private-key-id: ${FCM_PRIVATE_KEY_ID}
  private-key: ${FCM_PRIVATE_KEY}
  client-email: ${FCM_CLIENT_EMAIL}
  client-id: ${FCM_CLIENT_ID}
  auth-uri: ${FCM_AUTH_URI}
  token-uri: ${FCM_TOKEN_URI}
  auth-provider-x509-cert-url: ${FCM_AUTH_PROVIDER_X509_CERT_URL}
  client-x509-cert-url: ${FCM_CLIENT_X509_CERT_URL}
  universe-domain: ${FCM_UNIVERSE_DOMAIN}
server:
  servlet:
    context-path: /dev
  forward-headers-strategy: framework
---

spring:
  config:
    activate:
      on-profile: prod
  datasource:
    url: jdbc:mysql://${MYSQL_CONTAINER_NAME}:${MYSQL_HOST_PORT}/${MYSQL_DATABASE}?serverTimezone=UTC&characterEncoding=UTF-8
    username: ${MYSQL_USER}
    password: ${MYSQL_PASSWORD}
    driver-class-name: com.mysql.cj.jdbc.Driver
  jpa:
    hibernate:
      ddl-auto: update
    properties:
      hibernate:
        dialect: org.hibernate.dialect.MySQLDialect
        format_sql: false
        show_sql: false

  data:
    mongodb:
      uri: mongodb://${MONGO_DB_USER}:${MONGO_DB_PASSWORD}@${MONGO_CONTAINER_NAME}:${MONGO_HOST_PORT}/${MONGO_DB_NAME}?authSource=admin
    redis:
      host: ${REDIS_CONTAINER_NAME}
      port: ${REDIS_HOST_PORT}
      password: ${REDIS_PASSWORD}
logging:
  level:
    org.springframework.data.mongodb.core.MongoTemplate: WARN
    org.hibernate.sql: warn

upload:
  dir: /app/uploads/prod/
  base-url: https://j13a408.p.ssafy.io/api/v1/photos/
custom:
  service:
    url: ${BACKEND_URL}

jwt:
  secret: ${JWT_SECRET}
  expiration: ${JWT_EXPIRATION}

springdoc:
  api-docs:
    enabled: true
    path: /api/v1/api-docs
  swagger-ui:
    enabled: true
    path: /api/v1/swagger-ui

firebase:
  type: ${FCM_TYPE}
  project-id: ${FCM_PROJECT_ID}
  private-key-id: ${FCM_PRIVATE_KEY_ID}
  private-key: ${FCM_PRIVATE_KEY}
  client-email: ${FCM_CLIENT_EMAIL}
  client-id: ${FCM_CLIENT_ID}
  auth-uri: ${FCM_AUTH_URI}
  token-uri: ${FCM_TOKEN_URI}
  auth-provider-x509-cert-url: ${FCM_AUTH_PROVIDER_X509_CERT_URL}
  client-x509-cert-url: ${FCM_CLIENT_X509_CERT_URL}
  universe-domain: ${FCM_UNIVERSE_DOMAIN}
```

## 프로메테우스 `prometheus.yml`

```groovy
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'spring-boot-local'
    static_configs:
      - targets: ['host.docker.internal:8080']
    metrics_path: '/actuator/prometheus'
    scrape_interval: 15s
```

## 백엔드(로컬) `.env`

```groovy
SERVICE_NAME=mango
SPRING_PROFILES_ACTIVE=local

#BACKEND
BACKEND_URL=http://localhost:8080/
JWT_SECRET=bXlfcMV3LS7m58dnF7Asl4sfgigkdosPamAS91sap0JBA59mb3Jfand0
JWT_EXPIRATION=86400000 # 1 day

# MySQL
MYSQL_VERSION=8.4.3
MYSQL_CONTAINER_NAME=${SERVICE_NAME}-mysql
MYSQL_HOST_PORT=3306
MYSQL_DATABASE=${SERVICE_NAME}_db
MYSQL_USER=${SERVICE_NAME}_user
MYSQL_PASSWORD=${SERVICE_NAME}_local_pw!
MYSQL_ROOT_PASSWORD=${SERVICE_NAME}_root_pw!

# MongoDB
MONGO_VERSION=6.0.16
MONGO_CONTAINER_NAME=${SERVICE_NAME}-mongodb
MONGO_HOST_PORT=27017
MONGO_DB_NAME=${SERVICE_NAME}
MONGO_DB_USER=${SERVICE_NAME}_user
MONGO_DB_PASSWORD=${SERVICE_NAME}_local_pw!

# Redis
REDIS_VERSION=latest
REDIS_CONTAINER_NAME=${SERVICE_NAME}-redis
REDIS_HOST_PORT=6379

# Firebase Cloud Messaging (FCM)
FCM_TYPE=service_account
FCM_PROJECT_ID=mango-f9133
FCM_PRIVATE_KEY_ID=9d040a31cf6996baa8953833e603c14e70979b58
FCM_PRIVATE_KEY=-----BEGIN PRIVATE KEY-----\nMIIEvgIBADANBgkqhkiG9w0BAQEFAASCBKgwggSkAgEAAoIBAQCsbLcitI9MZADa\nUyIEjSApz8jXqU/npR2ZTrcjGj0lb5/fZY6dkOd7qpvdZN6tF4lB0GrbQfNOgSLi\nGdszk8tgAPdVb685Rpv68/4gIbX+OSajuw9DPCS3CsPRTFZVRvZwLQLkQETfic3e\nrSU/y6RjG0AGtg87Qsg9+8i1fbxAshiN/P5qzIyFKgqxRzwQyrH4nbewfk+n6mXd\nYXYiQh3uuEORP11o4g4FLe4uC8Ol36y0NYYQP8njlWr8ct0m4MehGb09cbNu9Ww4\n94JG5K8xBd0k7gZPBw8KYXCFmJwkAxUgeEKFBYQDzzJCMKlp0Bojmk4+tU8SX9QJ\nU09wEwrJAgMBAAECggEAFENdzacmNLDcmsvB8oKlS39Jl/KkBdHqkGg8RH9NEqJe\nHvJVQst922jZkrihJKVgnN/sluIsFkc90rrS1GpjhbTyBtPZEKRC03NWI5o37u2c\nzrQT30UTqYE13FnExuvP2ASqKNSBY5B90FP3zdoAR8yy3GG2mN0dzDmpRORHDzEi\nxTcBQPfR8WFDYbvnjHwUtbVrs+aGoFlgq2uDNheGJLvEZJUhTGop/PdmwDBeQeFE\nLfat4Vwgk7HutlT+drv0/upvs8vq0raQNHVNrkYVMxzKepuCVipj35hiK65dta7m\nFM3/L9IL/w24EyjaVAXlP8irYcddc76yCcsvwgAGCwKBgQDcXbvHf6fhrYerDHOt\nfRwilScEeV4FyYHzelPHTUSa07nbjKzyzJxFr1dX5dfoY957c+MGWWLD6GEN99VW\ngaMKX4CwCjMm5Df5kKZHyDHTh28e4mkKAWwthOKXnbLAZ15ky51KzcgRAlt2lXqp\n24Mv+wQWdXrTEfwpLZGCUivJRwKBgQDITmYVPjGM5JzbvFEVyPtJFv+5fgoEg7oN\nl2HHQ71kYlrgy9JHGrV2drWmtcl9CiVgXX55OGlX3ZJh6uGxzGvbJzx1+lXg8S4s\nsc6Ehr0+/us2DOqtFWmp/EKqQi827Q7ALJE41jSQXmzPQwwMaY79b8gTgfCGnLTp\nDHSecuWTbwKBgQCO4Mdrpj03ecfJA53NEp03XvWZVQe9QNXdA6dmRZcBu915mFBa\nbIe2NuWuu/utVXNfH9hGuZXr57Nl1xafrBYGF73cZgCcasRQL5VgXVDREbLel3X7\nYsi9CrfQDhNj5KGzQMGPSrU5MgoTbP/HOehpJ5uS5EDqsXKJUF5T3Os+6QKBgQCT\nWrlWX05sa7HJJJwx/ox9lGHDv6j28UDpxrezs22cb46TWN30WP2tjF7NqWX0ioY8\nggsMeidk8CdDyVsHRW8C5bZgxCxxMnvZfWSDset+cGHwfUgW1G3LEzynq9C4A2Sa\nky6yNUKuAgjh4Fz4tJ7wak8xqqGbJaUg3HzeI4AoGQKBgC27vjPEN2B+c6oW6adE\nAdNj0+wNMPBUVL3RMNtSfC7NV8V5i5ppy6zsoZXdNL1DAqAbJnvqKmTH4io0XLLM\n+YQZ+Bsc+mAOURDqhT+8V/lrChWUUy8XqWj41/Dwei39IZ1tNdTU2gXX7d+YR4CE\nBMDSw344a6dgWpFSjmDDKWMA\n-----END PRIVATE KEY-----\n
FCM_CLIENT_EMAIL=firebase-adminsdk-fbsvc@mango-f9133.iam.gserviceaccount.com
FCM_CLIENT_ID=104744067515039066876
FCM_AUTH_URI=https://accounts.google.com/o/oauth2/auth
FCM_TOKEN_URI=https://oauth2.googleapis.com/token
FCM_AUTH_PROVIDER_X509_CERT_URL=https://www.googleapis.com/oauth2/v1/certs
FCM_CLIENT_X509_CERT_URL=https://www.googleapis.com/robot/v1/metadata/x509/firebase-adminsdk-fbsvc%40mango-f9133.iam.gserviceaccount.com
FCM_UNIVERSE_DOMAIN=googleapis.com
```

## 백엔드(DEV) `.env.backend.dev`

```groovy
SERVICE_NAME=mango-dev
SPRING_PROFILES_ACTIVE=dev

#BACKEND
BACKEND_URL=http://j13a408.p.ssafy.io:8082
JWT_SECRET=bXlfcMV3LS7m58dnF7Asl4sfgigkdosPamAS91sap0JBA59mb3Jfand0
JWT_EXPIRATION=86400000

# MySQL - dev용
MYSQL_VERSION=8.4.3
MYSQL_CONTAINER_NAME=mango-mysql-dev
MYSQL_HOST_PORT=3307
MYSQL_DATABASE=mango_db_dev
MYSQL_USER=mango_user_dev
MYSQL_PASSWORD=mango_skull_dev_pw!
MYSQL_ROOT_PASSWORD=mango_root_skull_dev_pw!

# MongoDB - dev용
MONGO_VERSION=6.0.16
MONGO_CONTAINER_NAME=mango-mongodb-dev
MONGO_HOST_PORT=4007
MONGO_DB_NAME=mango_dev
MONGO_DB_USER=mango_user_dev
MONGO_DB_PASSWORD=mango_skull_dev_pw!

# Redis - dev용
REDIS_VERSION=latest
REDIS_CONTAINER_NAME=mango-redis-dev
REDIS_HOST_PORT=6380

# Firebase Cloud Messaging (FCM)
FCM_TYPE=service_account
FCM_PROJECT_ID=mango-f9133
FCM_PRIVATE_KEY_ID=9d040a31cf6996baa8953833e603c14e70979b58
FCM_PRIVATE_KEY=-----BEGIN PRIVATE KEY-----\nMIIEvgIBADANBgkqhkiG9w0BAQEFAASCBKgwggSkAgEAAoIBAQCsbLcitI9MZADa\nUyIEjSApz8jXqU/npR2ZTrcjGj0lb5/fZY6dkOd7qpvdZN6tF4lB0GrbQfNOgSLi\nGdszk8tgAPdVb685Rpv68/4gIbX+OSajuw9DPCS3CsPRTFZVRvZwLQLkQETfic3e\nrSU/y6RjG0AGtg87Qsg9+8i1fbxAshiN/P5qzIyFKgqxRzwQyrH4nbewfk+n6mXd\nYXYiQh3uuEORP11o4g4FLe4uC8Ol36y0NYYQP8njlWr8ct0m4MehGb09cbNu9Ww4\n94JG5K8xBd0k7gZPBw8KYXCFmJwkAxUgeEKFBYQDzzJCMKlp0Bojmk4+tU8SX9QJ\nU09wEwrJAgMBAAECggEAFENdzacmNLDcmsvB8oKlS39Jl/KkBdHqkGg8RH9NEqJe\nHvJVQst922jZkrihJKVgnN/sluIsFkc90rrS1GpjhbTyBtPZEKRC03NWI5o37u2c\nzrQT30UTqYE13FnExuvP2ASqKNSBY5B90FP3zdoAR8yy3GG2mN0dzDmpRORHDzEi\nxTcBQPfR8WFDYbvnjHwUtbVrs+aGoFlgq2uDNheGJLvEZJUhTGop/PdmwDBeQeFE\nLfat4Vwgk7HutlT+drv0/upvs8vq0raQNHVNrkYVMxzKepuCVipj35hiK65dta7m\nFM3/L9IL/w24EyjaVAXlP8irYcddc76yCcsvwgAGCwKBgQDcXbvHf6fhrYerDHOt\nfRwilScEeV4FyYHzelPHTUSa07nbjKzyzJxFr1dX5dfoY957c+MGWWLD6GEN99VW\ngaMKX4CwCjMm5Df5kKZHyDHTh28e4mkKAWwthOKXnbLAZ15ky51KzcgRAlt2lXqp\n24Mv+wQWdXrTEfwpLZGCUivJRwKBgQDITmYVPjGM5JzbvFEVyPtJFv+5fgoEg7oN\nl2HHQ71kYlrgy9JHGrV2drWmtcl9CiVgXX55OGlX3ZJh6uGxzGvbJzx1+lXg8S4s\nsc6Ehr0+/us2DOqtFWmp/EKqQi827Q7ALJE41jSQXmzPQwwMaY79b8gTgfCGnLTp\nDHSecuWTbwKBgQCO4Mdrpj03ecfJA53NEp03XvWZVQe9QNXdA6dmRZcBu915mFBa\nbIe2NuWuu/utVXNfH9hGuZXr57Nl1xafrBYGF73cZgCcasRQL5VgXVDREbLel3X7\nYsi9CrfQDhNj5KGzQMGPSrU5MgoTbP/HOehpJ5uS5EDqsXKJUF5T3Os+6QKBgQCT\nWrlWX05sa7HJJJwx/ox9lGHDv6j28UDpxrezs22cb46TWN30WP2tjF7NqWX0ioY8\nggsMeidk8CdDyVsHRW8C5bZgxCxxMnvZfWSDset+cGHwfUgW1G3LEzynq9C4A2Sa\nky6yNUKuAgjh4Fz4tJ7wak8xqqGbJaUg3HzeI4AoGQKBgC27vjPEN2B+c6oW6adE\nAdNj0+wNMPBUVL3RMNtSfC7NV8V5i5ppy6zsoZXdNL1DAqAbJnvqKmTH4io0XLLM\n+YQZ+Bsc+mAOURDqhT+8V/lrChWUUy8XqWj41/Dwei39IZ1tNdTU2gXX7d+YR4CE\nBMDSw344a6dgWpFSjmDDKWMA\n-----END PRIVATE KEY-----\n
FCM_CLIENT_EMAIL=firebase-adminsdk-fbsvc@mango-f9133.iam.gserviceaccount.com
FCM_CLIENT_ID=104744067515039066876
FCM_AUTH_URI=https://accounts.google.com/o/oauth2/auth
FCM_TOKEN_URI=https://oauth2.googleapis.com/token
FCM_AUTH_PROVIDER_X509_CERT_URL=https://www.googleapis.com/oauth2/v1/certs
FCM_CLIENT_X509_CERT_URL=https://www.googleapis.com/robot/v1/metadata/x509/firebase-adminsdk-fbsvc%40mango-f9133.iam.gserviceaccount.com
FCM_UNIVERSE_DOMAIN=googleapis.com
```

## 앱 `.env`

```groovy
EXPO_PUBLIC_API_BASE_URL=https://j13a408.p.ssafy.io/dev/api/v1
EXPO_PUBLIC_WEBVIEW_BASE_URL=https://j13a408.p.ssafy.io
```

# 💡배포 환경

## 🆕초기세팅

**순서 : 연결 → 기본 설정 → 도커 설치 → 젠킨스 실행 → DB 실행 → nginx 설정**

### 서버 접속

MobaXterm을 통해 제공받은 주소로 세션 접속합니다.

pem키를 통해 인증해야합니다.

![image.png](./md_images/image.png)

### 방화벽

제공되는 EC2의 ufw(우분투 방화벽)는 기본적으로 활성화(Enable) 되어 있고, ssh 22번 포트만 접속 가능하게 되어 있습니다.

- 포트 확인하기

```
$ sudo ufw status numbered
```

![image.png](./md_images/image%201.png)

### EC2 기본 설정

- 타임존 변경

```bash
$ timedatectl # 확인
$ sudo timedatectl set-timezone Asia/Seoul # 서울로 설정
$ timedatectl # 확인
```

![image.png](./md_images/image%202.png)

- root 계정 비밀번호 설정 (어디다 저장해놓기!)

```
sudo passwd root
```

- gerrit 삭제하기 (ssafy에서 제공해주는 ec2에는 있는 경우가 있습니다)

```bash
sudo systemctl stop gerrit
sudo rm -rf /opt/gerrit
ps aux | grep gerrit
```

gerrit 사용을 중지하고 삭제합니다. 마지막 명령어로 실행중인지 확인합니다.

![image.png](./md_images/image%203.png)

![image.png](./md_images/image%204.png)

### 도커설치

```bash
$ sudo apt update
$ sudo apt install -y ca-certificates curl gnupg lsb-release
```

ec2 인스턴스가 설치할 수 있는 소프트웨어 업데이트 + Docker를 안전하게 설치하기 위한 기본도구 설치

![image.png](./md_images/image%205.png)

![image.png](./md_images/image%206.png)

```bash
$ sudo install -m 0755 -d /etc/apt/keyrings
$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
```

docker의 공식 gpg(보안) 키를 다운로드하여 시스템이 신뢰하는 키 목록에 추가

![image.png](./md_images/image%207.png)

```bash
$ echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] \
  https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

apt 가 Docker 패키지를 다운로드할 공식 Docker 서버 주소를 시스템에 등록

![image.png](./md_images/image%208.png)

```bash
$ sudo apt update
$ sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

위에서 등록한 서버 주소로부터 설치가능한 패키지를 가져옴

![image.png](./md_images/image%209.png)

위에서 등록한 서버 주소로부터 설치가능한 패키지를 가져옴

![image.png](./md_images/image%2010.png)

```bash
$ sudo usermod -aG docker $USER
```

현재 사용자에게 Docker 명령어 권한을 부여.

![image.png](./md_images/image%2011.png)

```bash
$ newgrp docker
```

루트 권한 없이 Docker 실행(재 로그인 후 실행하기)

![image.png](./md_images/image%2012.png)

### 젠킨스

infra라는 폴더를 따로 만들어 진행했습니다.

젠킨스를 도커라이징 하여 EC2에 띄워서 사용했습니다. 아래 파일을 작성 후 컨테이너에 띄워 실행시킵니다.

```markdown
/home/ubuntu/infra/
├── docker-compose.yml
└── Dockerfile
```

- 젠킨스 Dockerfile

```docker
FROM jenkins/jenkins:lts

USER root

RUN apt-get update && apt-get install -y curl

RUN curl -fsSL https://download.docker.com/linux/static/stable/x86_64/docker-26.1.4.tgz | tar --strip-components=1 -xz -C /usr/local/bin docker/docker

RUN mkdir -p /usr/local/lib/docker/cli-plugins
RUN curl -SL https://github.com/docker/compose/releases/download/v2.27.0/docker-compose-linux-x86_64 -o /usr/local/lib/docker/cli-plugins/docker-compose
RUN chmod +x /usr/local/lib/docker/cli-plugins/docker-compose

RUN curl -fsSL https://deb.nodesource.com/setup_22.x | bash -
RUN apt-get install -y nodejs

RUN groupadd -g 999 docker || true
RUN usermod -aG docker jenkins

USER jenkins
```

- 젠킨스 docker-compose.yml

```yaml
version: "3.8"

services:
  jenkins:
    build: .
    container_name: "mango-jenkins"
    restart: always
    ports:
      - "9090:8080"
      - "50000:50000"
    volumes:
      - /home/ubuntu/jenkins-data:/var/jenkins_home
      - /var/run/docker.sock:/var/run/docker.sock
      - /home/ubuntu/app:/app
    networks:
      - my_network
    environment:
      - TZ=Asia/Seoul

networks:
  my_network:
    driver: bridge
```

- 실행

```markdown
docker compose up -d
```

### DB실행

```markdown
/home/ubuntu/app/
├── mongodb/ -> 자동생성
├── mysql/ -> 자동생성  
├── redis/ -> 자동생성
├── .env.backend.dev
├── .env.backend.prod
├── docker-compose-db.dev.yml
├── docker-compose-db.prod.yml
├── docker-compose.blue.yml
├── docker-compose.dev.yml
└──
```

- DB 환경변수 파일 생성

  - `.env.backend.dev`

  ```markdown
      SERVICE_NAME=mango-dev

  SPRING_PROFILES_ACTIVE=dev

  #BACKEND
  BACKEND_URL=http://j13a408.p.ssafy.io:8082
  JWT_SECRET=bXlfcMV3LS7m58dnF7Asl4sfgigkdosPamAS91sap0JBA59mb3Jfand0
  JWT_EXPIRATION=86400000

  # MySQL - dev용

  MYSQL_VERSION=8.4.3
  MYSQL_CONTAINER_NAME=mango-mysql-dev
  MYSQL_HOST_PORT=3307
  MYSQL_DATABASE=mango_db_dev
  MYSQL_USER=mango_user_dev
  MYSQL_PASSWORD=mango_skull_dev_pw!
  MYSQL_ROOT_PASSWORD=mango_root_skull_dev_pw!

  # MongoDB - dev용

  MONGO_VERSION=6.0.16
  MONGO_CONTAINER_NAME=mango-mongodb-dev
  MONGO_HOST_PORT=4007
  MONGO_DB_NAME=mango_dev
  MONGO_DB_USER=mango_user_dev
  MONGO_DB_PASSWORD=mango_skull_dev_pw!

  # Redis - dev용

  REDIS_VERSION=latest
  REDIS_CONTAINER_NAME=mango-redis-dev
  REDIS_HOST_PORT=6380

  # Firebase Cloud Messaging (FCM)

  FCM_TYPE=service_account
  FCM_PROJECT_ID=mango-f9133
  FCM_PRIVATE_KEY_ID=9d040a31cf6996baa8953833e603c14e70979b58
  FCM_PRIVATE_KEY=-----BEGIN PRIVATE KEY-----\nMIIEvgIBADANBgkqhkiG9w0BAQEFAASCBKgwggSkAgEAAoIBAQCsbLcitI9MZADa\nUyIEjSApz8jXqU/npR2ZTrcjGj0lb5/fZY6dkOd7qpvdZN6tF4lB0GrbQfNOgSLi\nGdszk8tgAPdVb685Rpv68/4gIbX+OSajuw9DPCS3CsPRTFZVRvZwLQLkQETfic3e\nrSU/y6RjG0AGtg87Qsg9+8i1fbxAshiN/P5qzIyFKgqxRzwQyrH4nbewfk+n6mXd\nYXYiQh3uuEORP11o4g4FLe4uC8Ol36y0NYYQP8njlWr8ct0m4MehGb09cbNu9Ww4\n94JG5K8xBd0k7gZPBw8KYXCFmJwkAxUgeEKFBYQDzzJCMKlp0Bojmk4+tU8SX9QJ\nU09wEwrJAgMBAAECggEAFENdzacmNLDcmsvB8oKlS39Jl/KkBdHqkGg8RH9NEqJe\nHvJVQst922jZkrihJKVgnN/sluIsFkc90rrS1GpjhbTyBtPZEKRC03NWI5o37u2c\nzrQT30UTqYE13FnExuvP2ASqKNSBY5B90FP3zdoAR8yy3GG2mN0dzDmpRORHDzEi\nxTcBQPfR8WFDYbvnjHwUtbVrs+aGoFlgq2uDNheGJLvEZJUhTGop/PdmwDBeQeFE\nLfat4Vwgk7HutlT+drv0/upvs8vq0raQNHVNrkYVMxzKepuCVipj35hiK65dta7m\nFM3/L9IL/w24EyjaVAXlP8irYcddc76yCcsvwgAGCwKBgQDcXbvHf6fhrYerDHOt\nfRwilScEeV4FyYHzelPHTUSa07nbjKzyzJxFr1dX5dfoY957c+MGWWLD6GEN99VW\ngaMKX4CwCjMm5Df5kKZHyDHTh28e4mkKAWwthOKXnbLAZ15ky51KzcgRAlt2lXqp\n24Mv+wQWdXrTEfwpLZGCUivJRwKBgQDITmYVPjGM5JzbvFEVyPtJFv+5fgoEg7oN\nl2HHQ71kYlrgy9JHGrV2drWmtcl9CiVgXX55OGlX3ZJh6uGxzGvbJzx1+lXg8S4s\nsc6Ehr0+/us2DOqtFWmp/EKqQi827Q7ALJE41jSQXmzPQwwMaY79b8gTgfCGnLTp\nDHSecuWTbwKBgQCO4Mdrpj03ecfJA53NEp03XvWZVQe9QNXdA6dmRZcBu915mFBa\nbIe2NuWuu/utVXNfH9hGuZXr57Nl1xafrBYGF73cZgCcasRQL5VgXVDREbLel3X7\nYsi9CrfQDhNj5KGzQMGPSrU5MgoTbP/HOehpJ5uS5EDqsXKJUF5T3Os+6QKBgQCT\nWrlWX05sa7HJJJwx/ox9lGHDv6j28UDpxrezs22cb46TWN30WP2tjF7NqWX0ioY8\nggsMeidk8CdDyVsHRW8C5bZgxCxxMnvZfWSDset+cGHwfUgW1G3LEzynq9C4A2Sa\nky6yNUKuAgjh4Fz4tJ7wak8xqqGbJaUg3HzeI4AoGQKBgC27vjPEN2B+c6oW6adE\nAdNj0+wNMPBUVL3RMNtSfC7NV8V5i5ppy6zsoZXdNL1DAqAbJnvqKmTH4io0XLLM\n+YQZ+Bsc+mAOURDqhT+8V/lrChWUUy8XqWj41/Dwei39IZ1tNdTU2gXX7d+YR4CE\nBMDSw344a6dgWpFSjmDDKWMA\n-----END PRIVATE KEY-----\n
  FCM_CLIENT_EMAIL=firebase-adminsdk-fbsvc@mango-f9133.iam.gserviceaccount.com
  FCM_CLIENT_ID=104744067515039066876
  FCM_AUTH_URI=https://accounts.google.com/o/oauth2/auth
  FCM_TOKEN_URI=https://oauth2.googleapis.com/token
  FCM_AUTH_PROVIDER_X509_CERT_URL=https://www.googleapis.com/oauth2/v1/certs
  FCM_CLIENT_X509_CERT_URL=https://www.googleapis.com/robot/v1/metadata/x509/firebase-adminsdk-fbsvc%40mango-f9133.iam.gserviceaccount.com
  FCM_UNIVERSE_DOMAIN=googleapis.com
  ```

  - `.env.backend.prod`

  ```markdown
  SERVICE_NAME=mango
  SPRING_PROFILES_ACTIVE=prod

  #BACKEND
  BACKEND_URL=http://j13a408.p.ssafy.io:8080
  JWT_SECRET=bXlfcMV3LS7m58dnF7Asl4sfgigkdosPamAS91sap0JBA59mb3Jfand0
  JWT_EXPIRATION=86400000 # 1 day

  # MySQL

  MYSQL_VERSION=8.4.3
  MYSQL_CONTAINER_NAME=mango-mysql-prod
  MYSQL_HOST_PORT=3306
  MYSQL_DATABASE=mango_db
  MYSQL_USER=mango_user
  MYSQL_PASSWORD=mango_skull_pw!
  MYSQL_ROOT_PASSWORD=mango_root_skull_pw!

  # MongoDB

  MONGO_VERSION=6.0.16
  MONGO_CONTAINER_NAME=mango-mongodb-prod
  MONGO_HOST_PORT=27017
  MONGO_DB_NAME=mango
  MONGO_DB_USER=mango_user
  MONGO_DB_PASSWORD=mango_skull_pw!

  # Redis

  REDIS_VERSION=latest
  REDIS_CONTAINER_NAME=mango-redis-prod
  REDIS_HOST_PORT=6379

  # Firebase Cloud Messaging (FCM)

  FCM_TYPE=service_account
  FCM_PROJECT_ID=mango-f9133
  FCM_PRIVATE_KEY_ID=9d040a31cf6996baa8953833e603c14e70979b58
  FCM_PRIVATE_KEY=-----BEGIN PRIVATE KEY-----\nMIIEvgIBADANBgkqhkiG9w0BAQEFAASCBKgwggSkAgEAAoIBAQCsbLcitI9MZADa\nUyIEjSApz8jXqU/npR2ZTrcjGj0lb5/fZY6dkOd7qpvdZN6tF4lB0GrbQfNOgSLi\nGdszk8tgAPdVb685Rpv68/4gIbX+OSajuw9DPCS3CsPRTFZVRvZwLQLkQETfic3e\nrSU/y6RjG0AGtg87Qsg9+8i1fbxAshiN/P5qzIyFKgqxRzwQyrH4nbewfk+n6mXd\nYXYiQh3uuEORP11o4g4FLe4uC8Ol36y0NYYQP8njlWr8ct0m4MehGb09cbNu9Ww4\n94JG5K8xBd0k7gZPBw8KYXCFmJwkAxUgeEKFBYQDzzJCMKlp0Bojmk4+tU8SX9QJ\nU09wEwrJAgMBAAECggEAFENdzacmNLDcmsvB8oKlS39Jl/KkBdHqkGg8RH9NEqJe\nHvJVQst922jZkrihJKVgnN/sluIsFkc90rrS1GpjhbTyBtPZEKRC03NWI5o37u2c\nzrQT30UTqYE13FnExuvP2ASqKNSBY5B90FP3zdoAR8yy3GG2mN0dzDmpRORHDzEi\nxTcBQPfR8WFDYbvnjHwUtbVrs+aGoFlgq2uDNheGJLvEZJUhTGop/PdmwDBeQeFE\nLfat4Vwgk7HutlT+drv0/upvs8vq0raQNHVNrkYVMxzKepuCVipj35hiK65dta7m\nFM3/L9IL/w24EyjaVAXlP8irYcddc76yCcsvwgAGCwKBgQDcXbvHf6fhrYerDHOt\nfRwilScEeV4FyYHzelPHTUSa07nbjKzyzJxFr1dX5dfoY957c+MGWWLD6GEN99VW\ngaMKX4CwCjMm5Df5kKZHyDHTh28e4mkKAWwthOKXnbLAZ15ky51KzcgRAlt2lXqp\n24Mv+wQWdXrTEfwpLZGCUivJRwKBgQDITmYVPjGM5JzbvFEVyPtJFv+5fgoEg7oN\nl2HHQ71kYlrgy9JHGrV2drWmtcl9CiVgXX55OGlX3ZJh6uGxzGvbJzx1+lXg8S4s\nsc6Ehr0+/us2DOqtFWmp/EKqQi827Q7ALJE41jSQXmzPQwwMaY79b8gTgfCGnLTp\nDHSecuWTbwKBgQCO4Mdrpj03ecfJA53NEp03XvWZVQe9QNXdA6dmRZcBu915mFBa\nbIe2NuWuu/utVXNfH9hGuZXr57Nl1xafrBYGF73cZgCcasRQL5VgXVDREbLel3X7\nYsi9CrfQDhNj5KGzQMGPSrU5MgoTbP/HOehpJ5uS5EDqsXKJUF5T3Os+6QKBgQCT\nWrlWX05sa7HJJJwx/ox9lGHDv6j28UDpxrezs22cb46TWN30WP2tjF7NqWX0ioY8\nggsMeidk8CdDyVsHRW8C5bZgxCxxMnvZfWSDset+cGHwfUgW1G3LEzynq9C4A2Sa\nky6yNUKuAgjh4Fz4tJ7wak8xqqGbJaUg3HzeI4AoGQKBgC27vjPEN2B+c6oW6adE\nAdNj0+wNMPBUVL3RMNtSfC7NV8V5i5ppy6zsoZXdNL1DAqAbJnvqKmTH4io0XLLM\n+YQZ+Bsc+mAOURDqhT+8V/lrChWUUy8XqWj41/Dwei39IZ1tNdTU2gXX7d+YR4CE\nBMDSw344a6dgWpFSjmDDKWMA\n-----END PRIVATE KEY-----\n
  FCM_CLIENT_EMAIL=firebase-adminsdk-fbsvc@mango-f9133.iam.gserviceaccount.com
  FCM_CLIENT_ID=104744067515039066876
  FCM_AUTH_URI=https://accounts.google.com/o/oauth2/auth
  FCM_TOKEN_URI=https://oauth2.googleapis.com/token
  FCM_AUTH_PROVIDER_X509_CERT_URL=https://www.googleapis.com/oauth2/v1/certs
  FCM_CLIENT_X509_CERT_URL=https://www.googleapis.com/robot/v1/metadata/x509/firebase-adminsdk-fbsvc%40mango-f9133.iam.gserviceaccount.com
  FCM_UNIVERSE_DOMAIN=googleapis.com
  ```

- DB 도커컴포즈 파일 생성

  - `docker-compose-db.dev.yml`

  ```markdown
  version: '3.8'

  services:
  mysql-dev:
  image: mysql:${MYSQL_VERSION}
      container_name: ${MYSQL_CONTAINER_NAME}
      restart: always
      volumes:
        - ./mysql/data-dev:/var/lib/mysql  
      ports:
        - '${MYSQL_HOST_PORT}:3306'
  environment:
  MYSQL_DATABASE: ${MYSQL_DATABASE}
  MYSQL_USER: ${MYSQL_USER}
  MYSQL_PASSWORD: ${MYSQL_PASSWORD}
  MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}

  mongodb-dev:
  image: mongo:${MONGO_VERSION}
      container_name: ${MONGO_CONTAINER_NAME}
      restart: always
      ports:
        - '${MONGO_HOST_PORT}:27017'
  volumes: - ./mongodb/data-dev:/data/db  
   environment:
  MONGO_INITDB_ROOT_USERNAME: ${MONGO_DB_USER}
  MONGO_INITDB_ROOT_PASSWORD: ${MONGO_DB_PASSWORD}

  redis-dev:
  image: redis:${REDIS_VERSION}
      container_name: ${REDIS_CONTAINER_NAME}
      restart: on-failure
      ports:
        - '${REDIS_HOST_PORT}:6379'  
   volumes: - ./redis/data-dev:/data
  ```

  - `docker-compose-db.prod.yml`

  ```markdown
  version: '3.8'

  services:
  mysql-prod:
  image: mysql:${MYSQL_VERSION}
      container_name: ${MYSQL_CONTAINER_NAME}
      restart: always
      volumes:
        - ./mysql/data:/var/lib/mysql
      ports:
        - '${MYSQL_HOST_PORT}:3306'
  environment:
  MYSQL_DATABASE: ${MYSQL_DATABASE}
  MYSQL_USER: ${MYSQL_USER}
  MYSQL_PASSWORD: ${MYSQL_PASSWORD}
  MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}

  mongodb-prod:
  image: mongo:${MONGO_VERSION}
      container_name: ${MONGO_CONTAINER_NAME}
      restart: always
      ports:
        - '${MONGO_HOST_PORT}:27017'
  volumes: - ./mongodb/data:/data/db
  environment:
  MONGO_INITDB_ROOT_USERNAME: ${MONGO_DB_USER}
  MONGO_INITDB_ROOT_PASSWORD: ${MONGO_DB_PASSWORD}

  redis-prod:
  image: redis:${REDIS_VERSION}
      container_name: ${REDIS_CONTAINER_NAME}
      restart: on-failure
      ports:
        - '${REDIS_HOST_PORT}:6379'
  volumes: - ./redis/data:/data
  ```

- dev환경 db 실행

```markdown
docker compose --env-file .env.backend.dev -f docker-compose-db.prod.yml up -d
```

### Nginx 설정

- 설치

```bash
# 시스템 업데이트
sudo apt update

# nginx 설치
sudo apt install nginx -y

# 방화벽 설정 (필요시)
sudo ufw allow 'Nginx Full'

# 서비스 상태 확인
sudo systemctl status nginx

# 부팅 시 자동 시작 설정
sudo systemctl enable nginx
```

- 구조

```bash
/etc/nginx/
├── nginx.conf                # 메인 설정 파일
├── sites-available/default   # 사이트 설정 파일들
├── sites-enabled/            # 활성화된 사이트 (심볼릭 링크)
├── conf.d/                   # 추가 설정 파일들
└── snippets/                 # 재사용 가능한 설정 조각들

/var/log/nginx/               # 로그 파일들
├── access.log
└── error.log

/var/www/html/                # 기본 웹 루트
```

- Certbot 보안설정(http → https)

**Nginx 플러그인 방식으로 SSL 설정**

```bash
# 상태 확인
sudo systemctl status nginx
```

![image.png](./md_images/image%2013.png)

nginx 플러그인 설치 + SSL 인증서 발급 (nginx 실행 상태에서)

```bash
sudo apt install python3-certbot-nginx
sudo certbot --nginx -d [도메인주소]
```

![image.png](./md_images/image%2014.png)

![image.png](./md_images/image%2015.png)

- Location 리버스 프록시 설정

`/etc/nginx/nginx.conf`

```markdown
user www-data;
worker_processes auto;
pid /run/nginx.pid;
include /etc/nginx/modules-enabled/\*.conf;

events {
worker_connections 768;
}

http {

        sendfile on;
        tcp_nopush on;
        types_hash_max_size 2048;

        include /etc/nginx/mime.types;
        default_type application/octet-stream;

        ssl_protocols TLSv1 TLSv1.1 TLSv1.2 TLSv1.3; # Dropping SSLv3, ref: POODLE
        ssl_prefer_server_ciphers on;

        access_log /var/log/nginx/access.log;
        error_log /var/log/nginx/error.log;

        gzip on;

        include /etc/nginx/conf.d/*.conf;
        include /etc/nginx/sites-enabled/*;

}
```

`/etc/nginx/sites-available/default`

```markdown
server {
listen 80 default_server;
listen [::]:80 default_server;

        root /var/www/html;
        index index.html index.htm index.nginx-debian.html;

        server_name _;

        location / {
                try_files $uri $uri/ =404;
        }

}

server {

        root /var/www/html;
        index index.html index.htm index.nginx-debian.html;
    server_name j13a408.p.ssafy.io; # managed by Certbot

        client_max_body_size 10m;

        location / {

                proxy_pass http://localhost:3000;
                proxy_set_header Host $host;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                proxy_set_header X-Forwarded-Proto $scheme;
                proxy_set_header X-Forwarded-Host $host;
                proxy_set_header X-Forwarded-Server $host;
        }

        location /dev/api/v1/ {
            proxy_pass http://localhost:8082;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }

        # WebSocket 연결 엔드포인트 (/dev/ws-chat)
        location /dev/ws-chat {
            proxy_pass http://localhost:8082;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection "upgrade";
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
            proxy_set_header X-Forwarded-Host $host;
            proxy_set_header X-Forwarded-Server $host;

            # WebSocket 타임아웃 설정
            proxy_connect_timeout 60s;
            proxy_send_timeout 60s;
            proxy_read_timeout 60s;
        }

        # WebSocket 메시지 브로커 (/dev/topic)
        location /dev/topic {
            proxy_pass http://localhost:8082;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection "upgrade";
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
            proxy_set_header X-Forwarded-Host $host;
            proxy_set_header X-Forwarded-Server $host;

            # WebSocket 타임아웃 설정
            proxy_connect_timeout 60s;
            proxy_send_timeout 60s;
            proxy_read_timeout 60s;
        }

        location /dev/ {
                proxy_pass http://localhost:8082;
                proxy_set_header Host $host;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                proxy_set_header X-Forwarded-Proto $scheme;
                proxy_set_header X-Forwarded-Host $host;
                proxy_set_header X-Forwarded-Server $host;
        }

        location /api/v1/ {
                proxy_pass http://localhost:8080;
                proxy_set_header Host $host;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                proxy_set_header X-Forwarded-Proto $scheme;
        }

        # AI API 엔드포인트
        location /ai-api/ {
            proxy_pass http://localhost:8000/ai-api/;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }

        # AI API 문서 (FastAPI docs)
        location /docs {
            proxy_pass http://localhost:8000/docs;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }

        # AI API OpenAPI 스펙
        location /openapi.json {
            proxy_pass http://localhost:8000/openapi.json;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }

        location ~ \.apk$ {
            add_header Content-Type application/vnd.android.package-archive;
            add_header Content-Disposition "attachment; filename=mango.apk";
        }

        listen [::]:443 ssl ipv6only=on; # managed by Certbot
        listen 443 ssl; # managed by Certbot
        ssl_certificate /etc/letsencrypt/live/j13a408.p.ssafy.io/fullchain.pem; # managed by Certbot
        ssl_certificate_key /etc/letsencrypt/live/j13a408.p.ssafy.io/privkey.pem; # managed by Certbot
        include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
        ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot

}
server {
if ($host = j13a408.p.ssafy.io) {
        return 301 https://$host$request_uri;
} # managed by Certbot

        listen 80 ;
        listen [::]:80 ;
    server_name j13a408.p.ssafy.io;
    return 404; # managed by Certbot

}
```

## 🚩 젠킨스 설정

### 젠킨스 파이프라인 스크립트

- 백엔드 DEV

```groovy
pipeline {
    agent any

    environment {
        PROJECT_DIR = '.'
        BACKEND_DIR = "${PROJECT_DIR}/Backend"

        DOCKER_BACKEND_IMAGE = 'blueconecell/mango-backend-dev'
        DOCKER_HUB_CREDENTIAL_ID = 'dockerhub-jenkins'
        IMAGE_TAG = 'latest'

        EC2_HOST = 'j13a408.p.ssafy.io'
        EC2_USER = 'ubuntu'
    }

    stages {
        stage('Checkout') {
            steps {
                echo '1. Git 리포지토리에서 코드를 체크아웃합니다.'
                cleanWs()
                git url: 'https://lab.ssafy.com/s13-fintech-finance-sub1/S13P21A408.git',
                    branch: 'BE-DEV',
                    credentialsId: 'gitlab_token_username_with_password'
            }
        }

        stage('Build Backend') {
            steps {
                echo '2. Backend 애플리케이션을 Gradle로 빌드합니다.'
                dir(BACKEND_DIR) {
                    sh 'chmod +x ./gradlew'
                    sh './gradlew clean build -x test'
                }
            }
        }

        stage('Build & Push Docker Image') {
            steps {
                echo '3. Backend 도커 이미지를 빌드하고 푸시합니다.'
                script {
                    withCredentials([usernamePassword(credentialsId: DOCKER_HUB_CREDENTIAL_ID, usernameVariable: 'DOCKER_USERNAME', passwordVariable: 'DOCKER_PASSWORD')]) {
                        sh 'echo $DOCKER_PASSWORD | docker login -u $DOCKER_USERNAME --password-stdin'
                    }

                    dir(BACKEND_DIR) {
                        sh 'cp `find ./build/libs -name "*.jar" | grep -v "plain.jar"` ./app.jar'
                        sh "docker build -t ${DOCKER_BACKEND_IMAGE}:${IMAGE_TAG} ."
                        sh "docker push ${DOCKER_BACKEND_IMAGE}:${IMAGE_TAG}"
                    }
                }
            }
        }

        stage('Deploy on EC2') {
            steps {
                echo '4. SSH Agent를 사용하여 EC2에 배포합니다.'
                sshagent(credentials: ['ssh-credentials']) {
                    sh """
                        ssh -o StrictHostKeyChecking=no ${EC2_USER}@${EC2_HOST} '
                            echo "Dev Backend Docker Compose를 이용해 배포를 시작합니다."
                            cd /home/ubuntu/app
                            docker pull ${DOCKER_BACKEND_IMAGE}:${IMAGE_TAG}
                            docker compose -f docker-compose.dev.yml down || true
                            docker compose -f docker-compose.dev.yml up -d
                            echo "Dev 배포가 완료되었습니다."
                        '
                    """
                }
            }
        }
    }

    post {
        success {
            echo '✅ Dev 파이프라인이 성공적으로 완료되었습니다!'
               updateGitlabCommitStatus name: 'build', state: 'success'
        }
        failure {
            echo '❌ Dev 파이프라인이 실패했습니다!'
            updateGitlabCommitStatus name: 'build', state: 'failed'
        }
        always {
            echo '=== Dev 파이프라인 정리 작업을 수행합니다. ==='
            cleanWs()
        }
    }
}
```

- 백엔드 PROD

```groovy
pipeline {
    agent any

    environment {
        PROJECT_DIR = '.'
        BACKEND_DIR = "${PROJECT_DIR}/Backend"

        DOCKER_BACKEND_IMAGE = 'blueconecell/mango-backend'
        DOCKER_HUB_CREDENTIAL_ID = 'dockerhub-jenkins'
        IMAGE_TAG = 'latest'

        EC2_HOST = 'j13a408.p.ssafy.io'
        EC2_USER = 'ubuntu'
    }

    stages {
        stage('Checkout') {
            steps {
                echo '1. Git 리포지토리에서 코드를 체크아웃합니다.'
                cleanWs()
                git url: 'https://lab.ssafy.com/s13-fintech-finance-sub1/S13P21A408.git',
                    branch: 'BE-PROD',
                    credentialsId: 'gitlab_token_username_with_password'
            }
        }

        stage('Build Backend') {
            steps {
                echo '2. Backend 애플리케이션을 Gradle로 빌드합니다.'
                dir(BACKEND_DIR) {
                    sh 'chmod +x ./gradlew'
                    sh './gradlew clean build -x test'
                }
            }
        }

        stage('Build & Push Docker Image') {
            steps {
                echo '3. Backend 도커 이미지를 빌드하고 푸시합니다.'
                script {
                    withCredentials([usernamePassword(credentialsId: DOCKER_HUB_CREDENTIAL_ID, usernameVariable: 'DOCKER_USERNAME', passwordVariable: 'DOCKER_PASSWORD')]) {
                        sh 'echo $DOCKER_PASSWORD | docker login -u $DOCKER_USERNAME --password-stdin'
                    }

                    dir(BACKEND_DIR) {
                        sh 'cp `find ./build/libs -name "*.jar" | grep -v "plain.jar"` ./app.jar'
                        sh "docker build -t ${DOCKER_BACKEND_IMAGE}:${IMAGE_TAG} ."
                        sh "docker push ${DOCKER_BACKEND_IMAGE}:${IMAGE_TAG}"
                    }
                }
            }
        }

        stage('Deploy on EC2') {
            steps {
                echo '4. SSH Agent를 사용하여 EC2에 배포합니다.'
                sshagent(credentials: ['ssh-credentials']) {
                    sh """
                        ssh -o StrictHostKeyChecking=no ${EC2_USER}@${EC2_HOST} '
                            echo "Backend Docker Compose를 이용해 배포를 시작합니다."
                            cd /home/ubuntu/app
                            docker pull ${DOCKER_BACKEND_IMAGE}:${IMAGE_TAG}
                            docker compose -f docker-compose.blue.yml down || true
                            docker compose -f docker-compose.blue.yml up -d
                            echo "배포가 완료되었습니다."
                        '
                    """
                }
            }
        }
    }

    post {
        success {
            echo '✅ 파이프라인이 성공적으로 완료되었습니다!'
            updateGitlabCommitStatus name: 'build', state: 'success'
        }
        failure {
            echo '❌ 파이프라인이 실패했습니다!'
            updateGitlabCommitStatus name: 'build', state: 'failed'
        }
        always {
            echo '=== 파이프라인 정리 작업을 수행합니다. ==='
            cleanWs()
        }
    }
}
```

- 랜딩페이지

```groovy
pipeline {
    agent any

    environment {
        PROJECT_DIR = '.'
        LANDING_DIR = "${PROJECT_DIR}/Landing"

        DOCKER_LANDING_IMAGE = 'blueconecell/mango-landing'
        DOCKER_HUB_CREDENTIAL_ID = 'dockerhub-jenkins'
        IMAGE_TAG = 'latest'

        EC2_HOST = 'j13a408.p.ssafy.io'
        EC2_USER = 'ubuntu'
    }

    stages {
        stage('Checkout') {
            steps {
                echo '=== Git 저장소에서 코드를 가져옵니다 ==='
                cleanWs()
                git url: 'https://lab.ssafy.com/s13-fintech-finance-sub1/S13P21A408.git',
                    branch: 'Landing',
                    credentialsId: 'gitlab_token_username_with_password'

                // 브랜치 및 커밋 정보 확인
                sh 'git branch -a'
                sh 'git log --oneline -5'
            }
        }

        stage('Check Landing Directory') {
            steps {
                echo '=== Landing 디렉토리 구조 확인 ==='
                sh 'ls -la'
                sh 'ls -la Landing/ || echo "Landing 디렉토리가 없습니다"'
            }
        }

        stage('Install Dependencies') {
            steps {
                echo '=== npm 의존성을 설치합니다 ==='
                dir('Landing') {
                    sh 'node --version'
                    sh 'npm --version'
                    sh 'npm install'
                }
            }
        }

        stage('Build Landing Page') {
            steps {
                echo '=== 랜딩페이지를 빌드합니다 ==='
                dir('Landing') {
                    sh 'npm run build'
                    sh 'ls -la dist/'
                    sh 'du -sh dist/'
                }
            }
        }

        stage('Build & Push Docker Image') {
            steps {
                echo '=== Docker 이미지를 빌드하고 DockerHub에 푸시합니다 ==='
                script {
                    withCredentials([usernamePassword(credentialsId: DOCKER_HUB_CREDENTIAL_ID, usernameVariable: 'DOCKER_USERNAME', passwordVariable: 'DOCKER_PASSWORD')]) {
                        sh 'echo $DOCKER_PASSWORD | docker login -u $DOCKER_USERNAME --password-stdin'
                    }

                    dir('Landing') {
                        // Docker 이미지 빌드
                        sh "docker build -t ${DOCKER_LANDING_IMAGE}:${IMAGE_TAG} ."

                        // DockerHub에 푸시
                        sh "docker push ${DOCKER_LANDING_IMAGE}:${IMAGE_TAG}"

                        // 로컬 이미지 정리
                        sh "docker rmi ${DOCKER_LANDING_IMAGE}:${IMAGE_TAG} || true"
                    }
                }
            }
        }

        stage('Deploy on EC2') {
            steps {
                echo '=== EC2에 랜딩페이지를 배포합니다 ==='
                sshagent(credentials: ['ssh-credentials']) {
                    sh """
                        ssh -o StrictHostKeyChecking=no ${EC2_USER}@${EC2_HOST} '
                            echo "=== 랜딩페이지 Docker 컨테이너 배포 시작 ==="

                            # 기존 컨테이너 정리
                            echo "기존 컨테이너를 정리합니다..."
                            docker stop mango-landing 2>/dev/null || echo "실행 중인 mango-landing 컨테이너가 없습니다"
                            docker rm mango-landing 2>/dev/null || echo "삭제할 mango-landing 컨테이너가 없습니다"

                            # 기존 이미지 정리
                            docker rmi ${DOCKER_LANDING_IMAGE}:${IMAGE_TAG} 2>/dev/null || echo "기존 이미지가 없습니다"

                            # 새 이미지 pull
                            echo "새 이미지를 다운로드합니다..."
                            docker pull ${DOCKER_LANDING_IMAGE}:${IMAGE_TAG}

                            # 새 컨테이너 실행
                            echo "새 컨테이너를 실행합니다..."
                            docker run -d --name mango-landing -p 3000:80 \\
                                --restart unless-stopped \\
                                ${DOCKER_LANDING_IMAGE}:${IMAGE_TAG}

                            # 컨테이너 상태 확인
                            sleep 5
                            docker ps | grep mango-landing || echo "컨테이너 실행 실패"

                            # nginx 설정 테스트 및 재로드
                            echo "nginx 설정을 테스트하고 재로드합니다..."
                            sudo nginx -t && sudo systemctl reload nginx || echo "nginx 재로드 실패"

                            echo "=== 랜딩페이지 배포 완료 ==="
                        '
                    """
                }
            }
        }

        stage('Health Check') {
            steps {
                echo '=== 배포된 랜딩페이지 상태를 확인합니다 ==='
                sshagent(credentials: ['ssh-credentials']) {
                    sh """
                        ssh -o StrictHostKeyChecking=no ${EC2_USER}@${EC2_HOST} '
                            echo "헬스체크를 수행합니다..."
                            sleep 10

                            # 컨테이너 상태 확인
                            if docker ps | grep -q mango-landing; then
                                echo "✅ mango-landing 컨테이너가 실행 중입니다"
                            else
                                echo "❌ mango-landing 컨테이너가 실행되지 않습니다"
                                docker logs mango-landing || echo "로그를 가져올 수 없습니다"
                                exit 1
                            fi

                            # 내부 포트 확인
                            if curl -f http://localhost:3000 > /dev/null 2>&1; then
                                echo "✅ 포트 3000으로 접근 가능합니다"
                            else
                                echo "❌ 포트 3000 접근 실패"
                                exit 1
                            fi

                            # 외부 접근 확인
                            if curl -f http://localhost > /dev/null 2>&1; then
                                echo "✅ nginx를 통한 외부 접근이 가능합니다"
                            else
                                echo "⚠️  nginx를 통한 접근에 문제가 있을 수 있습니다"
                            fi

                            echo "=== 헬스체크 완료 ==="
                        '
                    """
                }
            }
        }
    }

    post {
        success {
            echo '✅ 랜딩페이지 파이프라인이 성공적으로 완료되었습니다!'
            // GitLab에 성공 상태 전송
            updateGitlabCommitStatus name: 'build', state: 'success'
        }
        failure {
            echo '❌ 랜딩페이지 파이프라인이 실패했습니다!'
            // GitLab에 실패 상태 전송
            updateGitlabCommitStatus name: 'build', state: 'failed'
        }
        always {
            echo '=== 파이프라인 정리 작업을 수행합니다 ==='
            cleanWs()
        }
    }
}
```

### Credential 관리

![image.png](./md_images/image%2016.png)

- gitlab_token_username_with_password : 깃랩 권한을 위한 credential
- dockerhub-jenkins : 도커허브에 이미지를 저장하고 가져오기 위한 credential
- ssh-credentials : EC2 접속을 위한 서버주소 감추는 credential

### 젠킨스 파이프라인 생성

![image.png](./md_images/image%2017.png)

### 깃랩 웹훅 생성

![image.png](./md_images/image%2018.png)

## 📂 배포를 위한 파일 생성

### 도커파일 및 nginx.conf 추가

- 백엔드

```docker
FROM openjdk:21-slim AS builder

WORKDIR /app

COPY app.jar app.jar

FROM openjdk:21-slim

WORKDIR /app

ENV TZ=Asia/Seoul

COPY --from=builder /app/app.jar .

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

- 랜딩페이지

```docker
FROM node:22-alpine AS builder

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

RUN npx vite build

FROM nginx:stable-alpine

RUN rm -rf /etc/nginx/conf.d/default.conf

COPY --from=builder /app/dist /usr/share/nginx/html

COPY --from=builder /app/nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

- 랜딩페이지 `nginx.conf`

```groovy
server {
    listen 80;
    server_name localhost;
    root /usr/share/nginx/html;
    index index.html;

    location / {
        try_files $uri $uri/ /index.html;
    }

    location ~* \.(js|css|png|jpg|jpeg|gif|ico|svg|woff|woff2|ttf|eot)$ {
        expires 1y;
        add_header Cache-Control "public, immutable";
    }

    gzip on;
    gzip_vary on;
    gzip_min_length 1024;
    gzip_proxied any;
    gzip_comp_level 6;
    gzip_types
        text/plain
        text/css
        text/xml
        text/javascript
        application/javascript
        application/xml+rss
        application/json;

    add_header X-Frame-Options "SAMEORIGIN" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header X-Content-Type-Options "nosniff" always;
}
```

### 도커 컴포즈 파일 EC2에 생성

- 백엔드 dev

```yaml
version: "3.8"
services:
  backend-dev:
    image: blueconecell/mango-backend-dev:latest
    container_name: mango-backend-dev
    restart: always
    ports:
      - "8082:8080"
    env_file:
      - .env.backend.dev
    volumes:
      - /app/uploads/dev:/app/uploads/dev
```

- 백엔드 prod

```yaml
version: "3.8"
services:
  backend-blue:
    image: blueconecell/mango-backend:latest
    container_name: mango-backend-blue
    restart: always
    ports:
      - "8080:8080"
    env_file:
      - .env.backend.prod
```

## APP 배포

생성된 APK 파일을 랜딩페이지에서 다운받을 수 있도록 합니다.

1. app.apk을 ec2의 `home/ubuntu`
2. 다음 명령어를 ec2의 터미널에서 실행시킨다.
   1. 복사하려는 파일이름 `app.apk`
   2. 붙여넣는 파일(`app.apk`)를 덮어쓰기

```bash
sudo cp /home/ubuntu/app.apk /var/www/html/app.apk
sudo chown www-data:www-data /var/www/html/app.apk
sudo chmod 644 /var/www/html/app.apk
```
