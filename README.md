# blue.user_app

사용자용 application backend 저장소입니다.

## 역할

- 사용자-facing API 제공
- User domain business logic 관리
- PostgreSQL schema/migration 관리
- 필요 시 outbox event 발행
- 사용자 조회/포트폴리오/분석 기능 후보

## 기술 후보

- Java
- Spring Boot

## 초기 방향

초기에는 monolith 구조를 우선 고려합니다.
서비스 분리는 실제 복잡도가 생긴 뒤 검토합니다.

## 책임 경계

- DB runtime은 `blue.iac_etf`가 제공합니다.
- DB schema와 migration은 이 저장소 책임입니다.
- Redis, Kafka consumer는 요구가 생긴 뒤 도입합니다.
