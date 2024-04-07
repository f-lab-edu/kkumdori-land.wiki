# 테이블은 어떤 것으로 선택할 것인가?
## 고려 사항
### 유저
1. 친구의 글을 볼 수 있어야 한다.
    1. 친구 관계는 graph와 같다.
### 피드
1. 피드 컨텐츠는 꿈/기록이다.

### 꿈
1. 꿈은 개인이 생성한다.
1. 꿈은 자랑할 수 있다.
1. 기록은 개인이 생성한다.
1. 기록은 자랑할 수 있다.

## 방안
### graph DB를 추가로 사용하기
- 장점
    - 친구 관계를 성능 좋게 나타낼 수 있다.
- 단점
    - RDB는 필요하니 관리 포인트가 늘어난다.
### NoSQL DB사용하기
- 장점
    - 비정형 데이터를 빠르게 처리할 수 있다.
- 단점
    - 관리 포인트가 늘어난다.
### MySQL 등 RDB를 사용하기
- 장점
    - 친구 이외 도메인도 포함해 활용이 가능하다.
- 단점
    - 친구 관계를 표현하는데 트래픽이 늘어날 수록 문제가 발생할 수 있다.
### 참조
- [Neo4j](https://velog.io/@profitgyu/%EA%B7%B8%EB%9E%98%ED%94%84-DB-neo4j)
- [카카오의 오픈소스 Ep1 - 대용량 분산 그래프DB "S2Graph"](https://tech.kakao.com/2016/01/29/opensource-1-s2graph/)
- [뉴스-피드-시스템-설계](https://velog.io/@gidskql6671/%EB%89%B4%EC%8A%A4-%ED%94%BC%EB%93%9C-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EC%84%A4%EA%B3%84)
- [그래프 데이터베이스로 친구 서비스 도입하기 - WADIZ](https://blog.wadiz.kr/%EA%B7%B8%EB%9E%98%ED%94%84-%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4%EB%A1%9C-%EC%B9%9C%EA%B5%AC-%EC%84%9C%EB%B9%84%EC%8A%A4-%EB%8F%84%EC%9E%85%ED%95%98%EA%B8%B0/)
- [[DB] 친구 테이블 ERD 설계, 친구 목록 조회 기능 구현(Querydsl 셀프 조인)](https://ksh-coding.tistory.com/75)
- [[RDBMS] PostgreSQL vs MySQL 차이 (fear. 버전을 막론하고)](https://uminoh.tistory.com/32#google_vignette)
- [[MySQL]InnoDB VS MyISAM](https://velog.io/@gillog/DBInnoDB-VS-MyISAM)
## 결정
### 24.04.06
1. 우선 RDB로 구현해 본다.
    1. 익숙한 postgreSQL로 우선 작업 한다.
    1. 비정형 데이터를 postgreSQL의 json으로 만들어 본다.
1. 성능 테스트 붙일 때 graphDB, NoSQL을 붙여 보기

# 캐싱
## 방안
### redis
- 장점: 다양한 기능의 제공
- 단점: 싱글 스레드로 멀티스레딩을 할 수 없음
### memcached
- 장점: 굉장히 가볍고, 멀티스레딩의 지원
- 단점: 일반 text를 지원

### 참조
- [Redis와 Memcached 비교](https://aws.amazon.com/ko/elasticache/redis-vs-memcached/)
- [SpringBoot에서 Redis 사용하기](https://bcp0109.tistory.com/328)
## 결정
### 24.04.06
- redis를 사용한다.
    - session storage로 redis를 사용하기 때문에 같이 사용할 수 있다.

# 개발 환경
## 방안
### 로컬에 다 띄워두고 하기
- 장점
    - 로컬 개발 환경만 설정하면 개발이 편하다.
- 단점
    - 로컬 개발 환경을 설정해야 한다.
### docker compose를 이용해 만들기
- 장점
    - 여러 도구들을 함께 사용할 수 있다.
- 단점
    - 컨테이너에 대해서 설정할 수 있어야 한다.
### 참조
- [dockerizing spring boot application](https://www.baeldung.com/dockerizing-spring-boot-application)
## 결정
### 24.04.06
- docker compose를 사용한다.
    - 본인의 개발환경이 나눠지지 않는 것을 희망했다.