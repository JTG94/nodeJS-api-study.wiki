# GraphQL

## GraphQL이란?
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
https://tech.kakao.com/2019/08/01/graphql-basic/

## GraphQL vs REST API
- REST API
    - URL, METHOD등을 조합하기 때문에 다양한 EndPoint가 존재
    - 각 EndPoint마다 데이터베이스 SQL 쿼리가 달라짐
    - 필요에 따라 여러번의 네트워크 호출이 필요
- GraphQL
    - 단 하나의 EndPoint 존재
    - 스키마 타입마다 데이터베이스 SQL 쿼리가 달라짐
    - 한번의 네트워크 호출로 처리할 수 있음

## GraphQL의 구조
### 쿼리/뮤테이션(query/mutation)
- 쿼리 : 데이터를 읽는데(R) 사용
- 뮤테이션 : 데이터를 변조(CUD)하는데 사용 
> `이는 개념적인 규약이지 내부적으로는 사실상 별 차이가 없음`
