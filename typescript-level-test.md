# TypeScript 레벨 테스트

프론트엔드 개발자의 TypeScript 핵심 개념 이해도를 평가하기 위한 테스트입니다.

---

## 1. 제네릭 (Generics)

### 📝 문제 1

다음 코드에서 타입 에러가 발생하는 부분을 찾고, 올바르게 수정하세요.

```typescript
function identity(arg) {
  return arg;
}

const result1 = identity('hello');
const result2 = identity(123);

// result1과 result2의 타입이 any가 되어버림
console.log(result1.toUpperCase()); // 동작하지만 타입 안전성 없음
console.log(result2.toFixed(2));    // 동작하지만 타입 안전성 없음
```

### ✅ 정답

```typescript
function identity<T>(arg: T): T {
  return arg;
}

const result1 = identity('hello');    // 타입: string
const result2 = identity(123);        // 타입: number

console.log(result1.toUpperCase()); // OK, string 메서드
console.log(result2.toFixed(2));    // OK, number 메서드

// 명시적 타입 지정도 가능
const result3 = identity<boolean>(true); // 타입: boolean
```

### 💡 풀이

**제네릭**은 타입을 마치 파라미터처럼 사용하여, 재사용 가능하면서도 타입 안전한 코드를 작성할 수 있게 해줍니다.

**제네릭의 장점:**
- 타입 안전성 유지
- 코드 재사용성 증가
- 불필요한 타입 단언 제거

---

### 📝 문제 2

다음 제네릭 타입의 동작 결과를 예측하세요.

```typescript
interface Container<T> {
  value: T;
  getValue: () => T;
}

function createContainer<T>(value: T): Container<T> {
  return {
    value,
    getValue: () => value
  };
}

const numContainer = createContainer(42);
const strContainer = createContainer<string>('hello');

// 아래 코드 중 타입 에러가 발생하는 것은?
const a = numContainer.value.toFixed(2);       // (1)
const b = numContainer.value.toUpperCase();    // (2)
const c = strContainer.getValue().length;      // (3)
const d = strContainer.getValue().toFixed(2);  // (4)
```

### ✅ 정답

- **(1)**: OK - number의 toFixed 메서드
- **(2)**: 타입 에러 - number에 toUpperCase 없음
- **(3)**: OK - string의 length 속성
- **(4)**: 타입 에러 - string에 toFixed 없음

### 💡 풀이

제네릭을 사용하면 TypeScript 컴파일러가 타입을 추론하거나 명시된 타입을 기반으로 메서드/속성 접근의 유효성을 검사합니다.

---

### 📝 문제 3 (제네릭 제약조건)

다음 코드의 타입 에러를 해결하세요.

```typescript
function getLength<T>(arg: T): number {
  return arg.length; // 에러: Property 'length' does not exist on type 'T'
}
```

### ✅ 정답

```typescript
// 방법 1: 제약조건 사용
interface HasLength {
  length: number;
}

function getLength<T extends HasLength>(arg: T): number {
  return arg.length;
}

// 사용 예시
getLength('hello');      // OK (string은 length 있음)
getLength([1, 2, 3]);    // OK (array는 length 있음)
getLength({ length: 10 }); // OK (length 속성 있음)
getLength(123);          // 에러 (number는 length 없음)

// 방법 2: 인라인 제약조건
function getLength2<T extends { length: number }>(arg: T): number {
  return arg.length;
}
```

### 💡 풀이

**제네릭 제약조건 (`extends`):**
- `T extends SomeType`: T는 SomeType의 서브타입이어야 함
- 제네릭의 유연성을 유지하면서 특정 속성/메서드의 존재를 보장

---

## 2. 유니온과 인터섹션 타입

### 📝 문제

다음 코드의 타입 에러 발생 여부를 예측하세요.

```typescript
// 유니온 타입
type StringOrNumber = string | number;

function processValue(value: StringOrNumber) {
  console.log(value.toUpperCase()); // (1)
  console.log(value.toString());    // (2)

  if (typeof value === 'string') {
    console.log(value.toUpperCase()); // (3)
  }

  if (typeof value === 'number') {
    console.log(value.toFixed(2)); // (4)
  }
}

// 인터섹션 타입
interface Person {
  name: string;
  age: number;
}

interface Employee {
  employeeId: string;
  department: string;
}

type PersonEmployee = Person & Employee;

const worker: PersonEmployee = {
  name: 'Kim',
  age: 30,
  employeeId: 'E001',
  // department 누락  // (5)
};

// 유니온과 인터섹션의 조합
type A = { a: string; c: number };
type B = { b: string; c: string };

type Union = A | B;
type Intersection = A & B;

const union1: Union = { a: 'a', c: 1 };        // (6)
const union2: Union = { b: 'b', c: 'c' };      // (7)
const union3: Union = { a: 'a', b: 'b', c: 1 }; // (8)

const inter: Intersection = {
  a: 'a',
  b: 'b',
  c: ???  // (9) 여기에 올 수 있는 타입은?
};
```

### ✅ 정답

- **(1)**: 타입 에러 - string | number에 toUpperCase 없음
- **(2)**: OK - 둘 다 toString 가짐
- **(3)**: OK - 타입 가드로 string 확정
- **(4)**: OK - 타입 가드로 number 확정
- **(5)**: 타입 에러 - department 누락
- **(6)**: OK - A 타입 만족
- **(7)**: OK - B 타입 만족
- **(8)**: OK - A 타입 만족 (추가 속성 허용, c는 number)
- **(9)**: `never` - string & number는 불가능

### 💡 풀이

**유니온 타입 (`|`):**
- "A 또는 B" 중 하나
- 공통 속성/메서드만 직접 접근 가능
- 타입 가드로 좁히기(narrowing) 필요

**인터섹션 타입 (`&`):**
- "A 그리고 B" 모두 만족
- 모든 속성을 가져야 함
- 같은 속성이 다른 타입이면 `never`가 됨

```typescript
// c 속성의 타입 분석
type A = { c: number };
type B = { c: string };
type Intersection = A & B;
// Intersection의 c 타입: number & string = never
```

---

## 3. 타입 가드 (Type Guards)

### 📝 문제

다음 코드에서 각 분기문 내부의 `value` 타입을 예측하세요.

```typescript
type Shape =
  | { kind: 'circle'; radius: number }
  | { kind: 'rectangle'; width: number; height: number }
  | { kind: 'triangle'; base: number; height: number };

function calculateArea(shape: Shape): number {
  switch (shape.kind) {
    case 'circle':
      // (1) shape의 타입은?
      return Math.PI * shape.radius ** 2;
    case 'rectangle':
      // (2) shape의 타입은?
      return shape.width * shape.height;
    case 'triangle':
      // (3) shape의 타입은?
      return (shape.base * shape.height) / 2;
  }
}

// 커스텀 타입 가드
interface Fish {
  swim: () => void;
}

interface Bird {
  fly: () => void;
}

function isFish(pet: Fish | Bird): pet is Fish {
  return (pet as Fish).swim !== undefined;
}

function move(pet: Fish | Bird) {
  if (isFish(pet)) {
    // (4) pet의 타입은?
    pet.swim();
  } else {
    // (5) pet의 타입은?
    pet.fly();
  }
}

// in 연산자 타입 가드
interface Admin {
  role: 'admin';
  permissions: string[];
}

interface User {
  role: 'user';
  email: string;
}

function handleUser(person: Admin | User) {
  if ('permissions' in person) {
    // (6) person의 타입은?
    console.log(person.permissions);
  } else {
    // (7) person의 타입은?
    console.log(person.email);
  }
}
```

### ✅ 정답

- **(1)**: `{ kind: 'circle'; radius: number }`
- **(2)**: `{ kind: 'rectangle'; width: number; height: number }`
- **(3)**: `{ kind: 'triangle'; base: number; height: number }`
- **(4)**: `Fish`
- **(5)**: `Bird`
- **(6)**: `Admin`
- **(7)**: `User`

### 💡 풀이

**타입 가드 종류:**

| 방식 | 사용 케이스 |
|-----|-----------|
| `typeof` | 원시 타입 구분 (string, number, boolean 등) |
| `instanceof` | 클래스 인스턴스 구분 |
| `in` | 특정 속성 존재 여부로 구분 |
| 판별 유니온 (Discriminated Union) | `kind`, `type` 등 공통 리터럴 속성으로 구분 |
| 커스텀 타입 가드 (`is`) | 복잡한 조건의 타입 좁히기 |

**판별 유니온 패턴:**
```typescript
type Result<T> =
  | { success: true; data: T }
  | { success: false; error: string };

function handleResult<T>(result: Result<T>) {
  if (result.success) {
    console.log(result.data);  // T 타입
  } else {
    console.log(result.error); // string 타입
  }
}
```

---

## 4. Utility Types

### 📝 문제

다음 코드의 타입을 예측하세요.

```typescript
interface User {
  id: number;
  name: string;
  email: string;
  age?: number;
  readonly createdAt: Date;
}

// (1) Partial<User>의 결과 타입은?
type PartialUser = Partial<User>;

// (2) Required<User>의 결과 타입은?
type RequiredUser = Required<User>;

// (3) Pick<User, 'id' | 'name'>의 결과 타입은?
type UserIdName = Pick<User, 'id' | 'name'>;

// (4) Omit<User, 'createdAt'>의 결과 타입은?
type UserWithoutCreatedAt = Omit<User, 'createdAt'>;

// (5) Readonly<User>의 결과 타입은?
type ReadonlyUser = Readonly<User>;

// (6) Record<'admin' | 'user' | 'guest', User>의 결과 타입은?
type UserRoles = Record<'admin' | 'user' | 'guest', User>;

// (7) 아래 코드의 타입 에러 여부
const partialUser: PartialUser = {}; // 에러?
const requiredUser: RequiredUser = { id: 1, name: 'Kim', email: 'a@b.com' }; // 에러?
```

### ✅ 정답

**(1) Partial<User>:**
```typescript
{
  id?: number;
  name?: string;
  email?: string;
  age?: number;
  readonly createdAt?: Date;
}
```

**(2) Required<User>:**
```typescript
{
  id: number;
  name: string;
  email: string;
  age: number;
  readonly createdAt: Date;
}
```

**(3) Pick<User, 'id' | 'name'>:**
```typescript
{
  id: number;
  name: string;
}
```

**(4) Omit<User, 'createdAt'>:**
```typescript
{
  id: number;
  name: string;
  email: string;
  age?: number;
}
```

**(5) Readonly<User>:**
```typescript
{
  readonly id: number;
  readonly name: string;
  readonly email: string;
  readonly age?: number;
  readonly createdAt: Date;
}
```

**(6) Record<'admin' | 'user' | 'guest', User>:**
```typescript
{
  admin: User;
  user: User;
  guest: User;
}
```

**(7):**
- `partialUser`: OK - 모든 속성이 optional
- `requiredUser`: 타입 에러 - `age`와 `createdAt` 누락

### 💡 풀이

**주요 Utility Types:**

| 타입 | 설명 |
|-----|------|
| `Partial<T>` | 모든 속성을 optional로 |
| `Required<T>` | 모든 속성을 required로 |
| `Readonly<T>` | 모든 속성을 readonly로 |
| `Pick<T, K>` | 특정 속성만 선택 |
| `Omit<T, K>` | 특정 속성 제외 |
| `Record<K, V>` | K를 키로, V를 값으로 하는 타입 |
| `Exclude<T, U>` | T에서 U에 할당 가능한 타입 제외 |
| `Extract<T, U>` | T에서 U에 할당 가능한 타입만 추출 |
| `NonNullable<T>` | null, undefined 제외 |
| `ReturnType<T>` | 함수 T의 반환 타입 |
| `Parameters<T>` | 함수 T의 파라미터 타입 (튜플) |

---

## 5. type vs interface

### 📝 문제

다음 코드에서 각 선언의 동작 차이를 설명하세요.

```typescript
// 선언 병합 (Declaration Merging)
interface User {
  name: string;
}

interface User {
  age: number;
}

// (1) User 타입은?

type Person = {
  name: string;
};

// (2) 아래 코드는 가능한가?
type Person = {
  age: number;
};

// 확장 방식
interface Animal {
  name: string;
}

interface Dog extends Animal {
  breed: string;
}

type AnimalType = {
  name: string;
};

type DogType = AnimalType & {
  breed: string;
};

// (3) Dog와 DogType은 동일하게 동작하는가?

// 복잡한 타입 표현
// (4) 아래 타입들은 type과 interface 중 어느 것으로만 가능한가?
type StringOrNumber = string | number;
type Tuple = [string, number];
type Callback = (x: number) => void;

interface ICallback {
  (x: number): void;
}

// 인덱스 시그니처
interface StringMap {
  [key: string]: string;
}

type StringMapType = {
  [key: string]: string;
};

// (5) 둘의 차이는?
```

### ✅ 정답

**(1)** User 타입:
```typescript
interface User {
  name: string;
  age: number;
}
// interface는 선언 병합됨
```

**(2)** 불가능 - `type`은 선언 병합이 안됨 (Duplicate identifier 에러)

**(3)** 기능적으로 동일하게 동작함. 둘 다 `name`과 `breed` 속성을 가짐.

**(4)**
- 유니온 타입: `type`만 가능
- 튜플: `type`만 가능 (interface로도 비슷하게 가능하지만 복잡)
- 함수 타입: 둘 다 가능

**(5)** 기능적으로 동일

### 💡 풀이

**type vs interface 비교:**

| 특성 | type | interface |
|-----|------|-----------|
| 선언 병합 | ❌ | ✅ |
| 유니온 타입 | ✅ | ❌ |
| 인터섹션/확장 | `&` 사용 | `extends` 사용 |
| 튜플 | ✅ 간단 | 가능하지만 복잡 |
| 매핑된 타입 | ✅ | ❌ |
| 클래스 구현 | ✅ | ✅ |

**사용 권장:**
- **interface**: 객체 형태 정의, 클래스 구현, 라이브러리 API
- **type**: 유니온, 튜플, 복잡한 타입 조합, 유틸리티 타입

```typescript
// interface가 적합한 경우
interface ApiResponse {
  data: unknown;
  status: number;
}

// type이 적합한 경우
type Status = 'loading' | 'success' | 'error';
type Point = [number, number];
type AsyncFunction<T> = () => Promise<T>;
```

---

## 6. 타입 추론과 타입 단언

### 📝 문제

다음 코드에서 각 변수의 추론된 타입과 타입 에러 여부를 예측하세요.

```typescript
// 타입 추론
let x = 10;                    // (1) x의 타입?
const y = 10;                  // (2) y의 타입?
let z = [1, 2, 3];            // (3) z의 타입?
const w = [1, 2, 3] as const; // (4) w의 타입?

const obj = {
  name: 'Kim',
  age: 30
};                             // (5) obj의 타입?

const objConst = {
  name: 'Kim',
  age: 30
} as const;                    // (6) objConst의 타입?

// 타입 단언
const input = document.getElementById('myInput');
// (7) input의 타입?

const inputEl = document.getElementById('myInput') as HTMLInputElement;
// (8) inputEl의 타입?

// (9) 아래 코드의 에러 여부
const value: unknown = 'hello';
const strLength = value.length;

// (10) 올바르게 수정하려면?

// 이중 단언
// (11) 아래 코드가 필요한 이유?
const num = '123' as unknown as number;
```

### ✅ 정답

- **(1)**: `number` (let은 재할당 가능하므로 넓은 타입)
- **(2)**: `10` (const는 리터럴 타입)
- **(3)**: `number[]`
- **(4)**: `readonly [1, 2, 3]` (읽기 전용 튜플)
- **(5)**: `{ name: string; age: number }`
- **(6)**: `{ readonly name: "Kim"; readonly age: 30 }`
- **(7)**: `HTMLElement | null`
- **(8)**: `HTMLInputElement`
- **(9)**: 타입 에러 - unknown 타입에 직접 접근 불가
- **(10)**:
```typescript
// 방법 1: 타입 가드
if (typeof value === 'string') {
  const strLength = value.length;
}

// 방법 2: 타입 단언
const strLength = (value as string).length;
```
- **(11)**: 직접 변환이 불가능한 타입 간 단언 시 `unknown`을 거쳐야 함

### 💡 풀이

**타입 추론 규칙:**
- `let`: 재할당 가능 → 넓은 타입으로 추론
- `const`: 재할당 불가 → 리터럴 타입으로 추론
- `as const`: 모든 속성을 readonly + 리터럴 타입으로

**타입 단언 vs 타입 가드:**

| 방식 | 안전성 | 사용 케이스 |
|-----|-------|-----------|
| 타입 가드 | 높음 | 런타임 검사가 가능할 때 |
| 타입 단언 (`as`) | 낮음 | 개발자가 타입을 확신할 때 |
| Non-null 단언 (`!`) | 낮음 | null/undefined가 아님을 확신할 때 |

```typescript
// 안전한 패턴
function processInput(input: unknown) {
  // 타입 가드 사용 (권장)
  if (typeof input === 'string') {
    return input.toUpperCase();
  }

  // 타입 단언 사용 (확신할 때만)
  return (input as number).toFixed(2);
}
```

---

## 7. 조건부 타입과 매핑된 타입

### 📝 문제

다음 타입의 결과를 예측하세요.

```typescript
// 조건부 타입
type IsString<T> = T extends string ? true : false;

type A = IsString<string>;    // (1)
type B = IsString<number>;    // (2)
type C = IsString<'hello'>;   // (3)

// 분배적 조건부 타입
type ToArray<T> = T extends any ? T[] : never;

type D = ToArray<string | number>; // (4)

// 분배 방지
type ToArrayNonDist<T> = [T] extends [any] ? T[] : never;

type E = ToArrayNonDist<string | number>; // (5)

// infer 키워드
type ReturnTypeCustom<T> = T extends (...args: any[]) => infer R ? R : never;

type F = ReturnTypeCustom<() => string>;           // (6)
type G = ReturnTypeCustom<(x: number) => boolean>; // (7)
type H = ReturnTypeCustom<string>;                 // (8)

// 매핑된 타입
type Optional<T> = {
  [K in keyof T]?: T[K];
};

interface Person {
  name: string;
  age: number;
}

type I = Optional<Person>; // (9)

// 키 필터링
type OnlyStrings<T> = {
  [K in keyof T as T[K] extends string ? K : never]: T[K];
};

interface Mixed {
  name: string;
  age: number;
  email: string;
  active: boolean;
}

type J = OnlyStrings<Mixed>; // (10)
```

### ✅ 정답

- **(1)**: `true`
- **(2)**: `false`
- **(3)**: `true` ('hello'는 string의 서브타입)
- **(4)**: `string[] | number[]` (분배됨)
- **(5)**: `(string | number)[]` (분배 안됨)
- **(6)**: `string`
- **(7)**: `boolean`
- **(8)**: `never`
- **(9)**:
```typescript
{
  name?: string;
  age?: number;
}
```
- **(10)**:
```typescript
{
  name: string;
  email: string;
}
```

### 💡 풀이

**조건부 타입 (`T extends U ? X : Y`):**
- 삼항 연산자와 유사한 타입 레벨 조건문
- 유니온 타입에 대해 분배적으로 동작

**infer 키워드:**
- 조건부 타입 내에서 타입 추론
- 함수 반환 타입, 배열 요소 타입 등 추출에 유용

```typescript
// 배열 요소 타입 추출
type ElementType<T> = T extends (infer E)[] ? E : never;
type Elem = ElementType<string[]>; // string

// Promise 내부 타입 추출
type Awaited<T> = T extends Promise<infer U> ? U : T;
type Resolved = Awaited<Promise<number>>; // number
```

**매핑된 타입 (`[K in keyof T]`):**
- 기존 타입의 모든 속성을 순회하며 새 타입 생성
- 수정자 추가/제거 가능 (`+`, `-`, `readonly`, `?`)

```typescript
// readonly 제거
type Mutable<T> = {
  -readonly [K in keyof T]: T[K];
};

// optional 제거
type Concrete<T> = {
  [K in keyof T]-?: T[K];
};
```

---

## 8. 함수 오버로딩

### 📝 문제

다음 코드의 타입 에러 여부와 동작을 예측하세요.

```typescript
// 함수 오버로딩
function createElement(tag: 'div'): HTMLDivElement;
function createElement(tag: 'span'): HTMLSpanElement;
function createElement(tag: 'input'): HTMLInputElement;
function createElement(tag: string): HTMLElement;
function createElement(tag: string): HTMLElement {
  return document.createElement(tag);
}

const div = createElement('div');     // (1) div의 타입?
const span = createElement('span');   // (2) span의 타입?
const input = createElement('input'); // (3) input의 타입?
const section = createElement('section'); // (4) section의 타입?

// (5) 아래 코드의 에러 여부
div.value;
input.value;

// 메서드 오버로딩
interface Calculator {
  add(a: number, b: number): number;
  add(a: string, b: string): string;
}

const calc: Calculator = {
  add(a: any, b: any) {
    return a + b;
  }
};

const sum1 = calc.add(1, 2);       // (6) sum1의 타입?
const sum2 = calc.add('a', 'b');   // (7) sum2의 타입?
const sum3 = calc.add(1, 'b');     // (8) 에러 여부?
```

### ✅ 정답

- **(1)**: `HTMLDivElement`
- **(2)**: `HTMLSpanElement`
- **(3)**: `HTMLInputElement`
- **(4)**: `HTMLElement`
- **(5)**: `div.value` 에러 (HTMLDivElement에 value 없음), `input.value` OK
- **(6)**: `number`
- **(7)**: `string`
- **(8)**: 타입 에러 - 매칭되는 오버로드 없음

### 💡 풀이

**함수 오버로딩 규칙:**
1. 오버로드 시그니처: 호출 가능한 타입 정의 (여러 개)
2. 구현 시그니처: 실제 구현 (하나, 모든 오버로드 포함해야 함)
3. 구현 시그니처는 직접 호출 불가
4. 오버로드는 위에서 아래로 매칭 시도

```typescript
// 올바른 오버로딩 순서 (구체적인 것을 위에)
function parse(value: string): number;
function parse(value: number): string;
function parse(value: string | number): string | number {
  if (typeof value === 'string') {
    return parseInt(value, 10);
  }
  return value.toString();
}
```

---

## 9. 템플릿 리터럴 타입

### 📝 문제

다음 타입의 결과를 예측하세요.

```typescript
// 기본 템플릿 리터럴 타입
type Greeting = `Hello, ${string}!`;

const a: Greeting = 'Hello, World!';    // (1) 에러?
const b: Greeting = 'Hello, TypeScript'; // (2) 에러?
const c: Greeting = 'Hi, World!';        // (3) 에러?

// 유니온과 조합
type Color = 'red' | 'green' | 'blue';
type Size = 'small' | 'medium' | 'large';

type ColorSize = `${Color}-${Size}`; // (4) 결과 타입?

// 이벤트 핸들러 타입
type EventName = 'click' | 'focus' | 'blur';
type Handler = `on${Capitalize<EventName>}`;

type D = Handler; // (5) 결과 타입?

// 속성 접근 타입
type PropGetter<T extends string> = `get${Capitalize<T>}`;
type PropSetter<T extends string> = `set${Capitalize<T>}`;

type E = PropGetter<'name'>; // (6) 결과 타입?
type F = PropSetter<'age'>;  // (7) 결과 타입?
```

### ✅ 정답

- **(1)**: OK
- **(2)**: 에러 - `!`로 끝나지 않음
- **(3)**: 에러 - `Hello, `로 시작하지 않음
- **(4)**: `'red-small' | 'red-medium' | 'red-large' | 'green-small' | 'green-medium' | 'green-large' | 'blue-small' | 'blue-medium' | 'blue-large'` (9개 조합)
- **(5)**: `'onClick' | 'onFocus' | 'onBlur'`
- **(6)**: `'getName'`
- **(7)**: `'setAge'`

### 💡 풀이

**템플릿 리터럴 타입:**
- 문자열 리터럴 타입을 조합하여 새로운 문자열 타입 생성
- 유니온 타입과 결합 시 모든 조합 생성 (분배)

**내장 문자열 조작 타입:**

| 타입 | 설명 | 예시 |
|-----|------|------|
| `Uppercase<T>` | 대문자로 | `'hello'` → `'HELLO'` |
| `Lowercase<T>` | 소문자로 | `'HELLO'` → `'hello'` |
| `Capitalize<T>` | 첫 글자 대문자 | `'hello'` → `'Hello'` |
| `Uncapitalize<T>` | 첫 글자 소문자 | `'Hello'` → `'hello'` |

```typescript
// 실용적 예시: API 응답 타입 생성
type Endpoint = 'users' | 'posts' | 'comments';
type Method = 'get' | 'post' | 'put' | 'delete';

type ApiAction = `${Method}${Capitalize<Endpoint>}`;
// 'getUsers' | 'postUsers' | ... (16개 조합)
```

---

## 10. 실전 종합 문제

### 📝 문제

다음 요구사항을 만족하는 타입을 작성하세요.

```typescript
// 요구사항 1: API 응답 타입
// - 성공 시: { success: true, data: T }
// - 실패 시: { success: false, error: string }
type ApiResponse<T> = ???

// 요구사항 2: 깊은 Partial
// - 중첩된 객체의 모든 속성을 optional로
type DeepPartial<T> = ???

// 요구사항 3: 객체의 키를 이벤트 핸들러 이름으로 변환
// - { name: string, age: number } → { onNameChange: ..., onAgeChange: ... }
type EventHandlers<T> = ???
```

### ✅ 정답

```typescript
// 요구사항 1: API 응답 타입
type ApiResponse<T> =
  | { success: true; data: T }
  | { success: false; error: string };

// 사용 예시
function handleResponse<T>(response: ApiResponse<T>) {
  if (response.success) {
    console.log(response.data); // T 타입
  } else {
    console.log(response.error); // string 타입
  }
}

// 요구사항 2: 깊은 Partial
type DeepPartial<T> = T extends object
  ? { [K in keyof T]?: DeepPartial<T[K]> }
  : T;

// 사용 예시
interface Config {
  server: {
    host: string;
    port: number;
    ssl: {
      enabled: boolean;
      cert: string;
    };
  };
}

const partialConfig: DeepPartial<Config> = {
  server: {
    ssl: {
      enabled: true
      // cert는 optional
    }
    // host, port는 optional
  }
};

// 요구사항 3: 이벤트 핸들러 타입
type EventHandlers<T> = {
  [K in keyof T as `on${Capitalize<string & K>}Change`]: (value: T[K]) => void;
};

// 사용 예시
interface User {
  name: string;
  age: number;
}

type UserEventHandlers = EventHandlers<User>;
// {
//   onNameChange: (value: string) => void;
//   onAgeChange: (value: number) => void;
// }

const handlers: UserEventHandlers = {
  onNameChange: (name) => console.log(name),
  onAgeChange: (age) => console.log(age)
};
```

### 💡 풀이

**설계 포인트:**

1. **ApiResponse**: 판별 유니온 패턴으로 성공/실패 구분
2. **DeepPartial**: 재귀적 조건부 타입으로 중첩 처리
3. **EventHandlers**: 키 리매핑(`as`)과 템플릿 리터럴 조합

**추가 유용한 패턴:**

```typescript
// Readonly의 깊은 버전
type DeepReadonly<T> = T extends object
  ? { readonly [K in keyof T]: DeepReadonly<T[K]> }
  : T;

// 특정 키만 Required로
type RequiredBy<T, K extends keyof T> = Omit<T, K> & Required<Pick<T, K>>;

// 함수 파라미터의 첫 번째 타입
type FirstParameter<T extends (...args: any[]) => any> =
  T extends (first: infer F, ...rest: any[]) => any ? F : never;
```
