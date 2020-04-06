# ES6 란?
- ECMAScript : 자바스크립트 언어의 표준 (6번째 에디션)


# ES6 특징 
## 1. Classes
- class 문법을 제공한다.
- constructor 메소드도 사용할 수 있고 extends를 통해서 클래스 상속도 가능


## 2. let & const
### const (상수)
- const는 블록 범위, 값이 지정되면 나중에 바꿀 수 없다.
- 재선언도 불가

### let (지역변수)
- let은 블록 범위, 값이 지정되어도 값을 바꿀 수 있다.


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

# JavaScript Generator와 Yield 
## Generator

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
