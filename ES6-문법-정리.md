# ES6 란?
- ECMAScript : 자바스크립트 언어의 표준 (6번째 에디션)


# ES6 특징 
## 1. Classes
- class 문법을 제공한다.
- constructor 메소드도 사용할 수 있고 extends를 통해서 클래스 상속도 가능


## 2. let & const (scope)
### const (상수)
- const는 블록 범위, 값이 지정되면 나중에 바꿀 수 없다.
- 재선언도 불가
```
function home() {
    const list = ["apple", "orange", "watermelon"];
    list.push("banana");
    console.log(list);
}

home();
```
> 결과 : [ 'apple', 'orange', 'watermelon', 'banana' ]
- const를 사용하더라도 배열과 오브젝트의 값을 변경하는 것은 가능.
- immutable array 

### let (지역변수)
- let은 블록 범위, 값이 지정되어도 값을 바꿀 수 있다.
> 가이드 <br>
>          1. const를 기본으로 사용한다. <br>
>          2. 변경이 될 수 있는 변수는 let을 사용한다. <br>
>          3. var는 사용하지 않는다.

## 3. Arrow Function
- 함수 간결, 코드 단축
- Arrow Function은 자신만의 this를 생성하지 않는다. 
- Arrow Function은 자신의 this가 바인드 되지 않기 때문에 함수의 스코프에서 this가 적용된다.


## 4. Modules
- Export, Import를 활용하여 function이나 variable 들을 다른 곳에서 사용 가능


## 5. Promises
- 비동기 프로세싱을 위해 사용된다. (Asynchronously)
- 가독성이 좋으며 중첩된 콜백의 단점을 완화
### Promise의 세가지 상태
- 대기중(pending)
- 이행됨(fulfilled)
- 거부됨(rejected)
- ES8 부터는 async/await가 생겨나면서 프로미스에서 처리할 수 없던 순서 처리를 할 수 있게 되었다.


```
var promiseTest = (num) => {
    return new Promise((resolve, reject) => {
        if (num > 3) {
            resolve(num)
        } else {
            reject("err")
        }
    }
}

promiseTest(5)
    .then(val => console.log(val)) // 5
    .catch(err => console.log(err))
```
참고 : 
https://woowabros.github.io/experience/2017/12/01/es6-experience.html
https://noahlogs.tistory.com/26



callback -> Promise -> Generator(Co) -> async/await

# JavaScript Co 및 Generator와 Yield 
## Co
- JavaScript 코드를 Java, Python, PHP처럼 동기식으로 표현할 수 있다.
- generator를 마지막 까지 실행시켜주고, 실행결과로 promise 리턴
- wrap 함수를 사용하면 generator 함수를 프로미스를 반환하는 함수로 변환 가능
- try-catch 사용
- generator와 async/await 유사점

function* () -> async function()
yield -> await 

## Generator
- Generator는 쉽게 말해 Iterator의 반대쪽을 의미
- Iterator가 값을 읽어오기 위한 인터페이스라면 Generator는 값을 쓰기 위한 인터페이스
```
function*<함수 명>(<파라미터>){
   syntax;
}
```
- 위 코드에서 *를 붙이는 함수가 generator 임.
- 일반적인 함수와 다르게 내부에서 yield라는 문법 사용 가능.
- yield는 return처럼 함수를 종료한다. 다만, 함수를 재 호출(next())할 경우 해당 지점에서 시작한다.
- generator의 함수를 호출할 경우, 이는 함수의 호출이라고 생각하기 보단 함수를 시행하는 standby상태가 된다고 생각해야한다.
- next() - generator를 실행한다. yield구문까지 실행하고 종료한다. 또한 재 호출 시 마지막 yield지점에서 시작한다.
- next()를 사용해야 함수를 실행하게 되는 것.
- generator는 값을 그냥 던지는게 아니라 object로 감싸서 던짐.
- value : return 된 값 done : generator가 마지막 yield구문까지 실행했느냐의 의미
- yield* : generator함수에서 iterator(generator가 활성화된 상태)를 반환할때 사용
### 예제
```
function* func1() {
    yield 42;
}

function* func2() {
    yield* func1();
}

const iterator = func2();

console.log(iterator.next().value)
```
- func1은 generator인데 func2 역시 generator이다. 
- 이때 func2의 반환 값에 잘보면 yield*
- 가능한 선택지는 아래 3가지
1. yield func1() : 반환결과가 iterator가 되지만 반환 된 것도 iterator
2. yield func1 : 반환결과가 iterator가 아니라 generator함수이므로 반복자를 이용하여 함수 호출 해야 됨.
3. yield* func1() : func2의 반환결과가 반복자인건 1번과 같으나 자기 자신이 func1 반복자가 되는 것
- 이처럼 반복자가 반복자를 호출하는 경우는 yield*문법을 사용하는게 좋다.


### 특이한 예제
```
function* foo() {
    console.log(yield);
    console.log(yield);
    console.log(yield);
}
let g = foo();
g.next();
g.next(1);
g.next(2);
g.next(3);
```
- yield로 반환하는게 없다. 
- 함수로 반대로 값을 던질 수 있다. 
- 첫번 째 next때는 값을 전달 할 수 없다.
- 두번째 호출 때는 마지막에서 실행한 yield 시점에서 시작하는데 이 때 next에 값을 실을 수 있다.
- 이를 통해서 비동기 콜에서 함수끼리 통신하게 만들 수도 있다.

참고 : https://kamang-it.tistory.com/entry/JavaScript-16Generator%EC%99%80-Yield

https://meetup.toast.com/posts/73
# 펼침연산자 (Spread Operator)
- ...를 사용 
- 새로운 공간을 할당받아 복사 함. (참조 x)
- 배열에는 수많은 메서드가 있으므로 조작과 부수 효과로 인한 문제가 생길 수 있다.
- 펼침 연산자를 사용하면 최소한의 코드로 배열을 빠르게 생성하고 조작할 수 있다. (Array, Map, Object 등의 컬렉션)
- 기존 컬렉션을 조작하지 않음


# 언더스코어 
- 코딩을 도와주는 자바스크립트 라이브러리로 매우 작은 용량에 80여가지의 function을 제공.
- npm i underscore --save 후 var _ = require('underscore'); 로 사용
- 언더스코어 함수 중에는 ES5, ES6를 거쳐 내장함수로 이미 지원하는 함수들이 있으므로 이미 브라우저 내장함수로 지원하고있다면 성능을 위해 내장함수 이용

- Context : bind로 묶어준다. 
- iteratee : 반복처리 시키는 내용
> context를 지정하지 않았을 경우 list의 내용들이 iteratee를 통해 처리 됨.
> context가 있을 경우 this로 바인딩한다.

## Collection Functions (Arrays or Objects)
- each : 각 요소에 iteratee를 적용한 결과를 리턴
- map : each와 비슷하지만 새로운 컬렉션을 만듬
- reduce : 입력받은 리스트로부터 하나의 결과를 작성
- reduceRight : reduce를 오른쪽부터 이어붙임
- find : iteratee의 반환값이 true인 첫번째 값을 반환
- filter : find와 다르게 true인 값을 리스트로 반환
- where : list의 각 value에서 리스트에서 key-value값이 맞는 모든 properties를 반환
- findWhere : where와 비슷하지만 처음값 하나만 리턴
- reject : true면 포함 false면 제외
- every : list내 모든게 참이여야 true를 반환
- some : 하나라도 참이면 true
- contains : list에 해당 value값이 있으면 참 (인덱스 설정도 가능)
- invoke : list에서 methodName을 정의하면 해당 method를 이용 return값 반환
- pluck : list에 property 이름이 동일한 값을 받아 새로운 리스트를 만든다.
- max : 최대값 반환
- min : 최소값 반환
.
.
.
이 외에도 많은 function들이 있다. 아래 사이트 참고 
참고 : https://harrythegreat.tistory.com/entry/%EC%96%B8%EB%8D%94%EC%8A%A4%EC%BD%94%EC%96%B4-%EC%A0%95%EB%A6%AC