# EUM-assignment — Spring Cloud MSA 멀티모듈 아키텍처

> 햇살마을([EUM-kmu](https://github.com/EUM-kmu)) 모놀리식 → MSA 전환 프로젝트에 앞서, **Spring Cloud 기반 마이크로서비스 아키텍처**의 핵심 패턴(Service Discovery, Externalized Config, 서비스 간 통신, 컨테이너 오케스트레이션)을 검증하기 위해 구현한 멀티모듈 프로젝트입니다.

> [!NOTE]
> 전체 구현 소스코드 및 `docker-compose.yml`은 **[`jaeyong-kim` 브랜치](https://github.com/J-Yong99/EUM-assignment/tree/jaeyong-kim)**에 위치해 있습니다.

---

## 아키텍처 및 모듈 구성

```mermaid
flowchart LR
    ConfigRepo["eum-msa-config<br/>(Git Config Repo)"] --> Config["msa-config<br/>(Spring Cloud Config Server)"]
    Eureka["msa-eureka<br/>(Service Discovery)"]
    Config --> Member["msa-service-coffee-member"]
    Config --> Order["msa-service-coffee-order"]
    Config --> Status["msa-service-coffee-status"]
    Member <--> Eureka
    Order <--> Eureka
    Status <--> Eureka
```

| 모듈명 | 역할 |
| :--- | :--- |
| **`msa-config`** | [eum-msa-config](https://github.com/J-Yong99/eum-msa-config) 저장소와 연동되는 중앙 설정 서버 (Spring Cloud Config) |
| **`msa-eureka`** | 마이크로서비스 인스턴스 등록 및 탐색 (Spring Cloud Netflix Eureka) |
| **`msa-service-coffee-member`** | 회원 도메인 마이크로서비스 |
| **`msa-service-coffee-order`** | 주문 도메인 마이크로서비스 |
| **`msa-service-coffee-status`** | 주문 상태 관리 마이크로서비스 |

---

## 기술 스택

- **Framework:** Java, Spring Boot, Spring Cloud (Config, Eureka)
- **Infra:** Docker, Docker Compose, Gradle Multi-Module
