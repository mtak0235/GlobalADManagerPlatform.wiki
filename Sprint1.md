# [일정표]
![image](https://user-images.githubusercontent.com/48946398/154838880-79ae0777-f4c6-4a34-9bba-da464a151e65.png)

# [활동  및 학습 일지]

## 💡2022/02/14/월

### ✔할 일

\# 29 문제 정의서 작성
\# 28 스키마 디자인

### ✔배운 내용

제 1정규화: 컬럼의 값은 벡터가 아닌 스칼라만 올 수 있다. 겹치는 얘들 있으면 pk 칼럼이랑 같이 아예 새로운 테이블로 이사가라.
제 2 정규화: 중복키(칼럼 여러개 합쳐서 하나의 키가 되는 것)가 있으면 중복키를 구성하는 하나의 컬럼 만으로도 결정되는 중복키가 아닌 칼럼이 있으면(a.k.a 부분 함수 종속) 이 둘을 새로운 테이블로 테이블로 이사해라. (~~모두 완전 함수 종속으로 만들어버리겠어~~.)

제 3 정규화: 칼럼 3개가 A -> B -> C 관계이면(a.k.a 이행적 함수 종속)   B, C를 같이 새로운 테이블로 이사한다. 

### ✔이슈 리스트

### ✔회고록

테이블 몇개 안되지만 데이터베이스 설계 해내서 뿌듯하다. 아쉬운 점은 시나리오, 시퀀스 다이어그램을 안그리고 그냥 테이블 설계부터 했다는 점이다. 

### ✔고민한 지점

❓ad table과 ad_url테이블을 n:1으로 necessary : optional하게 묶고 싶은데 ercloud에서 못그리게 막았다. 다른 방법이 있을까?
![Screen Shot 2022-02-14 at 6 31 57 PM](https://user-images.githubusercontent.com/48946398/153837513-db2be1bd-dd65-4b36-8a19-fef2ffc59e3a.png)

❗huchoi 님이 url 도메인이 중복되더라도 광고 테이블에 넣어야 하는데 그 이유는 fk라도 일단 key이기 때문에 null이 올 수 없다고 하셨다!
그래서 url테이블을 ad테이블과 합쳤다.
![Screen Shot 2022-02-14 at 6 56 53 PM](https://user-images.githubusercontent.com/48946398/153841727-9bf740cb-96c3-4292-b071-705450b6439e.png)

### ✔REF

https://github.com/mtak0235/GlobalADManagerPlatform/wiki/ERD#2%EC%B0%A8-%EC%84%A4%EA%B3%84%EB%AC%BC
https://github.com/mtak0235/GlobalADManagerPlatform/wiki/%EB%AC%B8%EC%A0%9C-%EC%A0%95%EC%9D%98%EC%84%9C

## 💡2022/02/15/화

### ✔할 일

\#31 jpa 공부하기

### ✔배운 내용

디비 설계에 맞게 jpa로 entity를 만들기.

### ✔이슈 리스트

해당 강의를 실습하면서 spring + jpa 조합으로 entity 생성하는 부분까지 실습을 했는데, jpa동작 원리를 이해하지 않아서 테이블을 토대로 entity로 녹여낼 자신이 없다. 다만 앞으로의 과제 수행에서 테이블 개수가 많아지고 복잡해지면 쿼리문 작성에 개발 비용이 많이 들어갈 것 같다. 하지만 이번 미션에서 jpa를 활용하기에는 jdbc template 사용이 미숙하고 쿼리문도 익숙하지 않으며 jpa가 딥하기 때문에 mission1에서는 jdbc template으로 진행하고자 한다.

### ✔회고록

jpa 할 수 있을까? 너무 어렵다 .

### ✔고민한 지점

### ✔REF

https://github.com/mtak0235/jpashop [실습 코드]

## 💡2022/02/16/수

### ✔할 일

#30 springMVC1 강의 듣기

### ✔배운 내용

servlet사용법, jsp 사용법

### ✔이슈 리스트

### ✔회고록

스프링에서 어노테이션이 정말 편리했던 것이였다. 

### ✔고민한 지점

WEB-INF 에 jsp 파일을 넣어놨는데 서블릿에서 jsp 경로를 못찾았다. 그래서 web-inf 로 폴더 이름을 바꿨는데  그제서야 인식됐다. 이유는 아직 모른다. 

### ✔REF

https://github.com/mtak0235/springMVC

## 💡2022/02/17/목

### ✔할 일

#30 springMVC1 강의 듣기

### ✔배운 내용

 spring mvc 패턴으로 구현해보기, spring mvc 구조 이해

### ✔이슈 리스트

section 5 까지 들었고 section 6, 7 은 본격 spring mvc 를 사용하는 부분인데 더이상 들으면 개발 시간이 부족할 것 같아서 강의 수강은 여기서 스탑한다. 

### ✔회고록

mvc 프래임워크 만들기부터 구조 파악이 안됐다. 이후  스프링 mvc구조를 설명하시면서 핸들러 매핑과 핸들러 어댑터에 대해서 설명을 들었는데 뭐하는건지 모르겠다. 

### ✔고민한 지점

https://github.com/mtak0235/springMVC

## 💡2022/02/18/금

### ✔할 일

\#34 spring boot mysql 연동
#35 회원 가입
#36 광고 저장

### ✔배운 내용

스프링 부트 mysql 과 연동하는 방법
디비에서 기존 사용자에세 외부 접근 권한을 부여하려면 host를 'localhost'가 아닌 '%' 로 해서 똑같은 계정을 create로 만들어줘야한다. 
https://nickjoit.tistory.com/144

### ✔이슈 리스트



### ✔회고록

디비 연동에 시간을 너무 많이 썼다. 

### ✔고민한 지점

❓로컬에는 wsl환경과 윈도우 환경에 mysql이 각각 설치되어 있었는데 본인은 wsl로 user를 생성하고 application을 돌렸으나 entity manage factory가 생성되지 않고, user에 접근할 수 없다는 오류 메시지를 만났다.

```
org.springframework.beans.factory.BeanCreationException: Error creating bean with name 'entityManagerFactory' defined in class path resource [org/springframework/boot/autoconfigure/orm/jpa/HibernateJpaConfiguration.class]: Invocation of init method failed; nested exception is javax.persistence.PersistenceException: [PersistenceUnit: default] Unable to build Hibernate SessionFactory; nested exception is org.hibernate.exception.GenericJDBCException: Unable to open JDBC Connection for DDL execution
mysql error java.sql.SQLException: Access denied for user 'mtak'@'localhost' (using password: YES)
```

❗윈도우에 설치된 mysql command line을 사용하니 해결됐다.
하지만 그렇다 하여도 wsl mysql server에서 사용자 계정에 대해 외부 접근도 가능하게 권한을 주었었고, properties에서도 아래와 같은 형식으로 mysql_host로 외부 접근의 가능성을 열어 놓았는데 어째서 외부 접근의 형태로 커넥션이 불가했는데 원인을 모르겠다.

❓mysql 버젼이 업데이트 되면서 아래와 같은 오류가 떴다.

```
Loading class `com.mysql.jdbc.Driver'. This is deprecated. The new driver class is `com.mysql.cj.jdbc.Driver'. The driver 
```

❗application.properties 의 driver-class-name을 `com.mysql.cj.jdbc.Driver` 로 바꿔줘야했다.

### ✔REF

https://spring.io/guides/gs/accessing-data-mysql/

## 💡2022/02/19/토

### ✔할 일

jpa 공부

### ✔배운 내용

jpa 구조, multiplicity, 양방향/단방향 참조, 어노테이션 사용법, 연관관계주인 결정 방법

**연관 관계주인은 엔티티를 의미하는게 아니다. 어느 방향으로 참조를 하느냐이다. A->B인지 B->A인지!**

연관관계 주인은 외래키를 관리하는 엔티티가 시발점인 참조다. (= 외래키에 영향을 준다. 외래키 자리에 널 박을수도 있음)
주인 아닌 상대 엔티티는 (어쩌면 당연하지만 자기 멤버에 없는 )외래키에 영향을 줄 수 없고 (join으로 )단순 조회만 가능하다고 한다. 

### ✔이슈 리스트

### ✔회고록

멘토링을 3시간 넘게 받아서 새벽 공부만 할 수 있었다. 

### ✔고민한 지점



## 💡2022/02/20/일

### ✔할 일

\#40 보고서 작성
#37 광고 수정
#38 광고 리스팅
#39 로그인 구현

### ✔배운 내용

### ✔이슈 리스트

### ✔회고록

보고서 미리 조금씩 써 놓지 않은 것이 아쉽다. 배운 내용을 조금이라도 적었다면 기억하는게 더 많았을 것 같다. 

### ✔고민한 지점



