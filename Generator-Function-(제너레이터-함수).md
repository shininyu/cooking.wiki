# 01. 제너레이터란?
제너레이터(generator) 함수는 이터러블을 생성하는 함수입니다. 제너레이터 함수를 사용하면 이터레이션 프로토콜(_protocol = 미리 약속된 규칙_)을 준수해 이터러블을 생성하는 방식보다 간편하게 이터러블을 구현할 수 있습니다. 또한, 제너레이터 함수는 비동기 처리에 유용하게 사용됩니다.

## 01.1. 이터러블이란?
**이터러블(Iterable)** 이란 사전적 의미로는 반복될 수 있는, 반복할 수 있는 이라는 의미를 가지고 있습니다. 프로그래밍상에서도 해당 의미로 사용되고 있으며 list라든지 array라든지 each문을 사용할 수 있은 오브젝트, 혹은 자료형이라고 할 수 있습니다.

## 01.2 동기(Synchronous)와 비동기(Asynchronous)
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