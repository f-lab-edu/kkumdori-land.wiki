# 기능
## 유저
### 기능
1. 인증 기능
    1. 회원 가입을 합니다.
    1. 로그인을 합니다.
    1. 개인 프로필을 봅니다.
1. 친구 기능
    1. 친구 신청 목록을 확인합니다.
    1. 친구를 신청합니다.
    1. 친구를 수락합니다.
    1. (+)허용된 프로필을 봅니다.
## 피드
### 기능
1. 피드
    1. CRUD
    1. 응원해요
    1. 가리기

## 꿈
### 기능
1. 꿈 작성
    1. CRUD
    1. 통계 보기
    1. 가리기
1. 기록
    1. CRUD
    1. 피드 공개 여부 작성하기
    
# 테이블은 어떤 것으로 선택할 것인가?
## 유저 테이블
### 고려 사항
1. 친구의 글을 볼 수 있어야 한다.
1. 페이지네이션이 되어야 한다.

### 방안
- graph DB를 사용하기
    - [Neo4j](https://velog.io/@profitgyu/%EA%B7%B8%EB%9E%98%ED%94%84-DB-neo4j)
    - [카카오의 오픈소스 Ep1 - 대용량 분산 그래프DB "S2Graph"](https://tech.kakao.com/2016/01/29/opensource-1-s2graph/)
    - [뉴스-피드-시스템-설계](https://velog.io/@gidskql6671/%EB%89%B4%EC%8A%A4-%ED%94%BC%EB%93%9C-%EC%8B%9C%EC%8A%A4%ED%85%9C-%EC%84%A4%EA%B3%84)
    - [그래프 데이터베이스로 친구 서비스 도입하기 - WADIZ](https://blog.wadiz.kr/%EA%B7%B8%EB%9E%98%ED%94%84-%EB%8D%B0%EC%9D%B4%ED%84%B0%EB%B2%A0%EC%9D%B4%EC%8A%A4%EB%A1%9C-%EC%B9%9C%EA%B5%AC-%EC%84%9C%EB%B9%84%EC%8A%A4-%EB%8F%84%EC%9E%85%ED%95%98%EA%B8%B0/)
- MySQL 등 RDB를 사용하기
    - [[DB] 친구 테이블 ERD 설계, 친구 목록 조회 기능 구현(Querydsl 셀프 조인)](https://ksh-coding.tistory.com/75)

### 결정 (24.04.06)
1. 우선 RDB로 구현해 본다.
1. 성능 테스트 붙일때 개선을 해본다.