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
제너레이터 함수 정의는 function* 키워드를 통해 할 수 있습니다.
<pre><code>//제너레이터 함수 정의
function* counter(){
    for(const v of [1, 2, 3]) yield v;
    // => yield* [1, 2, 3]
}

//제너레이터 함수를 호출하면 제너레이터를 반환한다.
let generatorObj = counter();

//제너레이터는 이터러블이다.
console.log(Symbol.iterator in generatorObj); //true

for(const i of generatorObj){
    console.log(i); // 1 2 3
}

generatorObj = counter();

//제너레이터는 이터레이터이다.
console.log('next' in generatorObj); //true

console.log(generatorObj.next()); //{value: 1, done: false}
console.log(generatorObj.next()); //{value: 2, done: false}
console.log(generatorObj.next()); //{value: 3, done: false}
console.log(generatorObj.next()); //{value: undefined, done: true}
</code></pre>