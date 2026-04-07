# JavaScript Roadmap — від нуля до React/Node.js

> **Мета:** Отримати тверду базу JavaScript, яка дозволить впевнено переходити на React, Node.js та інші фреймворки.
> **Стиль коду:** Всі приклади написані за [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript).

---

## Як користуватись цим планом

1. Читай теорію → дивись приклади → розумій *чому* → переходь на практику за лінком.
2. Не рухайся далі поки не зрозумів поточний етап.
3. Після кожного великого блоку — будуй маленький проєкт, що використовує вивчене.

---

## Етап 1 — Основи мови

### 1.1 Як працює JavaScript (Engine, Runtime, Event Loop — перший погляд)

**Теорія:**
JavaScript — однопотокова мова з неблокуючим введенням/виведенням. Код виконує движок (V8 у Chrome/Node.js). Рядки виконуються зверху вниз, але асинхронні операції (таймери, запити) відкладаються до Event Loop — про це детально в Етапі 7.

**Чому це важливо знати з початку:** щоб не дивуватись, чому `console.log` після `setTimeout` виводиться "не в той час".

```js
// Спочатку виведе 1, потім 3, потім 2 — і це нормально
console.log('1');

setTimeout(() => {
  console.log('2');
}, 0);

console.log('3');
```

**Практика:** [javascript.info — Вступ](https://javascript.info/intro)

---

### 1.2 Змінні: `var`, `let`, `const`

**Теорія:**
- `var` — застаріло, функціональна область видимості, спливання (hoisting). **Не використовуй.**
- `let` — блокова область видимості, значення можна змінити.
- `const` — блокова область видимості, посилання змінити не можна (але об'єкт/масив — можна мутувати).

**Чому `var` небезпечний:**
```js
// var "просочується" з блоку — баг, якого важко помітити
for (var i = 0; i < 3; i++) {}
console.log(i); // 3 — var видно поза циклом!

// let — правильно, i не видно поза блоком
for (let j = 0; j < 3; j++) {}
console.log(j); // ReferenceError — саме так і має бути
```

**Airbnb Best Practice:**
```js
// ❌ Погано
var name = 'John';

// ✅ Добре — використовуй const за замовчуванням
const MAX_SIZE = 100;

// ✅ Добре — let тільки якщо значення зміниться
let count = 0;
count += 1;

// ✅ const не означає "не можна змінювати вміст" для об'єктів
const user = { name: 'Anna' };
user.name = 'Maria'; // OK — ми змінюємо вміст, не посилання
```

**Практика:** [javascript.info — Змінні](https://javascript.info/variables)

---

### 1.3 Типи даних

**Теорія:**
JavaScript має 8 типів:
- **Примітиви:** `string`, `number`, `bigint`, `boolean`, `undefined`, `null`, `symbol`
- **Об'єктний тип:** `object` (включає масиви, функції, об'єкти)

**Чому JavaScript плутає новачків — dynamic typing:**
```js
// Тип змінної визначається під час виконання, не під час оголошення
let value = 42;
console.log(typeof value); // 'number'

value = 'hello';
console.log(typeof value); // 'string' — тип змінився!

// Класична пастка: typeof null
console.log(typeof null); // 'object' — це баг мови, що існує з 1995 року
```

**Примітиви передаються за значенням, об'єкти — за посиланням:**
```js
// Примітив — копіюється значення
let a = 10;
let b = a;
b = 20;
console.log(a); // 10 — a не змінилась

// Об'єкт — копіюється посилання на ту ж пам'ять
const obj1 = { x: 10 };
const obj2 = obj1;
obj2.x = 20;
console.log(obj1.x); // 20 — obj1 теж змінився! Обидві змінні вказують на один об'єкт
```

**Практика:** [javascript.info — Типи даних](https://javascript.info/types)

---

### 1.4 Приведення типів та оператори порівняння

**Теорія:**
JavaScript автоматично конвертує типи (implicit coercion) — це джерело багатьох багів.

**Чому `==` — зло, а `===` — добро:**
```js
// == виконує приведення типів — непередбачувано
console.log(0 == false);   // true — WTF?
console.log('' == false);  // true
console.log(null == undefined); // true

// === порівнює і значення, і тип — завжди використовуй це
console.log(0 === false);  // false — правильно
console.log('' === false); // false — правильно
```

**Airbnb Best Practice:**
```js
// ❌ Погано
if (value == null) { }

// ✅ Добре — єдиний виняток: перевірка null/undefined одночасно
if (value == null) { } // дозволено тільки для цього випадку

// ✅ Завжди використовуй ===
if (value === 0) { }
if (typeof str === 'string') { }
```

**Явне приведення типів:**
```js
// ✅ Якщо потрібна конвертація — роби її явно
const num = Number('42');     // 42
const str = String(100);      // '100'
const bool = Boolean(0);      // false

// ✅ Коротший синтаксис для числа (але менш читабельний)
const parsed = +'42'; // 42
```

**Практика:** [javascript.info — Порівняння](https://javascript.info/comparison)

---

### 1.5 Умовні конструкції

```js
// if / else if / else
const age = 20;

if (age < 18) {
  console.log('Неповнолітній');
} else if (age < 65) {
  console.log('Дорослий');
} else {
  console.log('Пенсіонер');
}

// Тернарний оператор — для простих умов
const status = age >= 18 ? 'дорослий' : 'дитина';

// ❌ Погано — вкладені тернари важко читати
const label = a ? b ? 'ab' : 'a' : 'none';

// switch — коли порівнюєш одну змінну з багатьма значеннями
const day = 'Monday';

switch (day) {
  case 'Monday':
  case 'Tuesday':
    console.log('Початок тижня');
    break;
  case 'Friday':
    console.log('Кінець тижня');
    break;
  default:
    console.log('Середина тижня');
}
```

**Практика:** [javascript.info — Умовні оператори](https://javascript.info/ifelse)

---

### 1.6 Цикли

```js
// for — коли знаєш кількість ітерацій
for (let i = 0; i < 5; i++) {
  console.log(i); // 0 1 2 3 4
}

// while — коли не знаєш кількість ітерацій наперед
let n = 1;
while (n < 100) {
  n *= 2;
}
console.log(n); // 128

// for...of — для масивів (найчастіший варіант)
const fruits = ['apple', 'banana', 'cherry'];
for (const fruit of fruits) {
  console.log(fruit);
}

// for...in — для ключів об'єкта
const user = { name: 'Anna', age: 25 };
for (const key in user) {
  console.log(`${key}: ${user[key]}`);
}

// break та continue
for (let i = 0; i < 10; i++) {
  if (i === 3) continue; // пропускаємо 3
  if (i === 7) break;    // зупиняємо на 7
  console.log(i); // 0 1 2 4 5 6
}
```

**Практика:** [javascript.info — Цикли](https://javascript.info/while-for)

---

## Етап 2 — Функції

### 2.1 Оголошення функцій

**Теорія:**
Є 3 основні способи. Різниця — в hoisting та значенні `this`.

```js
// 1. Function Declaration — "спливає" (hoisting), можна викликати до оголошення
function greet(name) {
  return `Hello, ${name}!`;
}

// 2. Function Expression — не спливає
const greet = function(name) {
  return `Hello, ${name}!`;
};

// 3. Arrow Function (ES6) — коротший синтаксис, немає власного this
const greet = (name) => `Hello, ${name}!`;

// Якщо один параметр — дужки можна опустити (але Airbnb вимагає завжди)
const double = (n) => n * 2;

// Якщо тіло більше одного рядка — потрібні фігурні дужки та return
const add = (a, b) => {
  const result = a + b;
  return result;
};
```

**Airbnb Best Practice:**
```js
// ✅ Використовуй стрілкові функції для анонімних функцій (колбеки)
const numbers = [1, 2, 3];
const doubled = numbers.map((n) => n * 2);

// ✅ Для іменованих функцій — function declaration або const + arrow
function calculateTax(amount, rate) {
  return amount * rate;
}

// ❌ Не використовуй arguments — є rest parameters
function sum() {
  return Array.from(arguments).reduce((a, b) => a + b); // старий спосіб
}

// ✅ Правильно
const sum = (...numbers) => numbers.reduce((a, b) => a + b, 0);
```

**Практика:** [javascript.info — Функції](https://javascript.info/function-basics)

---

### 2.2 Параметри за замовчуванням, rest, spread

```js
// Default параметри
function createUser(name, role = 'user', active = true) {
  return { name, role, active };
}
createUser('Anna');            // { name: 'Anna', role: 'user', active: true }
createUser('Bob', 'admin');    // { name: 'Bob', role: 'admin', active: true }

// Rest параметри — збирає решту аргументів у масив
const sum = (first, ...rest) => {
  return rest.reduce((acc, n) => acc + n, first);
};
sum(1, 2, 3, 4); // 10

// Spread — розгортає масив/об'єкт
const arr1 = [1, 2, 3];
const arr2 = [4, 5, 6];
const combined = [...arr1, ...arr2]; // [1, 2, 3, 4, 5, 6]

// Spread для об'єктів (копія)
const original = { a: 1, b: 2 };
const copy = { ...original, c: 3 }; // { a: 1, b: 2, c: 3 }
```

**Практика:** [javascript.info — Rest/Spread](https://javascript.info/rest-parameters-spread)

---

### 2.3 Scope (область видимості) та Closure (замикання)

**Теорія:**
Closure — функція, яка "пам'ятає" змінні з місця свого створення, навіть після того, як зовнішня функція завершила роботу.

**Чому це одна з найважливіших концепцій JS:**
```js
// Замикання в дії
function createCounter() {
  let count = 0; // ця змінна "закрита" всередині

  return {
    increment() { count += 1; },
    decrement() { count -= 1; },
    getCount() { return count; },
  };
}

const counter = createCounter();
counter.increment();
counter.increment();
counter.increment();
counter.decrement();
console.log(counter.getCount()); // 2
// count недоступний ззовні — це і є замикання як інструмент інкапсуляції

// Класична пастка з var у циклі (і як closure її вирішує)
// ❌ Баг — всі колбеки виведуть 3
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 100); // 3, 3, 3
}

// ✅ let вирішує проблему — кожна ітерація має свій scope
for (let j = 0; j < 3; j++) {
  setTimeout(() => console.log(j), 100); // 0, 1, 2
}
```

**Практика:** [javascript.info — Замикання](https://javascript.info/closure)

---

### 2.4 Чиста функція (Pure Function) та побічні ефекти

**Теорія:**
Чиста функція: 1) завжди повертає однаковий результат для тих самих аргументів; 2) не змінює нічого поза собою.

```js
// ❌ Нечиста — залежить від зовнішнього стану та змінює його
let total = 0;
function addToTotal(n) {
  total += n; // побічний ефект — мутація зовнішньої змінної
  return total;
}

// ✅ Чиста — передбачувана, легко тестувати
const add = (a, b) => a + b;

// ✅ Чиста функція не мутує вхідні дані
const addItem = (cart, item) => [...cart, item]; // повертає новий масив

// ❌ Нечиста — мутує аргумент
const addItemMutating = (cart, item) => {
  cart.push(item); // змінює оригінальний масив!
  return cart;
};
```

**Практика:** [javascript.info — Функції (поглиблено)](https://javascript.info/function-object)

---

## Етап 3 — Масиви та методи масивів

### 3.1 Основи масивів

```js
// Створення
const fruits = ['apple', 'banana', 'cherry'];
const empty = [];

// Доступ
console.log(fruits[0]);         // 'apple'
console.log(fruits.at(-1));     // 'cherry' — останній елемент (сучасний синтаксис)
console.log(fruits.length);     // 3

// ❌ Не модифікуй масиви через прямий доступ до індексів — це важко відстежити
fruits[10] = 'grape'; // створює "дірки" в масиві

// ✅ Використовуй методи
```

---

### 3.2 Методи масивів — серце функціонального підходу

**Теорія:**
Замість циклів `for` — використовуй методи масивів. Вони роблять код декларативним: описуєш *що* хочеш, а не *як*.

```js
const users = [
  { name: 'Anna', age: 25, active: true },
  { name: 'Bob', age: 17, active: false },
  { name: 'Charlie', age: 30, active: true },
  { name: 'Diana', age: 15, active: true },
];

// map — трансформує кожен елемент, повертає новий масив
const names = users.map((user) => user.name);
// ['Anna', 'Bob', 'Charlie', 'Diana']

// filter — відфільтровує елементи за умовою
const adults = users.filter((user) => user.age >= 18);
// [{ Anna... }, { Charlie... }]

// find — повертає перший елемент що відповідає умові (або undefined)
const bob = users.find((user) => user.name === 'Bob');
// { name: 'Bob', age: 17, active: false }

// some — true якщо хоч один елемент відповідає умові
const hasMinors = users.some((user) => user.age < 18); // true

// every — true якщо всі елементи відповідають умові
const allActive = users.every((user) => user.active); // false

// reduce — "зводить" масив до одного значення
const totalAge = users.reduce((sum, user) => sum + user.age, 0); // 87

// Ланцюжок методів (chaining) — потужний інструмент
const activeAdultNames = users
  .filter((user) => user.active && user.age >= 18)
  .map((user) => user.name);
// ['Anna', 'Charlie']
```

**Чому `map/filter/reduce` кращі за `for`:**
```js
// ❌ Стиль for — як це зробити
const result = [];
for (let i = 0; i < users.length; i++) {
  if (users[i].active) {
    result.push(users[i].name.toUpperCase());
  }
}

// ✅ Декларативний стиль — що отримати
const result = users
  .filter((user) => user.active)
  .map((user) => user.name.toUpperCase());
```

**Інші важливі методи:**
```js
const numbers = [3, 1, 4, 1, 5, 9, 2, 6];

// sort — МУТУЄ оригінальний масив! Завжди копіюй перед сортуванням
const sorted = [...numbers].sort((a, b) => a - b); // [1, 1, 2, 3, 4, 5, 6, 9]

// includes — перевірка наявності елементу
numbers.includes(5); // true

// flat та flatMap
const nested = [[1, 2], [3, 4], [5]];
nested.flat(); // [1, 2, 3, 4, 5]

// forEach — для побічних ефектів (логування, DOM-маніпуляції)
// ❌ Не використовуй forEach для трансформації — є map
numbers.forEach((n) => console.log(n));
```

**Практика:** [javascript.info — Методи масивів](https://javascript.info/array-methods)

---

## Етап 4 — Об'єкти

### 4.1 Основи об'єктів

```js
// Створення
const user = {
  firstName: 'Anna',
  lastName: 'Smith',
  age: 25,
  address: {
    city: 'Kyiv',
    country: 'Ukraine',
  },
};

// Доступ до властивостей
console.log(user.firstName);       // 'Anna' — dot notation (переважно)
console.log(user['lastName']);     // 'Smith' — bracket notation (для динамічних ключів)

// Динамічний ключ
const key = 'age';
console.log(user[key]); // 25

// Shorthand property (ES6)
const name = 'Bob';
const age = 30;
const person = { name, age }; // замість { name: name, age: age }

// Computed property names
const prefix = 'user';
const config = {
  [`${prefix}Name`]: 'Anna', // userNam: 'Anna'
  [`${prefix}Age`]: 25,
};
```

---

### 4.2 Деструктуризація

**Теорія:**
Деструктуризація — спосіб "розпакувати" значення з об'єктів та масивів у змінні.

```js
// Деструктуризація об'єкта
const { firstName, age } = user;
console.log(firstName); // 'Anna'

// Перейменування при деструктуризації
const { firstName: name, age: userAge } = user;

// Значення за замовчуванням
const { role = 'user' } = user; // role = 'user', якщо немає в об'єкті

// Вкладена деструктуризація
const { address: { city } } = user;
console.log(city); // 'Kyiv'

// Деструктуризація масиву
const [first, second, ...rest] = [1, 2, 3, 4, 5];
console.log(first);  // 1
console.log(second); // 2
console.log(rest);   // [3, 4, 5]

// Пропуск елементів
const [,, third] = [1, 2, 3]; // third = 3

// Деструктуризація в параметрах функції (часто у React)
const greetUser = ({ firstName, age = 0 }) => {
  return `Hello ${firstName}, you are ${age}`;
};
greetUser(user);
```

**Практика:** [javascript.info — Деструктуризація](https://javascript.info/destructuring-assignment)

---

### 4.3 Методи роботи з об'єктами

```js
const user = { name: 'Anna', age: 25, city: 'Kyiv' };

// Отримати ключі, значення, пари
Object.keys(user);    // ['name', 'age', 'city']
Object.values(user);  // ['Anna', 25, 'Kyiv']
Object.entries(user); // [['name', 'Anna'], ['age', 25], ['city', 'Kyiv']]

// Ітерація по об'єкту
Object.entries(user).forEach(([key, value]) => {
  console.log(`${key}: ${value}`);
});

// Копія об'єкта (shallow copy — неглибока)
const copy = { ...user };
const copy2 = Object.assign({}, user);

// Глибока копія (якщо є вкладені об'єкти)
const deepCopy = JSON.parse(JSON.stringify(user)); // простий спосіб (має обмеження)
const deepCopy2 = structuredClone(user); // сучасний API

// Object.freeze — заморожує об'єкт (не можна змінювати властивості)
const config = Object.freeze({ MAX_USERS: 100, DEBUG: false });
config.MAX_USERS = 200; // Тихо ігнорується (у strict mode — помилка)
```

**Практика:** [javascript.info — Об'єкти](https://javascript.info/object)

---

## Етап 5 — Рядки, числа, дати

### 5.1 Рядки та Template Literals

```js
// Template literals — завжди використовуй замість конкатенації
const name = 'Anna';
const age = 25;

// ❌ Погано
const msg1 = 'Hello, ' + name + '! You are ' + age + ' years old.';

// ✅ Добре
const msg2 = `Hello, ${name}! You are ${age} years old.`;

// Багаторядкові рядки
const html = `
  <div class="user">
    <h2>${name}</h2>
    <p>Age: ${age}</p>
  </div>
`;

// Вирази в шаблоні
const result = `${2 + 2} is four`;
const label = `Status: ${age >= 18 ? 'adult' : 'minor'}`;

// Важливі методи рядків
const str = '  Hello, World!  ';

str.trim();                // 'Hello, World!'
str.toLowerCase();         // '  hello, world!  '
str.toUpperCase();         // '  HELLO, WORLD!  '
str.includes('World');     // true
str.startsWith('  Hello'); // true
str.replace('World', 'JS'); // '  Hello, JS!  '
str.split(', ');           // ['  Hello', 'World!  ']
str.slice(2, 7);           // 'Hello'
'ha'.repeat(3);            // 'hahaha'
'5'.padStart(3, '0');      // '005' — корисно для форматування
```

**Практика:** [javascript.info — Рядки](https://javascript.info/string)

---

### 5.2 Числа та Math

```js
// Пастка з плаваючою точкою
console.log(0.1 + 0.2); // 0.30000000000000004 — не 0.3!
console.log((0.1 + 0.2).toFixed(2)); // '0.30' — рядок!
console.log(Math.round((0.1 + 0.2) * 100) / 100); // 0.3 — число

// Number методи
Number.isInteger(42);     // true
Number.isFinite(Infinity); // false
Number.isNaN(NaN);         // true
Number.parseInt('42px');   // 42
Number.parseFloat('3.14'); // 3.14

// Math
Math.round(4.5);  // 5
Math.floor(4.9);  // 4
Math.ceil(4.1);   // 5
Math.abs(-10);    // 10
Math.max(1, 5, 3); // 5
Math.min(1, 5, 3); // 1
Math.random();    // 0.xxxx — від 0 до 1

// Випадкове ціле число від min до max включно
const randomInt = (min, max) => Math.floor(Math.random() * (max - min + 1)) + min;
randomInt(1, 6); // кубик
```

**Практика:** [javascript.info — Числа](https://javascript.info/number)

---

## Етап 6 — Класи та прототипи

### 6.1 Класи (ES6)

**Теорія:**
Класи в JS — синтаксичний цукор над прототипним наслідуванням. Але для початківця достатньо мислити в термінах класів.

```js
// Оголошення класу
class Animal {
  // constructor викликається при new Animal()
  constructor(name, sound) {
    this.name = name;
    this.sound = sound;
  }

  // Метод — додається до Animal.prototype (одна копія для всіх екземплярів)
  speak() {
    return `${this.name} says ${this.sound}`;
  }

  // Статичний метод — викликається на класі, не на екземплярі
  static create(name, sound) {
    return new Animal(name, sound);
  }
}

const dog = new Animal('Dog', 'Woof');
console.log(dog.speak()); // 'Dog says Woof'

const cat = Animal.create('Cat', 'Meow');

// Наслідування
class Dog extends Animal {
  constructor(name, breed) {
    super(name, 'Woof'); // виклик конструктора батьківського класу
    this.breed = breed;
  }

  // Перевизначення методу
  speak() {
    return `${super.speak()} (${this.breed})`;
  }

  fetch() {
    return `${this.name} fetches the ball!`;
  }
}

const labrador = new Dog('Buddy', 'Labrador');
console.log(labrador.speak()); // 'Buddy says Woof (Labrador)'
console.log(labrador instanceof Dog);    // true
console.log(labrador instanceof Animal); // true
```

**Airbnb Best Practice:**
```js
// ✅ Завжди використовуй class замість прямої маніпуляції з prototype
// ✅ Не роби класи занадто великими — один клас, одна відповідальність
// ✅ Геттери та сеттери для обчислюваних властивостей
class Circle {
  constructor(radius) {
    this.radius = radius;
  }

  get area() {
    return Math.PI * this.radius ** 2;
  }

  get circumference() {
    return 2 * Math.PI * this.radius;
  }
}

const c = new Circle(5);
console.log(c.area); // 78.539...
```

**Практика:** [javascript.info — Класи](https://javascript.info/classes)

---

## Етап 7 — Асинхронний JavaScript

> Це найскладніший і найважливіший блок. Не поспішай.

### 7.1 Event Loop — як насправді працює JS

**Теорія:**
JS — однопотоковий, але не блокуючий. Event Loop дозволяє виконувати асинхронні операції.

```
Call Stack → Web APIs → Callback Queue → Event Loop → Call Stack
```

```js
console.log('Start');         // 1 — синхронно, одразу

setTimeout(() => {
  console.log('Timeout');     // 3 — після очищення стека
}, 0);

Promise.resolve().then(() => {
  console.log('Promise');     // 2 — microtask, перед macrotask (setTimeout)
});

console.log('End');           // 1 — синхронно

// Виведе: Start → End → Promise → Timeout
// Важливо: Promise (microtask) виконується ПЕРЕД setTimeout (macrotask)
```

**Практика:** [javascript.info — Event Loop](https://javascript.info/event-loop)
**Інтерактивна візуалізація:** [latentflip.com/loupe](http://latentflip.com/loupe/)

---

### 7.2 Callbacks (старий підхід)

```js
// Callback — функція, що передається як аргумент і викликається пізніше
function fetchData(url, onSuccess, onError) {
  setTimeout(() => {
    if (url) {
      onSuccess({ data: 'some data' });
    } else {
      onError(new Error('URL is required'));
    }
  }, 1000);
}

fetchData(
  'https://api.example.com',
  (result) => console.log(result),
  (error) => console.error(error),
);

// Callback Hell — чому callbacks погані для складних сценаріїв
getData((data) => {
  processData(data, (processed) => {
    saveData(processed, (saved) => {
      notifyUser(saved, (notified) => {
        // ... пірамідальний жах
      });
    });
  });
});
```

---

### 7.3 Promise

**Теорія:**
Promise — об'єкт, що представляє результат асинхронної операції. Стани: `pending` → `fulfilled` або `rejected`.

```js
// Створення Promise
const fetchUser = (id) => new Promise((resolve, reject) => {
  setTimeout(() => {
    if (id > 0) {
      resolve({ id, name: 'Anna' }); // успіх
    } else {
      reject(new Error('Invalid ID')); // помилка
    }
  }, 1000);
});

// Використання .then/.catch/.finally
fetchUser(1)
  .then((user) => {
    console.log(user);
    return user.name; // значення передається в наступний .then
  })
  .then((name) => {
    console.log(`Name: ${name}`);
  })
  .catch((error) => {
    console.error(error.message); // обробка будь-якої помилки з ланцюжка
  })
  .finally(() => {
    console.log('Done'); // виконується завжди
  });

// Promise.all — паралельне виконання (чекає всіх)
const [user, posts] = await Promise.all([
  fetchUser(1),
  fetchPosts(1),
]);

// Promise.allSettled — не зупиняється на помилці
const results = await Promise.allSettled([fetchUser(1), fetchUser(-1)]);
results.forEach(({ status, value, reason }) => {
  if (status === 'fulfilled') console.log(value);
  else console.error(reason);
});

// Promise.race — повертає результат першого виконаного
const fastest = await Promise.race([slowApi(), fastApi()]);
```

**Практика:** [javascript.info — Promise](https://javascript.info/promise-basics)

---

### 7.4 Async/Await — сучасний стандарт

**Теорія:**
`async/await` — синтаксичний цукор над Promise. Робить асинхронний код схожим на синхронний.

```js
// async функція завжди повертає Promise
async function getUser(id) {
  return { id, name: 'Anna' }; // автоматично огортається в Promise.resolve()
}

// await зупиняє виконання async функції до вирішення Promise
async function loadUserData(userId) {
  try {
    const user = await fetchUser(userId);   // чекаємо результату
    const posts = await fetchPosts(userId); // чекаємо після user
    return { user, posts };
  } catch (error) {
    // Перехоплюємо помилки з будь-якого await
    console.error('Failed to load:', error.message);
    throw error; // перекидаємо вище якщо потрібно
  }
}

// ✅ Паралельне виконання з async/await
async function loadDataParallel(userId) {
  // ❌ Послідовно — повільно
  const user = await fetchUser(userId);
  const posts = await fetchPosts(userId);

  // ✅ Паралельно — швидко
  const [user, posts] = await Promise.all([
    fetchUser(userId),
    fetchPosts(userId),
  ]);

  return { user, posts };
}

// Fetch API — HTTP запити у браузері
async function getGithubUser(username) {
  const response = await fetch(`https://api.github.com/users/${username}`);

  if (!response.ok) {
    throw new Error(`HTTP error! status: ${response.status}`);
  }

  const data = await response.json();
  return data;
}
```

**Практика:** [javascript.info — Async/Await](https://javascript.info/async-await)

---

## Етап 8 — Обробка помилок

```js
// try/catch/finally
async function riskyOperation() {
  try {
    const data = await fetchData();
    return processData(data);
  } catch (error) {
    if (error instanceof TypeError) {
      console.error('Type error:', error.message);
    } else if (error instanceof NetworkError) {
      console.error('Network error:', error.message);
    } else {
      throw error; // невідома помилка — перекидаємо
    }
  } finally {
    cleanup(); // виконується завжди
  }
}

// Власний клас помилки
class ValidationError extends Error {
  constructor(message, field) {
    super(message);
    this.name = 'ValidationError';
    this.field = field;
  }
}

function validateAge(age) {
  if (typeof age !== 'number') {
    throw new ValidationError('Age must be a number', 'age');
  }
  if (age < 0 || age > 150) {
    throw new ValidationError('Age must be between 0 and 150', 'age');
  }
  return true;
}

try {
  validateAge('twenty');
} catch (error) {
  if (error instanceof ValidationError) {
    console.log(`Validation failed on field: ${error.field}`);
  }
}
```

**Практика:** [javascript.info — Обробка помилок](https://javascript.info/try-catch)

---

## Етап 9 — Модулі (ES Modules)

**Теорія:**
Модулі дозволяють розбивати код на файли. Це основа React та Node.js розробки.

```js
// math.js — експорт
export const PI = 3.14159;

export function add(a, b) {
  return a + b;
}

export function subtract(a, b) {
  return a - b;
}

// Default export — один на файл
export default function multiply(a, b) {
  return a * b;
}

// main.js — імпорт
import multiply, { add, subtract, PI } from './math.js';

// Імпорт всього під аліасом
import * as MathUtils from './math.js';
MathUtils.add(1, 2);

// Динамічний імпорт (lazy loading)
async function loadFeature() {
  const { heavyModule } = await import('./heavy-module.js');
  heavyModule.doSomething();
}
```

**Airbnb Best Practice:**
```js
// ✅ Завжди іменовані експорти для утиліт — легше знайти та tree-shaking
export const formatDate = (date) => { /* ... */ };
export const formatCurrency = (amount) => { /* ... */ };

// ✅ Default export для компонентів/класів
export default class UserService { /* ... */ }

// ❌ Не мішай default та named exports без потреби
// ✅ Один файл — одна відповідальність
```

**Практика:** [javascript.info — Модулі](https://javascript.info/modules-intro)

---

## Етап 10 — Важливі патерни та концепції

### 10.1 Immutability (Незмінність)

```js
// ✅ Не мутуй об'єкти — створюй нові
const updateUser = (user, updates) => ({ ...user, ...updates });

const user = { name: 'Anna', age: 25 };
const updatedUser = updateUser(user, { age: 26 });

console.log(user);        // { name: 'Anna', age: 25 } — незмінний
console.log(updatedUser); // { name: 'Anna', age: 26 } — новий

// ✅ Не мутуй масиви
const addItem = (arr, item) => [...arr, item];
const removeItem = (arr, index) => arr.filter((_, i) => i !== index);
const updateItem = (arr, index, item) =>
  arr.map((el, i) => (i === index ? item : el));
```

---

### 10.2 Optional Chaining та Nullish Coalescing

```js
// Optional chaining ?. — безпечний доступ до вкладених властивостей
const user = { profile: { address: { city: 'Kyiv' } } };

// ❌ Старий спосіб — багато перевірок
const city = user && user.profile && user.profile.address && user.profile.address.city;

// ✅ Optional chaining
const city = user?.profile?.address?.city; // 'Kyiv' або undefined
const zip = user?.profile?.address?.zip;   // undefined (без помилки)

// Для методів
const result = obj?.method?.();

// Для масивів
const first = arr?.[0];

// Nullish Coalescing ?? — значення за замовчуванням для null/undefined
const port = process.env.PORT ?? 3000; // 3000 якщо PORT не задано

// ?? vs || — важлива різниця!
const count = 0 || 10;  // 10 — || вважає 0 falsy!
const count2 = 0 ?? 10; // 0  — ?? спрацьовує тільки на null/undefined
```

**Практика:** [javascript.info — Optional chaining](https://javascript.info/optional-chaining)

---

### 10.3 Функціональне програмування — ключові концепції

```js
// Функції вищого порядку (Higher-Order Functions)
// Функція, що приймає або повертає іншу функцію

// Приклад: функція-фабрика
const createMultiplier = (multiplier) => (number) => number * multiplier;

const double = createMultiplier(2);
const triple = createMultiplier(3);

double(5); // 10
triple(5); // 15

// Compose — комбінування функцій
const compose = (...fns) => (value) =>
  fns.reduceRight((acc, fn) => fn(acc), value);

const addOne = (x) => x + 1;
const double2 = (x) => x * 2;
const square = (x) => x * x;

const transform = compose(addOne, double2, square);
transform(3); // square(3)=9 → double(9)=18 → addOne(18)=19

// Curry — перетворення функції на ланцюжок функцій
const curry = (fn) => {
  const arity = fn.length;
  return function curried(...args) {
    if (args.length >= arity) return fn(...args);
    return (...moreArgs) => curried(...args, ...moreArgs);
  };
};

const add = curry((a, b, c) => a + b + c);
add(1)(2)(3); // 6
add(1, 2)(3); // 6
```

**Практика:** [javascript.info — Функції вищого порядку](https://javascript.info/currying-partials)

---

### 10.4 Symbol, Map, Set

```js
// Set — колекція унікальних значень
const set = new Set([1, 2, 3, 2, 1]);
console.log([...set]); // [1, 2, 3]

// Видалення дублікатів з масиву
const unique = (arr) => [...new Set(arr)];
unique([1, 1, 2, 3, 3]); // [1, 2, 3]

// Map — словник з ключами будь-якого типу
const map = new Map();
map.set('key', 'value');
map.set(42, 'number key');
map.set({ id: 1 }, 'object key');

map.get('key'); // 'value'
map.has(42);    // true
map.size;       // 3

// Ітерація по Map
for (const [key, value] of map) {
  console.log(key, value);
}

// Map vs Object — коли що використовувати
// Map: часті додавання/видалення, ключі не рядки, порядок важливий
// Object: статична структура даних, JSON серіалізація
```

**Практика:** [javascript.info — Map та Set](https://javascript.info/map-set)

---

## Етап 11 — Основи DOM (для браузера)

```js
// Пошук елементів
const title = document.querySelector('h1');           // перший h1
const buttons = document.querySelectorAll('.btn');    // всі з класом btn
const form = document.getElementById('login-form');

// Зміна вмісту
title.textContent = 'Новий заголовок'; // безпечно (не парсить HTML)
title.innerHTML = '<span>Текст</span>'; // небезпечно якщо вставляєш user input!

// Зміна стилів та класів
title.classList.add('active');
title.classList.remove('hidden');
title.classList.toggle('dark');
title.classList.contains('active'); // true

// Атрибути
const img = document.querySelector('img');
img.setAttribute('alt', 'My image');
img.getAttribute('src');

// Створення елементів
const li = document.createElement('li');
li.textContent = 'New item';
document.querySelector('ul').appendChild(li);

// Events
const button = document.querySelector('#submit-btn');

button.addEventListener('click', (event) => {
  event.preventDefault(); // зупиняє стандартну поведінку (відправку форми)
  console.log('Clicked!', event.target);
});

// Event Delegation — один обробник на батьківський елемент
document.querySelector('ul').addEventListener('click', (event) => {
  if (event.target.matches('li')) {
    console.log('List item clicked:', event.target.textContent);
  }
});
```

**Практика:** [javascript.info — DOM](https://javascript.info/document)

---

## Етап 12 — Браузерні API

### 12.1 Web Storage API (localStorage / sessionStorage)

**Теорія:**
- `localStorage` — зберігається назавжди (поки не видалиш вручну)
- `sessionStorage` — очищується при закритті вкладки
- Обидва зберігають лише рядки → потрібна серіалізація об'єктів

**Чому важливо:** localStorage — основа будь-якого SPA (токени, теми, кошик).

```js
// Базовий синтаксис
localStorage.setItem('theme', 'dark');
localStorage.getItem('theme');    // 'dark'
localStorage.removeItem('theme');
localStorage.clear();             // видалити все

// ❌ Об'єкти не зберігаються напряму
localStorage.setItem('user', { name: 'Anna' }); // збереже '[object Object]'!

// ✅ Серіалізація через JSON
localStorage.setItem('user', JSON.stringify({ name: 'Anna', age: 25 }));
const user = JSON.parse(localStorage.getItem('user'));

// ✅ Airbnb best practice: не звертайся до Storage напряму скрізь
// Зроби утиліту — одне місце для логіки та обробки помилок
const storage = {
  get(key) {
    try {
      return JSON.parse(localStorage.getItem(key));
    } catch {
      return null;
    }
  },
  set(key, value) {
    localStorage.setItem(key, JSON.stringify(value));
  },
  remove(key) {
    localStorage.removeItem(key);
  },
};

storage.set('cart', [{ id: 1, qty: 2 }]);
const cart = storage.get('cart'); // [{ id: 1, qty: 2 }]
```

**Практика:** [MDN — Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API/Using_the_Web_Storage_API)

---

### 12.2 Fetch API (поглиблено)

**Теорія:**
У Етапі 7 ми познайомились з `fetch`. Тут — повна картина: структура відповіді, відправка даних, скасування запиту.

```js
// Структура Response
async function request(url) {
  const response = await fetch(url);

  console.log(response.ok);      // true якщо status 200-299
  console.log(response.status);  // 200, 404, 500...
  console.log(response.headers.get('Content-Type'));

  // Методи читання тіла відповіді (викликати тільки один раз!)
  const data = await response.json();   // для JSON
  // або response.text()               // для HTML/text
  // або response.blob()               // для файлів/зображень
  // або response.formData()           // для form data

  return data;
}

// POST запит з JSON body
async function createUser(userData) {
  const response = await fetch('/api/users', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
      Authorization: `Bearer ${storage.get('token')}`,
    },
    body: JSON.stringify(userData),
  });

  if (!response.ok) {
    const error = await response.json();
    throw new Error(error.message || `HTTP ${response.status}`);
  }

  return response.json();
}

// AbortController — скасування запиту (наприклад, при розмонтуванні компонента)
async function fetchWithTimeout(url, timeoutMs = 5000) {
  const controller = new AbortController();
  const timeoutId = setTimeout(() => controller.abort(), timeoutMs);

  try {
    const response = await fetch(url, { signal: controller.signal });
    clearTimeout(timeoutId);
    return response.json();
  } catch (error) {
    if (error.name === 'AbortError') {
      throw new Error('Request timed out');
    }
    throw error;
  }
}

// ✅ Airbnb best practice: централізована API-утиліта
const api = {
  baseURL: 'https://api.example.com',

  async request(endpoint, options = {}) {
    const url = `${this.baseURL}${endpoint}`;
    const config = {
      headers: { 'Content-Type': 'application/json', ...options.headers },
      ...options,
      body: options.body ? JSON.stringify(options.body) : undefined,
    };

    const response = await fetch(url, config);

    if (!response.ok) {
      throw new Error(`API Error: ${response.status}`);
    }

    return response.json();
  },

  get: (endpoint) => api.request(endpoint),
  post: (endpoint, body) => api.request(endpoint, { method: 'POST', body }),
  put: (endpoint, body) => api.request(endpoint, { method: 'PUT', body }),
  delete: (endpoint) => api.request(endpoint, { method: 'DELETE' }),
};

// Використання
const users = await api.get('/users');
const newUser = await api.post('/users', { name: 'Anna' });
```

**Практика:** [javascript.info — Fetch](https://javascript.info/fetch)

---

### 12.3 URL та History API

**Теорія:**
`URL` клас і `History API` — це те, на чому побудований React Router. Розуміння цього допоможе не сприймати роутинг як магію.

```js
// URL клас — парсинг і побудова URL
const url = new URL('https://example.com/users?page=2&limit=10#section');

url.hostname;  // 'example.com'
url.pathname;  // '/users'
url.hash;      // '#section'
url.search;    // '?page=2&limit=10'

// URLSearchParams — зручна робота з query string
const params = url.searchParams;
params.get('page');    // '2'
params.get('limit');   // '10'
params.has('sort');    // false

// Побудова URL з параметрами
const buildUrl = (base, queryParams) => {
  const url = new URL(base);
  Object.entries(queryParams).forEach(([key, value]) => {
    url.searchParams.set(key, value);
  });
  return url.toString();
};

buildUrl('https://api.example.com/users', { page: 2, sort: 'name' });
// 'https://api.example.com/users?page=2&sort=name'

// History API — навігація без перезавантаження сторінки (SPA)
// pushState — додає запис в історію і змінює URL
history.pushState({ userId: 42 }, '', '/users/42');

// replaceState — замінює поточний запис (без нового запису в history)
history.replaceState({ page: 2 }, '', '/users?page=2');

// Кнопки "вперед/назад" браузера генерують цю подію
window.addEventListener('popstate', (event) => {
  console.log('Navigated to:', location.pathname);
  console.log('State:', event.state); // { userId: 42 }
  // Тут рендеримо потрібний контент
});

// Простий SPA router
const router = {
  routes: {},

  add(path, handler) {
    this.routes[path] = handler;
  },

  navigate(path) {
    history.pushState({}, '', path);
    this.render(path);
  },

  render(path) {
    const handler = this.routes[path] || this.routes['/404'];
    handler?.();
  },
};

router.add('/', () => { document.body.textContent = 'Home'; });
router.add('/about', () => { document.body.textContent = 'About'; });

// Так React Router навігує між сторінками під капотом
```

**Практика:** [MDN — History API](https://developer.mozilla.org/en-US/docs/Web/API/History_API/Working_with_the_History_API)

---

### 12.4 Timers та requestAnimationFrame

```js
// setTimeout — одноразове виконання через N мілісекунд
const timeoutId = setTimeout(() => {
  console.log('Виконалось через 2 секунди');
}, 2000);

// Скасування до спрацювання
clearTimeout(timeoutId);

// setInterval — повторюється кожні N мілісекунд
const intervalId = setInterval(() => {
  console.log('Tick');
}, 1000);

clearInterval(intervalId); // зупинити

// ❌ Проблема setInterval: якщо колбек виконується довше за інтервал —
// виклики "накопичуються" і виконуються один за одним без паузи

// ✅ Рекурсивний setTimeout — гарантує паузу між завершенням і наступним запуском
const tick = () => {
  doSomething(); // навіть якщо займає 900мс

  setTimeout(tick, 1000); // наступний виклик через 1с ПІСЛЯ завершення
};
setTimeout(tick, 1000);

// requestAnimationFrame — для плавних анімацій (60fps, синхронно з дисплеєм)
// ❌ Погано — setInterval для анімацій не синхронізований з дисплеєм
setInterval(() => moveElement(), 16); // ~60fps але може "рватись"

// ✅ Добре — браузер сам знає коли малювати
const animate = (timestamp) => {
  const progress = (timestamp % 2000) / 2000; // 0 to 1 за 2 секунди
  element.style.transform = `translateX(${progress * 300}px)`;

  requestAnimationFrame(animate); // запитуємо наступний кадр
};

const animId = requestAnimationFrame(animate);
cancelAnimationFrame(animId); // зупинити
```

**Практика:** [javascript.info — Timers](https://javascript.info/settimeout-setinterval)

---

### 12.5 Intersection Observer API

**Теорія:**
Дозволяє відстежувати коли елемент входить або виходить з viewport — без `scroll` event listeners (які дуже сповільнюють сторінку).

**Використання:** lazy loading, infinite scroll, анімації при появі, аналітика (чи побачив користувач блок).

```js
// Базовий синтаксис
const observer = new IntersectionObserver((entries) => {
  entries.forEach((entry) => {
    if (entry.isIntersecting) {
      // Елемент увійшов у viewport
      console.log('Visible:', entry.target);
      entry.target.classList.add('visible');
    }
  });
}, {
  root: null,       // null = viewport браузера
  rootMargin: '0px', // відступ від країв (можна '100px' для pre-loading)
  threshold: 0.5,   // спрацьовує коли 50% елемента видно
});

// Спостерігати за елементами
document.querySelectorAll('.animate-on-scroll').forEach((el) => {
  observer.observe(el);
});

// ✅ Lazy loading зображень
const lazyImages = document.querySelectorAll('img[data-src]');

const imageObserver = new IntersectionObserver((entries) => {
  entries.forEach((entry) => {
    if (entry.isIntersecting) {
      const img = entry.target;
      img.src = img.dataset.src;       // підставляємо реальний src
      img.removeAttribute('data-src');
      imageObserver.unobserve(img);    // більше не стежимо за цим зображенням
    }
  });
}, { rootMargin: '200px' }); // починаємо завантажувати за 200px до появи

lazyImages.forEach((img) => imageObserver.observe(img));

// ✅ Infinite scroll
const sentinel = document.querySelector('#load-more-sentinel');

const scrollObserver = new IntersectionObserver(async ([entry]) => {
  if (entry.isIntersecting) {
    const newItems = await fetchMoreItems();
    renderItems(newItems);
  }
});

scrollObserver.observe(sentinel);

// Зупинити спостереження повністю
observer.disconnect();
```

**Практика:** [MDN — Intersection Observer](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API)

---

### 12.6 Clipboard API

**Теорія:**
Асинхронний API для читання та запису буфера обміну. Вимагає дозволу користувача для читання.

```js
// ✅ Запис у буфер — не потребує дозволу (тільки user gesture: click, тощо)
const copyToClipboard = async (text) => {
  try {
    await navigator.clipboard.writeText(text);
    console.log('Скопійовано!');
  } catch (error) {
    console.error('Не вдалось скопіювати:', error);
  }
};

// Читання з буфера — потребує явного дозволу користувача
const pasteFromClipboard = async () => {
  try {
    const text = await navigator.clipboard.readText();
    return text;
  } catch (error) {
    // Користувач відхилив або немає дозволу
    console.error('Доступ до буфера відхилено');
    return null;
  }
};

// ✅ Компонент "Copy button" (патерн)
const createCopyButton = (textToCopy) => {
  const button = document.createElement('button');
  button.textContent = 'Copy';

  button.addEventListener('click', async () => {
    await copyToClipboard(textToCopy);
    button.textContent = 'Copied!';
    setTimeout(() => { button.textContent = 'Copy'; }, 2000);
  });

  return button;
};
```

**Практика:** [MDN — Clipboard API](https://developer.mozilla.org/en-US/docs/Web/API/Clipboard_API)

---

### 12.7 Geolocation API

**Теорія:**
Отримання GPS-координат користувача. Завжди вимагає явного дозволу.

```js
// Одноразове отримання позиції
const getCurrentPosition = () =>
  new Promise((resolve, reject) => {
    if (!navigator.geolocation) {
      reject(new Error('Geolocation не підтримується'));
      return;
    }

    navigator.geolocation.getCurrentPosition(
      (position) => {
        const { latitude, longitude, accuracy } = position.coords;
        resolve({ latitude, longitude, accuracy });
      },
      (error) => {
        // Коди помилок: 1=PERMISSION_DENIED, 2=POSITION_UNAVAILABLE, 3=TIMEOUT
        reject(new Error(`Geolocation error (${error.code}): ${error.message}`));
      },
      {
        enableHighAccuracy: true, // GPS замість WiFi (повільніше, точніше)
        timeout: 10000,           // максимум 10 секунд
        maximumAge: 60000,        // використовувати кешовані дані до 1 хв
      },
    );
  });

// Використання
async function showUserLocation() {
  try {
    const { latitude, longitude } = await getCurrentPosition();
    console.log(`Ти знаходишся: ${latitude}, ${longitude}`);
  } catch (error) {
    console.error(error.message);
  }
}

// Відстеження позиції в реальному часі (наприклад, навігація)
const watchId = navigator.geolocation.watchPosition(
  (position) => {
    updateMapPosition(position.coords);
  },
  (error) => console.error(error),
);

// Зупинити відстеження (важливо! інакше витрачає батарею)
navigator.geolocation.clearWatch(watchId);
```

**Практика:** [MDN — Geolocation API](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API)

---

### 12.8 Web Workers (огляд)

**Теорія:**
JavaScript — однопотоковий. Важкі обчислення (сортування мільйона записів, шифрування, обробка зображень) **заморожують UI**. Web Workers виконуються у окремому потоці і не мають доступу до DOM.

```js
// worker.js — окремий файл (свій scope, без window/document)
self.addEventListener('message', (event) => {
  const { data } = event;

  // Важке обчислення (наприклад, факторіал великого числа)
  const result = heavyCalculation(data.number);

  // Відправляємо результат назад
  self.postMessage({ result });
});

function heavyCalculation(n) {
  let result = 1n; // BigInt для великих чисел
  for (let i = 2n; i <= BigInt(n); i++) {
    result *= i;
  }
  return result.toString();
}

// main.js — головний потік
const worker = new Worker('./worker.js');

// Відправити дані у воркер
worker.postMessage({ number: 10000 });

// Отримати результат (UI не заморожується поки воркер рахує)
worker.addEventListener('message', (event) => {
  console.log('Результат:', event.data.result);
});

worker.addEventListener('error', (error) => {
  console.error('Worker error:', error.message);
});

// Зупинити воркер коли більше не потрібен
worker.terminate();

// ✅ Коли використовувати Web Workers:
// - Парсинг/обробка великих JSON
// - Криптографія
// - Обробка зображень/відео
// - Складні математичні обчислення

// ❌ Не потрібні для:
// - Звичайних HTTP запитів (fetch і так не блокує)
// - Більшості UI операцій
```

**Практика:** [MDN — Web Workers](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Using_web_workers)

---

## Фінальний проєкт перед React/Node.js

Побудуй **Todo App без фреймворків**, що включає:
- [ ] Додавання/видалення/редагування задач
- [ ] Фільтрація (all/active/completed)
- [ ] Збереження у `localStorage`
- [ ] Відображення кількості незавершених задач
- [ ] Валідація вводу з кастомними помилками

```js
// Структура даних — незмінна
const state = {
  todos: [],
  filter: 'all', // 'all' | 'active' | 'completed'
};

// Чисті функції для роботи зі станом
const addTodo = (state, text) => ({
  ...state,
  todos: [...state.todos, { id: Date.now(), text, completed: false }],
});

const toggleTodo = (state, id) => ({
  ...state,
  todos: state.todos.map((todo) =>
    todo.id === id ? { ...todo, completed: !todo.completed } : todo
  ),
});

const getFilteredTodos = (state) => {
  const { todos, filter } = state;
  if (filter === 'active') return todos.filter((t) => !t.completed);
  if (filter === 'completed') return todos.filter((t) => t.completed);
  return todos;
};
```

**Практика:** [The Odin Project — Todo List](https://www.theodinproject.com/lessons/node-path-javascript-todo-list)

---

## Корисні ресурси

| Ресурс | Призначення |
|--------|-------------|
| [javascript.info](https://javascript.info) | Найкраща документація по JS |
| [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript) | Офіційний довідник |
| [Airbnb Style Guide](https://github.com/airbnb/javascript) | Стандарт написання коду |
| [The Odin Project](https://www.theodinproject.com/paths/full-stack-javascript) | Практичні проєкти |
| [javascript30.com](https://javascript30.com) | 30 проєктів за 30 днів |
| [exercism.org/tracks/javascript](https://exercism.org/tracks/javascript) | Задачі з ментором |
| [FreeCodeCamp JS](https://www.freecodecamp.org/learn/javascript-algorithms-and-data-structures/) | Інтерактивні завдання |
| [You Don't Know JS](https://github.com/getify/You-Dont-Know-JS) | Поглиблена книга (безкоштовно) |

---

## Порядок після цього плану

```
JavaScript (цей план)
        ↓
    React.js
  (компоненти, hooks, state, props, routing)
        ↓
    Node.js + Express
  (серверна розробка, REST API)
        ↓
  Бази даних (PostgreSQL або MongoDB)
        ↓
  TypeScript (типізація)
        ↓
  Fullstack проєкти
```
