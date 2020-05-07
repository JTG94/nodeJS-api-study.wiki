# MySQL Explain (Query Plan)

- MySQL sql문 작성 시 성능을 향상시킬 수 있도록 도와주는 Mysql Explain에 대해 공부한 내용이다.

## 개요 
- MySQL 쿼리 옵티마이저는 쿼리를 실행할때 최적의 계획을 세운다. 그 계획을 Database용어로 '실행계획'`(Query Plan)`이라고 하는데, MySQL에서는 `Explain`키워드를 이용해 실행계획에 대한 정보를 살펴 볼 수 있다.

- 옵티마이저는 비용 기반으로 어떤 실행 계획으로 쿼리를 실행했을 때 비용이 얼마나 발생하는지를 계산하여 비용이 가장 적은 것을 선택(어디까지나 추정 값으로 정확한 비용은 실행 전까지 전확하게는 알 수 없다)

- 이는 이슈가 발생하는 문제의 쿼리를 이해하고, 어떻게 최적화 할지에대한 insight를 제공하는 매우 강력한 도구가 될 수 있다. 

- MySQL 옵티마이저 구조
![image](uploads/d878b9ce1830601696544153ee50a3e3/image.png)

## Understanding Explain's Output
- 먼저, 사용방법은 쿼리문 앞에 `explain` 키워드를 붙여 질의 하면 된다.
- 5.6버전 부터는 JSON 형식의 출력도 가능.
- MySQL Workbench와의 결합으로 시각화할 수도 있다.

> 예시
![image](uploads/8c0f0e4e2681dd2947a5aa30cba94b8a/image.png)

- 위와 같이 explain의 output으로는 `id`, `select_type`, `table`, `type`, `possible_keys`, `key`, `key_len`, `ref`, `rows`, `Extra`로 구성되어 있다.

### id
- 쿼리 안에 있는 각 `select`문에 대한 순차 식별자, 이 순서대로 select문이 실행 됨.
<hr>

### select_type 
- select 문의 유형을 말한다. 각 유형은 아래와 같다.

유형 | 의미
----- | -----
SIMPLE | `서브쿼리`나 `union`이 없는 가장 단순한 select문
PRIMARY | 가장 바깥에 있는 select 문
DERIVED | from 문 안에 있는 서브쿼리의 select 문  
SUBQUERY | 가장 바깥의 select 문에 있는 `서브쿼리`
DEPENDENT SUBQUERY | 기본적으로 `SUBQUERY`와 같은 유형이며, 가장 바깥의 select문에 `의존성`을 가진 서브쿼리의 select 문
UNCACHEABLE SUBQUERY | 
UNION | union 문의 두번째 select 문
DEPENDENT UNION | 바깥 쿼리에 의존성을 가진 union문의 두번째 select 문
<hr>

### table
- 참조되는 테이블을 말한다.
<hr>

### type
- MySQL이 어떤식으로 테이블들을 조인하는지를 나타내는 항목. `중요`
- 이 타입을 분석함으로써 어떤 인덱스가 사용되고 사용되지 않았는지를 알 수 있고, 이를 통해 어떤식으로 쿼리가 튜닝되어야하는지에 대한 `insight`를 제공하기 때문.
- 각 유형은 아래와 같다.

유형 | 의미
----- | -----
system | 0개 또는 하나의 row를 가진 테이블.
const | 테이블에 조건을 만족하는 레코드가 하나일 때, 상수 취급
eq_ref | `primary key`나 `unique not null column`으로 생성된 인덱스를 사용해 조인을 하는 경우이다. `const` 방식 다음으로 빠른 방법
ref | 인덱스로 지정된 컬럼끼리의 '=' , '<=>' 와 같은 연산자를 통한 비교로 수행되는 조인
index_merge | 
unique_subquery | 오직 하나의 결과만을 반환하는 'IN'이 포함된 서브쿼리의 경우
index_subquery | `unique_subquery`와 비슷하지만 여러개의 결과를 반환
range | 특정한 범위의 rows들을 매칭시키는데 인덱스가 사용된 경우. BETWEEN이나 IN, '>', '>=' 등이 사용될 때.
all | 조인시에 모든 테이블의 모든 row를 스캔하는 경우. 물론 성능이 가장 좋지 않음.
<hr>

### possible_keys
- 테이블에서 row를 매핑시키기 위해 사용 가능한 (사용하지 않더라도) 키를 보여 줌.
<hr>

### key 
- 실제 쿼리 실행에 사용된 `key`의 목록. 이 항목에는 `possible_keys` 목록에 나타나지 않은 인덱스도 포함 될 수 있음.
<hr>

### ref
- key column에 지정된 인덱스와 비교되는 `cloumn` 또는 `constants`를 보여준다. 
<hr>

### rows
- 결과 산출에 있어 접근되는 record의 숫자. `조인문`이나 `서브쿼리` 최적화에 있어서 중요한 항목.
<hr>

### Extra
- 실행계획에 있어서 부가적인 정보를 보여 줌.
- 각 유형은 아래와 같다.

유형 | 의미
----- | -----
distinct | 조건을 만족하는 레코드를 찾았을 때 같은 조건을 만족하는 또 다른 레코드가 있는지 검사하지 않음
not exist | left join 조건을 만족하는 하나의 레코드를 찾았을 때 다른 레코드의 조합은 더 이상 검사하지 않음
range checked for each record | 최적의 인덱스가 없는 차선의 인덱스를 사용한다는 의미.
using filesort | mysql이 정렬을 빠르게 하기 위해 부가적인 일을 한다.
using index | select 할때 인덱스 파일만 사용
using temporary | 임시 테이블을 사용한다. `order by` 나 `group by` 할때 주로 사용
using where | 조건을 사용한다는 의미.











> 참고: https://denodo1.tistory.com/306 , https://cheese10yun.github.io/mysql-explian/#filtered-1
