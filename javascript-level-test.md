# JavaScript 레벨 테스트

프론트엔드 개발자의 JavaScript 핵심 개념 이해도를 평가하기 위한 테스트입니다.

---

## 1. 실행 컨텍스트 (Execution Context)

### 📝 문제

다음 코드의 실행 결과를 예측하고, 그 이유를 설명하세요.

```javascript
var a = 1;
function outer() {
  console.log(a); // (1)
  var a = 2;

  function inner() {
    console.log(a); // (2)
    var a = 3;
    console.log(a); // (3)
  }

  inner();
  console.log(a); // (4)
}

outer();
console.log(a); // (5)
```

### ✅ 정답

```
(1) undefined
(2) undefined
(3) 3
(4) 2
(5) 1
```

### 💡 풀이

**실행 컨텍스트**는 코드가 실행되는 환경으로, 변수 객체(Variable Object), 스코프 체인(Scope Chain), this 바인딩 정보를 담고 있습니다.

**단계별 분석:**

1. **전역 실행 컨텍스트 생성**
   - 변수 `a`가 호이스팅되어 `undefined`로 초기화
   - 이후 `a = 1` 할당

2. **outer() 호출 시 outer 실행 컨텍스트 생성**
   - 지역 변수 `a`가 호이스팅되어 `undefined`로 초기화
   - **(1)**: 아직 할당 전이므로 `undefined` 출력
   - 이후 `a = 2` 할당

3. **inner() 호출 시 inner 실행 컨텍스트 생성**
   - 지역 변수 `a`가 호이스팅되어 `undefined`로 초기화
   - **(2)**: 아직 할당 전이므로 `undefined` 출력
   - `a = 3` 할당
   - **(3)**: `3` 출력

4. **inner 실행 컨텍스트 종료**
   - **(4)**: outer의 `a`인 `2` 출력

5. **outer 실행 컨텍스트 종료**
   - **(5)**: 전역의 `a`인 `1` 출력

> 💡 **핵심 포인트**: `var`로 선언된 변수는 함수 스코프를 가지며, 선언부만 호이스팅되고 할당은 제자리에서 이루어집니다.

---

## 2. 호이스팅 (Hoisting)

### 📝 문제

다음 코드의 실행 결과를 예측하세요.

```javascript
console.log(x); // (1)
console.log(y); // (2)
console.log(z); // (3)

var x = 1;
let y = 2;
const z = 3;

console.log(x); // (4)

foo();
bar();

function foo() {
  console.log("foo"); // (5)
}

var bar = function() {
  console.log("bar");
};
```

### ✅ 정답

```
(1) undefined
(2) ReferenceError: Cannot access 'y' before initialization
```
(2)에서 에러가 발생하여 이후 코드는 실행되지 않습니다.

만약 (2), (3)을 주석 처리하면:
```
(1) undefined
(4) 1
(5) foo
TypeError: bar is not a function
```

### 💡 풀이

**호이스팅 규칙:**

| 선언 방식 | 호이스팅 | 초기화 시점 | TDZ |
|----------|---------|------------|-----|
| `var` | O | 선언과 동시에 `undefined` | X |
| `let` | O | 실제 선언문에서 | O |
| `const` | O | 실제 선언문에서 | O |
| 함수 선언문 | O | 선언과 동시에 함수 전체 | X |
| 함수 표현식 | 변수 규칙 따름 | 변수 규칙 따름 | 변수 규칙 따름 |

**TDZ(Temporal Dead Zone)**: `let`과 `const`는 호이스팅되지만, 선언문 이전에 접근하면 ReferenceError가 발생합니다.

**함수 선언문 vs 함수 표현식:**
- `function foo() {}`: 함수 전체가 호이스팅
- `var bar = function() {}`: `bar`는 `undefined`로 호이스팅, 함수는 할당 시점에 저장

---

## 3. 클로저 (Closure)

### 📝 문제 1

다음 코드의 실행 결과를 예측하세요.

```javascript
function createCounter() {
  let count = 0;

  return {
    increment: function() {
      count++;
      return count;
    },
    decrement: function() {
      count--;
      return count;
    },
    getCount: function() {
      return count;
    }
  };
}

const counter1 = createCounter();
const counter2 = createCounter();

console.log(counter1.increment()); // (1)
console.log(counter1.increment()); // (2)
console.log(counter2.increment()); // (3)
console.log(counter1.getCount()); // (4)
console.log(counter2.getCount()); // (5)
```

### ✅ 정답

```
(1) 1
(2) 2
(3) 1
(4) 2
(5) 1
```

### 💡 풀이

**클로저**는 함수와 그 함수가 선언된 렉시컬 환경의 조합입니다. 내부 함수가 외부 함수의 변수에 접근할 수 있으며, 외부 함수가 종료된 후에도 그 변수를 참조할 수 있습니다.

- `counter1`과 `counter2`는 각각 독립적인 `count` 변수를 가진 클로저를 생성
- 각 카운터의 메서드들은 자신만의 `count`를 참조
- 이를 통해 **데이터 은닉(캡슐화)** 구현 가능

---

### 📝 문제 2 (클래식 문제)

다음 코드의 실행 결과와 의도대로 동작하게 수정하는 방법을 설명하세요.

```javascript
for (var i = 0; i < 3; i++) {
  setTimeout(function() {
    console.log(i);
  }, 1000);
}
```

### ✅ 정답

**실행 결과:**
```
3
3
3
```

**수정 방법 1: let 사용**
```javascript
for (let i = 0; i < 3; i++) {
  setTimeout(function() {
    console.log(i);
  }, 1000);
}
// 출력: 0, 1, 2
```

**수정 방법 2: 즉시 실행 함수(IIFE)**
```javascript
for (var i = 0; i < 3; i++) {
  (function(j) {
    setTimeout(function() {
      console.log(j);
    }, 1000);
  })(i);
}
// 출력: 0, 1, 2
```

**수정 방법 3: setTimeout 세 번째 인자**
```javascript
for (var i = 0; i < 3; i++) {
  setTimeout(function(j) {
    console.log(j);
  }, 1000, i);
}
// 출력: 0, 1, 2
```

### 💡 풀이

- `var`는 함수 스코프이므로 루프 전체에서 하나의 `i`를 공유
- setTimeout 콜백이 실행될 때 `i`는 이미 3이 됨
- `let`은 블록 스코프이므로 각 반복마다 새로운 `i` 바인딩 생성
- IIFE는 각 반복에서 `i`값을 클로저로 캡처

---

## 4. this 바인딩

### 📝 문제

다음 코드의 실행 결과를 예측하세요.

```javascript
const obj = {
  name: 'object',
  regularFunc: function() {
    console.log('regular:', this.name); // (1)

    function inner() {
      console.log('inner:', this.name); // (2)
    }
    inner();

    const arrowInner = () => {
      console.log('arrow:', this.name); // (3)
    };
    arrowInner();
  },
  arrowFunc: () => {
    console.log('arrow method:', this.name); // (4)
  }
};

obj.regularFunc();
obj.arrowFunc();

const detached = obj.regularFunc;
detached(); // (5), (6), (7)
```

### ✅ 정답

```
(1) regular: object
(2) inner: undefined (strict mode에서는 TypeError)
(3) arrow: object
(4) arrow method: undefined
(5) regular: undefined
(6) inner: undefined
(7) arrow: undefined
```

### 💡 풀이

**this 바인딩 규칙:**

| 호출 방식 | this 바인딩 |
|----------|------------|
| 메서드 호출 (`obj.method()`) | 호출한 객체 |
| 일반 함수 호출 | 전역 객체 (strict mode: undefined) |
| 생성자 호출 (`new`) | 새로 생성된 인스턴스 |
| `call`, `apply`, `bind` | 명시적으로 지정한 객체 |
| 화살표 함수 | 상위 스코프의 this (렉시컬 this) |

**분석:**
1. **(1)**: `obj.regularFunc()`로 호출 → `this`는 `obj`
2. **(2)**: `inner()`는 일반 함수 호출 → `this`는 전역/undefined
3. **(3)**: 화살표 함수는 `regularFunc`의 `this`를 상속 → `obj`
4. **(4)**: 화살표 함수 메서드는 정의 시점의 상위 스코프 this → 전역
5. **(5-7)**: `detached()`는 일반 함수 호출 → `this`는 전역/undefined

> 💡 **핵심 포인트**: 화살표 함수는 자신만의 this를 갖지 않고 렉시컬 스코프의 this를 사용합니다.

---

## 5. 이벤트 루프 (Event Loop)

### 📝 문제

다음 코드의 실행 결과를 순서대로 예측하세요.

```javascript
console.log('1');

setTimeout(() => {
  console.log('2');
}, 0);

Promise.resolve()
  .then(() => {
    console.log('3');
  })
  .then(() => {
    console.log('4');
  });

setTimeout(() => {
  console.log('5');
  Promise.resolve().then(() => {
    console.log('6');
  });
}, 0);

Promise.resolve().then(() => {
  console.log('7');
  setTimeout(() => {
    console.log('8');
  }, 0);
});

console.log('9');
```

### ✅ 정답

```
1
9
3
7
4
2
5
6
8
```

### 💡 풀이

**이벤트 루프 실행 순서:**

1. **Call Stack (동기 코드)** - 먼저 모두 실행
2. **Microtask Queue** - Promise, queueMicrotask, MutationObserver
3. **Macrotask Queue** - setTimeout, setInterval, I/O, UI rendering

**실행 흐름:**

```
[Call Stack]
1. console.log('1') → 출력: 1
2. setTimeout 콜백을 Macrotask Queue에 등록
3. Promise.then 콜백들을 Microtask Queue에 등록
4. 두 번째 setTimeout 콜백을 Macrotask Queue에 등록
5. Promise.then 콜백을 Microtask Queue에 등록
6. console.log('9') → 출력: 9

[Microtask Queue 처리]
7. console.log('3') → 출력: 3
8. console.log('7') → 출력: 7 (+ setTimeout을 Macrotask에 등록)
9. console.log('4') → 출력: 4

[Macrotask Queue 처리 - 첫 번째]
10. console.log('2') → 출력: 2

[Macrotask Queue 처리 - 두 번째]
11. console.log('5') → 출력: 5
    [Microtask 처리]
12. console.log('6') → 출력: 6

[Macrotask Queue 처리 - 세 번째]
13. console.log('8') → 출력: 8
```

> 💡 **핵심 포인트**: 각 Macrotask 실행 후에는 Microtask Queue가 비워질 때까지 모든 Microtask를 처리합니다.

---

## 6. 얕은 복사와 깊은 복사

### 📝 문제

다음 코드의 실행 결과를 예측하세요.

```javascript
const original = {
  name: 'Kim',
  age: 30,
  address: {
    city: 'Seoul',
    zip: '12345'
  },
  hobbies: ['reading', 'gaming']
};

// 복사 방법 1: 스프레드 연산자
const copy1 = { ...original };
copy1.name = 'Lee';
copy1.address.city = 'Busan';
copy1.hobbies.push('cooking');

console.log(original.name);        // (1)
console.log(original.address.city); // (2)
console.log(original.hobbies);      // (3)

// 복사 방법 2: Object.assign
const copy2 = Object.assign({}, original);
copy2.address.zip = '99999';

console.log(original.address.zip);  // (4)

// 복사 방법 3: JSON
const copy3 = JSON.parse(JSON.stringify(original));
copy3.address.city = 'Incheon';
copy3.hobbies.push('swimming');

console.log(original.address.city); // (5)
console.log(original.hobbies);      // (6)
```

### ✅ 정답

```
(1) Kim
(2) Busan
(3) ['reading', 'gaming', 'cooking']
(4) 99999
(5) Busan
(6) ['reading', 'gaming', 'cooking']
```

### 💡 풀이

**복사 방식 비교:**

| 방법 | 깊이 | 특징 |
|-----|-----|------|
| `{ ...obj }` | 얕은 복사 | 1단계만 복사, 중첩 객체는 참조 공유 |
| `Object.assign()` | 얕은 복사 | 1단계만 복사, 중첩 객체는 참조 공유 |
| `JSON.parse(JSON.stringify())` | 깊은 복사 | 완전한 복사, 단 함수/undefined/Symbol 손실 |
| `structuredClone()` | 깊은 복사 | 순환 참조 지원, 함수 불가 |

**분석:**
- **(1)**: 원시값은 복사됨 → 'Kim' 유지
- **(2), (3)**: 중첩 객체/배열은 참조 공유 → 변경됨
- **(4)**: Object.assign도 얕은 복사 → 변경됨
- **(5), (6)**: JSON 방식은 깊은 복사 → 원본 유지

**깊은 복사 구현:**

```javascript
function deepClone(obj) {
  if (obj === null || typeof obj !== 'object') {
    return obj;
  }

  if (Array.isArray(obj)) {
    return obj.map(item => deepClone(item));
  }

  return Object.fromEntries(
    Object.entries(obj).map(([key, value]) => [key, deepClone(value)])
  );
}

// 또는 모던 브라우저에서
const deepCopy = structuredClone(original);
```

---

## 7. Promise와 async/await

### 📝 문제

다음 코드의 실행 결과를 예측하세요.

```javascript
async function async1() {
  console.log('async1 start');
  await async2();
  console.log('async1 end');
}

async function async2() {
  console.log('async2');
}

console.log('script start');

setTimeout(() => {
  console.log('setTimeout');
}, 0);

async1();

new Promise((resolve) => {
  console.log('promise1');
  resolve();
}).then(() => {
  console.log('promise2');
});

console.log('script end');
```

### ✅ 정답

```
script start
async1 start
async2
promise1
script end
async1 end
promise2
setTimeout
```

### 💡 풀이

**async/await 동작 원리:**

`await` 키워드는 Promise를 기다리며, `await` 이후의 코드는 마이크로태스크 큐에 등록됩니다.

```javascript
async function example() {
  console.log('A');
  await something();
  console.log('B'); // 이 부분은 .then() 콜백과 동일하게 동작
}

// 위 코드는 아래와 동일
function example() {
  console.log('A');
  return Promise.resolve(something()).then(() => {
    console.log('B');
  });
}
```

**실행 흐름:**

1. `console.log('script start')` → 출력
2. setTimeout 콜백 → Macrotask Queue에 등록
3. `async1()` 호출
   - `console.log('async1 start')` → 출력
   - `await async2()` → `console.log('async2')` → 출력
   - `await` 이후 코드 → Microtask Queue에 등록
4. Promise 생성자 내부 실행
   - `console.log('promise1')` → 출력
   - `.then()` 콜백 → Microtask Queue에 등록
5. `console.log('script end')` → 출력
6. Microtask 처리: 'async1 end', 'promise2'
7. Macrotask 처리: 'setTimeout'

---

## 8. 프로토타입 (Prototype)

### 📝 문제

다음 코드의 실행 결과를 예측하세요.

```javascript
function Animal(name) {
  this.name = name;
}

Animal.prototype.speak = function() {
  return `${this.name} makes a sound`;
};

function Dog(name, breed) {
  Animal.call(this, name);
  this.breed = breed;
}

Dog.prototype = Object.create(Animal.prototype);
Dog.prototype.constructor = Dog;

Dog.prototype.speak = function() {
  return `${this.name} barks`;
};

const dog = new Dog('Buddy', 'Golden Retriever');

console.log(dog.speak());                          // (1)
console.log(dog.hasOwnProperty('name'));           // (2)
console.log(dog.hasOwnProperty('speak'));          // (3)
console.log(dog instanceof Dog);                   // (4)
console.log(dog instanceof Animal);                // (5)
console.log(Dog.prototype.isPrototypeOf(dog));     // (6)
console.log(dog.__proto__ === Dog.prototype);      // (7)
console.log(dog.__proto__.__proto__ === Animal.prototype); // (8)
```

### ✅ 정답

```
(1) Buddy barks
(2) true
(3) false
(4) true
(5) true
(6) true
(7) true
(8) true
```

### 💡 풀이

**프로토타입 체인:**

```
dog
 └── __proto__ → Dog.prototype
                  ├── speak (메서드)
                  ├── constructor → Dog
                  └── __proto__ → Animal.prototype
                                   ├── speak (메서드)
                                   ├── constructor → Animal
                                   └── __proto__ → Object.prototype
```

**분석:**
- **(1)**: Dog.prototype.speak이 Animal.prototype.speak을 오버라이드
- **(2)**: name은 생성자에서 this에 직접 할당됨 (own property)
- **(3)**: speak은 프로토타입에 있음 (own property 아님)
- **(4), (5)**: 프로토타입 체인에 둘 다 존재
- **(6), (7), (8)**: 프로토타입 체인 구조 확인

---

## 9. DOM 이벤트

### 📝 문제

다음 HTML과 JavaScript가 있을 때, 내부 div를 클릭하면 어떤 순서로 출력되는지 예측하세요.

```html
<div id="outer">
  <div id="middle">
    <div id="inner">Click me</div>
  </div>
</div>
```

```javascript
const outer = document.getElementById('outer');
const middle = document.getElementById('middle');
const inner = document.getElementById('inner');

outer.addEventListener('click', () => console.log('outer capture'), true);
middle.addEventListener('click', () => console.log('middle capture'), true);
inner.addEventListener('click', () => console.log('inner capture'), true);

outer.addEventListener('click', () => console.log('outer bubble'));
middle.addEventListener('click', () => console.log('middle bubble'));
inner.addEventListener('click', () => console.log('inner bubble'));

inner.addEventListener('click', (e) => {
  console.log('inner stop');
  e.stopPropagation();
});
```

### ✅ 정답

```
outer capture
middle capture
inner capture
inner bubble
inner stop
```

### 💡 풀이

**이벤트 전파 3단계:**

1. **캡처링 단계**: window → document → ... → 타겟의 부모
2. **타겟 단계**: 타겟 요소 (등록 순서대로 실행)
3. **버블링 단계**: 타겟의 부모 → ... → document → window

**addEventListener 세 번째 인자:**
- `true` 또는 `{ capture: true }`: 캡처링 단계에서 실행
- `false` (기본값): 버블링 단계에서 실행

**실행 흐름:**
1. 캡처링: outer → middle → inner
2. 타겟(inner): 등록 순서대로 capture → bubble → stop
3. `stopPropagation()`으로 버블링 중단 → middle, outer bubble 실행 안됨

**이벤트 제어 메서드:**

| 메서드 | 효과 |
|-------|------|
| `stopPropagation()` | 다음 요소로의 전파 중단 |
| `stopImmediatePropagation()` | 같은 요소의 다른 핸들러도 중단 |
| `preventDefault()` | 기본 동작 중단 (전파는 계속) |

---

## 10. ES6+ 문법

### 📝 문제

다음 코드의 실행 결과를 예측하세요.

```javascript
// 구조 분해 할당
const { a, b: B, c = 3, ...rest } = { a: 1, b: 2, d: 4, e: 5 };
console.log(a, B, c, rest); // (1)

// 배열 구조 분해
const [x, , y, z = 10] = [1, 2, 3];
console.log(x, y, z); // (2)

// 스프레드와 rest
function sum(...numbers) {
  return numbers.reduce((acc, cur) => acc + cur, 0);
}
console.log(sum(1, 2, 3, 4, 5)); // (3)

// 단축 평가와 nullish coalescing
const obj = { name: 'Kim', age: 0, job: '' };
console.log(obj.name || 'Anonymous');  // (4)
console.log(obj.age || 25);            // (5)
console.log(obj.age ?? 25);            // (6)
console.log(obj.job || 'Developer');   // (7)
console.log(obj.job ?? 'Developer');   // (8)

// 옵셔널 체이닝
const user = {
  profile: {
    address: null
  }
};
console.log(user.profile?.address?.city);     // (9)
console.log(user.profile?.phone?.number);     // (10)
console.log(user.settings?.theme ?? 'light'); // (11)
```

### ✅ 정답

```
(1) 1 2 3 { d: 4, e: 5 }
(2) 1 3 10
(3) 15
(4) Kim
(5) 25
(6) 0
(7) Developer
(8) (빈 문자열)
(9) undefined
(10) undefined
(11) light
```

### 💡 풀이

**구조 분해 할당:**
- `b: B`: b 속성을 B 변수로 할당
- `c = 3`: c가 undefined일 때만 기본값 사용
- `...rest`: 나머지 속성들을 객체로 모음

**|| vs ?? 차이:**

| 연산자 | falsy로 취급하는 값 |
|--------|-------------------|
| `\|\|` (OR) | `false`, `0`, `''`, `null`, `undefined`, `NaN` |
| `??` (Nullish Coalescing) | `null`, `undefined`만 |

- **(5)**: `0`은 falsy → 기본값 25 사용
- **(6)**: `0`은 nullish 아님 → 0 유지
- **(7)**: `''`은 falsy → 기본값 사용
- **(8)**: `''`은 nullish 아님 → 빈 문자열 유지

**옵셔널 체이닝 (`?.`):**
- 좌항이 `null` 또는 `undefined`면 평가 중단하고 `undefined` 반환
- 에러 없이 안전하게 중첩 속성 접근 가능
