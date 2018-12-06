# 1. 자바스크립트 셀렉터에 대해서
## 1.1 자바스크립트 셀렉터란?
문서를 자바스크립트로 제어하려면 제어의 대상에 해당되는 객체를 찾는 것이 제일 먼저 해야 하는 일입니다. 문서 내에서 객체를 찾는 방법으로는 document 객체의 메소드를 이용하는 것이 있습니다.

## 1.2 document 객체
document 객체는 웹 페이지 그 자체를 의미합니다. 웹페이지 존재하는 HTML 요소에 접근하고자 할 때는 반드시 document 객체부터 시작해야 합니다. document 객체는 HTML 요소를 선택하는 다양한 메소드를 제공합니다.

# 2. HTML 요소의 선택
HTML 요소를 다루기 위해서는 우선 해당 요소를 선택해야만 합니다. 자바스크립트에서 특정 HTML 요소를 선택하는 방법은 다음과 같습니다.

### HTML 태그 이름을 이용한 선택
getElementsByTagName() 메소드는 HTML 태그 이름을 이용하여 HTML 요소를 선택합니다.
<pre><code>var selectedItem = document.getElementsByTagName("li"); 
    &nbsp;// 모든 li 요소를 선택함.
    for (var i = 0; i < selectedItem.length; i++) {
    &nbsp;&nbsp;selectedItem.item(i).style.color = "red"; 
    // 선택된 모든 요소의 텍스트 색상을 변경함.
    }</code></pre>
 - item() 메소드는 해당 HTML 객체 집합에서 전달받은 인덱스에 해당하는 요소를 반환합니다
 - HTML 요소의 style 프로퍼티를 이용하면, 해당 요소의 CSS 스타일을 변경할 수 있습니다.

### 아이디를 이용한 선택
getElementsById() 메소드는 아이디를 이용하여 HTML 요소를 선택합니다.
 <pre><code>var idItem = document.getElementById("even");	
&nbsp;&nbsp;// 아이디가 "even"인 요소를 선택함.
idItem.style.color = "blue";</pre></code>

### 클래스를 이용한 선택