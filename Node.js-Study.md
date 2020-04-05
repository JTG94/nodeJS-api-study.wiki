# Node.js 스터디 및 테스트주도개발(TDD)


## TDD 란?
- Test Driven Development의 약어로 테스트 주도 개발을 의미함.
- 테스트가 개발을 이끌어 나가는 형태의 개발방법론.
- 선 테스트 코드 작성 -> 후 구현
- 시간은 오래걸릴 수 있으나 유지보수 시점에서 큰 효과를 발휘 

**대부분의 경우 프로젝트를 개발하는 시간보다 유지보수하는데 시간이 더 소요된다.**

**실제 이번 연습을 통해 통합테스트가 모두 작성 되어있으니 코드 리팩토링과정에서 (라우터를 활용하여 비즈니스로직 분리 및 파일 분리) 해당 기능이 잘 동작하는지 바로바로 확인할 수 있기 때문에 부담이 덜했고 시간도 단축됨을 느꼈다.**

## Node.js에서 TDD를 위한 3가지 라이브러리 
> 1. Mocha(모카)
- 테스트 코드를 실해시켜 주는 테스트 러너 
- Test suite : 테스트 환경으로 모카에서는 describe()로 구현
- Test case : 실제 테스트를 말하며 모카에서는 it()으로 구현
- 자세한 사항은 mocha.org 참고

> 2. Should
- Node 공식 문서의 Assert 항목을 보면 테스트 코드에서는 assert를 사용하는 것을 권장하지않음.
- Should는 검증을 위한 서드파티 라이브러리
- 가독성이 높은 테스트 코드를 만들 수 있음

> 3. SuperTest
- 단위 테스트 : 함수의 기능 테스트
- 통합 테스트 : API의 기능 테스트 
- SuperTest는 node의 웹프레임워크인 express 통합 테스트용 라이브러리
- 내부적으로 express 서버를 구동시켜 실제 요청을 보낸 뒤 결과를 검증
- request(app) -> 이부분이 내부적으로 express 서버를 구동하는 것
- 실행은 mocha를 활용한다

<hr>



# Node.js
## Node의 특징 
- v8 엔진을 사용 -> 자바스크립트 코드 해석기 
- 이벤트 기반의 비동기 I/O 프레임 워크
- 모듈 시스템
- 싱글 쓰레드

### 1.이벤트 기반 비동기 I/O 

![](https://t1.daumcdn.net/cfile/tistory/22312A4452FD6C910E)
> image url : https://t1.daumcdn.net/cfile/tistory/22312A4452FD6C910E
- 모든 요청을 이벤트 형식으로 처리 
- internal C++ threadpool은 무거운 작업을 위임받아 처리하는 worker이다
- Event Loop(이벤트 큐)는 싱글 쓰레드

### 2. 모듈 시스템 
- 브라우저에서는 윈도우 컨텍스트를 사용하거나, RequestJS같은 의존성 로드를 사용함
- Node는 파일 형태로 모듈을 관리할 수 있는 CommonJS로 구현 (기본모듈, 써드파티모듈, 사용자정의 모듈)
- require을 사용하여 모듈을 추출하여 사용한다. 
<hr>



# Express 모듈 
- http 모듈만 사용하기에는 한계가 있다.
- node.js로 만들어진 web framework 임
- 5가지의 개념 (애플리케이션, 미들웨어, 라우팅, 요청객체, 응답객체)
- http에도 response, request 객체가 있지만 express는 한번 더 감싸서 좀더 편리하게 사용 할 수 있도록 메서드 형태로 제공 

### 1. 애플리케이션 
- express 인스턴스를 애플리케이션이라 함
- 서버에 필요한 기능인 미들웨어는 애플리케이션에 추가하여 사용
- 라우팅 설정 가능
- 서버를 요청 대기 상태로 만들 수 있다


### 2. 미들웨어
- 미들웨어는 함수들의 연속
- 미들웨어 사용시 app.use() 활용
- 미들웨어는 인터페이스가 정해져 있다. (req, res, next)
- 미들웨어 함수는 로직이 끝나면 마지막에 next()를 호출 해 줘야 함
- 다른 사람이 작성한 서드파티 미들웨어를 사용할 수 있음 (npm install)

- 에러 미들웨어 : 에러를 처리하거나 next()로 에러를 넘겨주는 역할

### 3. 라우팅
- 요청한 url에 대해 적절한 핸들러 함수로 연결해 주는 기능
- 애플리케이션의 get(), post() 메서드로 구현 가능
- 라우팅을 위한 전용 Router 클래스 사용가능 

### 4. 요청 객체 
- 클라이언트 요청 정보를 담는 객체
- http 모듈의 request 객체를 래핑한 것

<hr>


# 시퀼라이져 (Sequelize)
- node 진영의 가장 많이 사용하는 ORM
- 데이터 베이스를 객체로 추상화 해 놓은 것 
- 쿼리를 직접 작성하는 대신 ORM 메서드로 데이터 관리 

> Example
- 삽입 쿼리  
insert users ('name') values('alice');
-> User.create({name: 'alice});

- 조회 쿼리
select * from users;
-> User.findAll();

- 수정 쿼리
update users set name = 'bek' where id=1;
-> User.update({name: 'bek'}, {where: {id:1}});

- 삭제 쿼리
delete from users where id = 1;
-> User.destroy({where: {id:1}});

**위에서 User를 모델이라고 한다.**

## 모델 (Model)
- 데이터베이스 테이블을 ORM으로 추상화 한 것
- sequelize.define() : 모델 정의
- sequelize.sync() : 데이터베이스 연동






