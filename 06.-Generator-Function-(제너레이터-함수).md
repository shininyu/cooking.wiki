# 1. 제너레이터란?
제너레이터(generator) 함수는 이터러블을 생성하는 함수입니다. 제너레이터 함수를 사용하면 이터레이션 프로토콜(_protocol = 미리 약속된 규칙_)을 준수해 이터러블을 생성하는 방식보다 간편하게 이터러블을 구현할 수 있습니다. 또한, 제너레이터 함수는 비동기 처리에 유용하게 사용됩니다.

## 1.1. 이터러블이란?
**이터러블(Iterable)** 이란 사전적 의미로는 반복될 수 있는, 반복할 수 있는 이라는 의미를 가지고 있습니다. 프로그래밍상에서도 해당 의미로 사용되고 있으며 list라든지 array라든지 each문을 사용할 수 있은 오브젝트, 혹은 자료형이라고 할 수 있습니다.

## 1.2 동기(Synchronous)와 비동기(Asynchronous)
동기적 일처리 방식은 순차적으로 일을 스스로 끝내 나가는 방식을 의미하고, 비동기적 일처리 방식은 해야 할 일을 위임하고 기다리는 방식을 의미합니다.<br/><br/> 그렇기 때문에 **동기식 처리 모델은 직렬적으로 task를 수행**하고, **비동기식 처리 모델은 병렬적으로 task를 수행**합니다. <br/><br/>즉, 동기식 처리 모델은 태스크는 순차적으로 실행되며 어떤 작업이 수행 중이면 다음 작업은 대기하게 되지만 비동기식 처리 모델은 이전 태스크가 종료되지 않은 상태라 하더라도 대기하지 않고 다음 태스크를 실행하게 됩니다.

<pre><code>/*동기적 방식*/
function func01() { 
    console.log('func01'); 
    func02(); 
} 

function func02() { 
    console.log('func02'); 
    func03(); 
} 

function func03() { 
    console.log('func03'); 
} 

func01();
</code></pre>

<pre><code>/*비동기적 방식*/
function func1() { 
    console.log('func1'); 
    func2(); 
} 

function func2() { 
    setTimeout(function() { 
        console.log('func2'); 
    }, 0); 
    
    func3(); 
} 

function func3() { 
    console.log('func3'); 
} 

func1(); 
</code></pre>

## 1.3. 제너레이터 함수의 특징
제너레이터 함수는 일반 함수와는 다른 독특한 동작을 합니다. 제너레이터 함수는 일반 함수와 같이 함수의 코드 블록을 한 번에 실행하지 않고 함수 코드 블록의 실행을 일시 중지했다가 필요한 시점에 재시작할 수 있는 특수한 함수입니다.<br /><br />
제너레이터 함수는 function* 키워드로 선언합니다. 그리고 하나 이상의 yield 문을 포함합니다. <br />
1. 제너레이터는 이터러블(iterable)이면서 동시에 이터레이터(iterator)인 객체입니다.
2. 제너레이터 함수가 생성한 제너레이터는 Symbol.iterator 메소드를 소유한 이터러블입니다.
3. 제너레이터는 next 메소드를 소유합니다.
4. next 메소드를 호출하면 **value**(_yield문이 반환한 값_), **done 프로퍼티**(_제너레이터 함수 내 모든 yield문이 실행되었는지를 나타내는 boolean 타입의 값_)를 갖는 이터레이터 리절트 객체를 반환합니다.
<pre><code>//제너레이터 함수 정의
function* counter(){
    console.log('첫 번째 호출');
    yield 1;                  // 첫 번째 호출 시에 이 지점까지 실행됩니다.
    console.log('두 번째 호출');
    yield 2;                  // 두 번째 호출 시에 이 지점까지 실행됩니다.
    console.log('세 번째 호출'); // 세 번째 호출 시에 이 지점까지 실행됩니다.
}

const generatorObj1 = counter();

console.log(Symbol.iterator in generatorObj1); // true
console.log('next' in generatorObj1); // true

console.log(generatorObj1.next()); // 첫 번째 호출 {value: 1, done: false}
console.log(generatorObj1.next()); // 두 번째 호출 {value: 2, done: false}
console.log(generatorObj1.next()); // 세 번째 호출 {value: undefined, done: true}
</code></pre>
제너레이터 함수를 호출하면 제너레이터 함수의 코드 블록이 실행되는 것이 아니라 제너레이터 객체를 반환합니다.<br/><br/>
제너레이터 객체는 이터러블이며 동시에 이터레이터입니다. 따라서 next 메소드를 호출하기 위해 Symbol.iterator 메소드로 이터레이터를 별도로 생성할 필요가 없습니다. <br/><br/>
제너레이터 함수가 생성한 제너레이터 객체의 next 메소드를 호출하면 처음 만나는 yield 문까지 실행되고 일시 중단(suspend)됩니다.<br/> 또 다시 next 메소드를 호출하면 중단된 위치에서 다시 실행(resume)이 시작하여 다음 만나는 yield 문까지 실행되고 또 다시 일시 중단됩니다.<br/><br/>

# 2. 제너레이터 활용
## 2.1. 비동기 처리
제너레이터를 사용해 비동기 처리를 동기 처리처럼 구현할 수 있습니다. 다시 말해 비동기 처리 함수가 처리 결과를 반환하도록 구현할 수 있습니다.<br/>
<pre><code>function getUser(genObj, username) {
    fetch(`https://api.github.com/users/${username}`)
    .then(res => res.json())
    // 1. 제너레이터 객체에 비동기 처리 결과를 전달
    .then(user => genObj.next(user.name));
}

// 제너레이터 객체 생성
const g = (function* (){
    let user;
    // 2. 비동기 처리 함수가 결과를 반환
    // 비동기 처리의 순서가 보장됨
    user = yield getUser(g, 'jeresig');
    console.log("generator function 활용 " + user);
}());

//g.next();
</code></pre>

1. 비동기 처리가 완료되면 next 메소드를 통해 제너레이터 객체에 비동기 처리 결과를 전달
2. 제너레이터 객체에 전달된 비동기 처리 결과는 user 변수에 할당

### 2.1.1. async/await로 구현
비동기 처리를 동기 처리처럼 구현할 수 있는 async/await가 ES7에 도입되었습니다.<br/><br/>
async 함수에는 await식이 포함될 수 있습니다. <br/>이 식은 **async 함수의 실행을 일시 중지하고 전달된 Promise의 해결을 기다린 다음, async 함수의 실행을 다시 시작하고 완료 후 값을 반환**하도록 합니다.<br/><br/>
await 키워드는 async 함수에서만 유효합니다. async 함수의 본문 외부에서 사용할 경우에는 SyntaxError가 발생합니다.
<pre><code>function getUsers(username){
    return fetch(`https://api.github.com/users/${username}`)
    .then(res => res.json())
    .then(user => user.name);
}

async function getUsersAll(){
    let user;
    user = await getUsers('ahejlsberg');
    console.log("async&await 활용 " + user);
}

//getUsersAll();
</code></pre>