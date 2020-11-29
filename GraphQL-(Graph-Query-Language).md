# GraphQL (Graph Query Language)

## GraphQL (Graph Query Language)이란?
- GraphQL은 페이스북이 2012년에 개발하여 2015년에 공개적으로 발표된 데이터 질의어이다.
- GraphQL은 REST 및 부속 웹서비스 아키텍처를 대체할 수 있다.
- 클라이언트는 필요한 데이터의 구조를 지정할 수 있으며, 서버는 정확히 동일한 구조로 데이터를 반환한다.
- GraphQL은 사용자가 어떤 데이터가 필요한 지 명시할 수 있게 해주는 강타입 언어이다.
- 이러한 구조를 통해 불필요한 데이터를 받게 되거나 필요한 데이터를 받지 못하는 문제를 피할 수 있다.
- 주요 GraphQL 클라이언트로는 아폴로 클라이언트와 Relay등이 있다. GraphQL 서버는 여러 언어로 구현되어 있는데, JavaScript, Python, Ruby, Java, C#, Scala, Go, 엘릭서, 얼랭, PHP, 클로져 등의 언어로 구현되어 있다.

## GraphQL(gql)과 Structed Query Language(sql)과의 차이
- sql
    - 데이터베이스 시스템에 저장된 데이터를 효율적으로 가져오는 것이 목적
    - sql은 주로 백앤드 시스템에서 작성하고 호출
```sql
SELECT plot_id, species_id, sex, weight, ROUND(weight / 1000.0, 2) FROM surveys;
```
- gql
    - 웹 클라이언트가 데이터를 서버로 부터 효율적으로 가져오는 것이 목적
    - gql은 주로 클라이언트 시스템에서 작성하고 호출
```
{
  hero {
    name
    friends {
      name
    }
  }
} 
```
- 서버사이드 gql 애플리케이션은 gql로 작성된 쿼리를 입력으로 받아 쿼리를 처리한 결과를 다시 클라이언트로 응답
- HTTP API 자체가 특정 데이터베이스나 플렛폼에 종속적이지 않은것 처럼 마찬가지로 gql 역시 어떠한 특정 데이터베이스나 플렛폼, 네트워크 방식에 종속적이지 않음.

## GraphQL 파이프라인
 <img src="http://tech.kakao.com/files/graphql-pipeline.png">

## GraphQL vs REST API
- REST API
    - URL, METHOD등을 조합하기 때문에 다양한 EndPoint가 존재
    - 각 EndPoint마다 데이터베이스 SQL 쿼리가 달라짐
    - 필요에 따라 여러번의 네트워크 호출이 필요
    - 프론트앤드 프로그래머는 백앤드 프로그래머가 작성하여 전달하는 API의 request/response 형식에 의존
- GraphQL
    - 단 하나의 EndPoint 존재
    - 스키마 타입마다 데이터베이스 SQL 쿼리가 달라짐
    - 한번의 네트워크 호출로 처리할 수 있음
    - 백앤드 API에 의존도가 많이 사라지지만 데이터 schema에 대한 협업 의존성은 존재
 <img src="http://tech.kakao.com/files/graphql-stack.png">
 <img src="http://tech.kakao.com/files/graphql-mobile-api.png">

## GraphQL의 구조
### 쿼리/뮤테이션(query/mutation)
- 쿼리 : 데이터를 읽는데(R) 사용
- 뮤테이션 : 데이터를 변조(CUD)하는데 사용 
> `이는 개념적인 규약이지 내부적으로는 사실상 별 차이가 없음`

### 리졸버(resolver)
- gql에서 데이터를 가져오는 구체적인 과정
- gql 쿼리문 파싱은 대부분의 gql 라이브러리에서 처리를 하지만 데이터를 가져오는 구체적인 과정을 프로그래머가 직접 구현해야 됨
- 데이터 source의 종류에 상관 없이 구현이 가능
- gql 쿼리에서는 각각의 필드마다 함수가 하나씩 존재하는데 이러한 함수를 `리졸버(resolver)`라고 한다.

## 실습
- node 진영의 대표적인 웹프레임워크인 `express.js`를 활용하여 간단한 실습을 진행해 본다.

### 필요 모듈
- 먼저 express-generator로 프로젝트를 생성 후 아래 두 모듈을 추가적으로 설치해준다.
```
npm i --save graphql // graphql 모듈 설치
npm i --save express-graphql // express 와 graphql 사이의 어뎁터 역할 모듈 설치
```

- app.js 상단에 해당 모듈들을 추가한다.
```javascript
var { graphqlHTTP } = require('express-graphql');
var Graphql = require('graphql');
```

- schema를 등록한다
```javascript
const schema = Graphql.buildSchema(`
  type Query {
    hello: String
  }
`);
```

- resolver를 작성한다.
```javascript
const root = {
  hello: () => {
    return 'Hello world!';
  },
};
```

- app.use를 통해 graphql 엔드포인트를 등록해 준다.
```javascript
app.use('/graphql', graphqlHTTP({
  schema: schema,
  rootValue: root,
  graphiql: true
}))
```

- 서버 실행 후 `http://localhost:3000/graphql`로 접속하면 아래와 같은 graphql에서 제공하는 테스트 툴이 나온다. 
이미지 1

- request
```
{
   hello
}
```
- response
```
{
  "data": {
    "hello": "Hello world!"
  }
}
```

- 프론트엔드에서 요청을 보낼때는 아래와 같이 요청을 하면 된다. 

```javascript
fetch('/graphql', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Accept': 'application/json',
  },
  body: JSON.stringify({query: "{ hello }"})
})
  .then(r => r.json())
  .then(data => console.log('data returned:', data));
```
- 요청의 결과로 root 변수내에 선언했던 hello 함수의 리턴값을 받았다.

### CRUD를 구현해보자

- 스키마 정의
```javascript
const schema = Graphql.buildSchema(`
  // User 스키마 정의
  type User {
    id : ID!
    nickname : String!
    gender : String!
  }
  // 요청시 id를 인자값으로 받을 수 있음 Read
  type Query {
    getUser(id : ID!) : User
  }
  // 데이터 입력시 들어가야 될 값을 정의
  input UserInput {
    nickname : String!
    gender : String!
  }
  // Mutation : 입력, 수정, 삭제 요청에 대해 필요한 값들과 반환값 정의
  type Mutation {
    updateUser(id : ID!, input : UserInput) : User
    createUser(input : UserInput) : User
    deleteUser(id : ID!) : String
  }
  // ! : 반환값이나 인자값 타입을 정의할때 !를 붙이면 유효성 검사를 수행해줌
`);
```

- 리졸버 구현
```javascript
const root = {
  createUser: ({ input }) => {
    const id = require('crypto').randomBytes(10).toString('hex');
    Users[id] = new User(id, input);
    return Users[id];
  },
  getUser: ({ id }) => {
    console.log(Users);
    return Users[id];
  },
  updateUser: ({ id, input }) => {
    Users[id] = new User(id, input);
    return Users[id];
  },
  deleteUser: ({ id }) => {
    delete Users[id];
    return "Delete Complete";
  }
};

class User {
  constructor(id, { nickname, gender }) {
    this.id = id;
    this.nickname = nickname;
    this.gender = gender;
  }
}

const Users = {}; // 임시 DB역할
```

### CreateUser
- 이미지

### getUser
- 이미지
- 이미지 2 선택적으로 값을 가져올수 있다.

### updateUser

### deleteUser

###

## 결론

### 장점
- gql은 퍼포머스적인 장점이 분명히 존재
- 생산성 향상
- 기존 백앤드-프론트앤드 협업 문화를 많이 바꿀 것
- 에자일하게 웹사이트 프로젝트를 진행하는데 많은 도움이 될 것
- 클라이언트가 필요한 데이터만 반환할 수 있음
- REST에 비해 under fetch, over fetch가 적음
- 1번의 호출로 원하는 데이터를 한번에 가져올 수 있음

### 단점
- 백앤드, 클라이언트 개발자 양쪽 다 러닝커브가 있음.
- 캐싱 기능의 구현이 복잡
- 파일, 이미지 전송 등을 직접 구현해야 함.

결론 : `REST와 GQL 모두 장단이 있으며 서비스에 따라 잘 판단하여 활용해야 함.(두개다 구현 하는것도 가능)`