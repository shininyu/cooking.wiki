# 1. 자바스크립트 셀렉터에 대해서
## 1.1 자바스크립트 셀렉터란?
문서를 자바스크립트로 제어하려면 제어의 대상에 해당되는 객체를 찾는 것이 제일 먼저 해야 하는 일입니다. 문서 내에서 객체를 찾는 방법으로는 document 객체의 메소드를 이용하는 것이 있습니다.

## 1.2 document 객체
document 객체는 웹 페이지 그 자체를 의미합니다. 웹페이지 존재하는 HTML 요소에 접근하고자 할 때는 반드시 document 객체부터 시작해야 합니다. document 객체는 HTML 요소를 선택하는 다양한 메소드를 제공합니다.

# 2. HTML 요소의 선택
HTML 요소를 다루기 위해서는 우선 해당 요소를 선택해야만 합니다. 자바스크립트에서 특정 HTML 요소를 선택하는 방법은 다음과 같습니다.

### 2.1 HTML 태그 이름을 이용한 선택
getElementsByTagName() 메소드는 HTML 태그 이름을 이용하여 HTML 요소를 선택합니다.
<pre><code>
var selectedItem = document.getElementsByTagName("li"); // 모든 li 요소를 선택함.

for (var i = 0; i < selectedItem.length; i++) {
&nbsp;&nbsp;selectedItem.item(i).style.color = "red"; // 선택된 모든 요소의 텍스트 색상을 변경함.
}

</code></pre>
 - item() 메소드는 해당 HTML 객체 집합에서 전달받은 인덱스에 해당하는 요소를 반환합니다
 - HTML 요소의 style 프로퍼티를 이용하면, 해당 요소의 CSS 스타일을 변경할 수 있습니다.

### 2.2 아이디를 이용한 선택
getElementsById() 메소드는 아이디를 이용하여 HTML 요소를 선택합니다.
 <pre><code>
var idItem = document.getElementById("even"); &nbsp;&nbsp;// 아이디가 "even"인 요소를 선택함.
idItem.style.color = "blue";

</pre></code>

### 2.3 클래스를 이용한 선택
getElementsByClassName() 메소드는 클래스 이름을 이용하여 HTML 요소를 선택합니다.
<pre><code>
var classItem = document.getElementsByClassName("textodd"); // 클래스가 "textodd"인 모든 요소를 선택함.

for (var i = 0; i < classItem.length; i++) {
  classItem.item(i).style.color = "purple";  // 선택된 모든 요소의 텍스트 색상을 변경함.
}

</code></pre>

### 2.4 name 속성을 이용한 선택
getElementByName() 메소드는 HTML 요소의 name 속성을 이용하여 HTML 요소를 선택합니다.
<pre><code>
var nameItem = document.getElementsByName("first"); // name 속성값이 "first"인 모든 요소를 선택함.

for (var i = 0; i < nameItem.length; i++) {
  nameItem.item(i).style.color = "green";  // 선택된 모든 요소의 텍스트 색상을 변경함.
}

</code></pre>

### 2.5 CSS 선택자(selector)를 이용한 선택
querySelectorAll(), querySelector() 메소드는 CSS 선택자(아이디, 클래스, 속성, 속상값 등)를 이용하여 HTML 요소를 선택합니다.
<pre><code>
var styleItem = document.querySelectorAll("li.selection");  // 클래스가 "selection"인 요소 중에서 li 요소만을 선택함.

for (var i = 0; i < styleItem.length; i++) {
  styleItem.item(i).style.color = "pink";  // 선택된 모든 요소의 텍스트 색상을 변경함.
}

</code></pre>

### 2.6 HTML 객체 집합을 이용한 선택
HTML DOM에서 제공하는 객체 집합(object collection)을 이용하여 HTML 요소를 선택할 수 있습니다.
<pre><code>
var title = document.title; // head 태그 내 title 요소를 선택함.
document.write(title);

var otherElement = document.forms; // document.forms를 선택시 form 요소를 모두 반환
console.log(otherElement); 
// 객체 집합으로 접근시, 해당 요소가 문서 노드일 경우 #document를 반환, 요소 노드일 경우 태그 이름을 반환 속성 노드일 경우 속성 이름을 반환 텍스트 노드일 경우 요소 내의 텍스트, 문자열을 반환합니다.

</code></pre>

# 3. 노드(node)로의 접근
HTML DOM은 노드(node)라고 불리는 계층적 단위에 정보를 저장하고 있습니다. HTML DOM은 이러한 노드들을 정의하고, 그들 사이의 관계를 설명해 주는 역할을 합니다. 이러한 노드들의 집합을 노드 트리라고 불리며 노드 트리는 최상위 레벨인 루트 노드(root node)로부터 시작하여, 가장 낮은 레벨인 텍스트 노드까지 뻗어 내려갑니다.

## 3.1 DOM 이란?
DOM은 Document Object Model의 약자로 문서 객체 모델을 의미합니다. 문서 객체 모델은 XML이나 HTML 문서에 접근하기 위한 일종의 인터페이스입니다. 이 객체 모델은 문서 내의 모든 요소를 정의하고, 각각의 요소에 접근하는 방법을 제공합니다.
<img width="100%">
![계층구조](https://upload.wikimedia.org/wikipedia/commons/5/5a/DOM-model.svg)
</img>

## 3.2 노드 간의 관계를 이용하여 접근하기
HTML DOM에서 노드 간의 관계는 다음과 같은 프로퍼티로 정의됩니다.

### 3.2.1 parentNode: 부모 노드
 
<pre><code>
var listParent = document.getElementById("even");
var listfind = listParent.parentNode;
console.log(listfind);

var listAnother = listParent.parentElement;
console.log(listAnother);

</code></pre>

### 3.2.2 childNode: 자식 노드 리스트
 
<pre><code>
var listUp = document.getElementById("list_up");
var listNode = listUp.childNodes;
console.log("#list_up의 자식 노드 개수는? - " + listNode.length +"개");

var listElement = listUp.children;
console.log("#list_up의 자식 요소 개수는? - " + listElement.length + "개");

var listElementTotal = listUp.childElementCount;
console.log("#list_up의 자식 요소 개수는? - " + listElementTotal+"개");

</code></pre>
- #list_up의 childNodes에는 요소 노드인 li뿐만 아닌 텍스트 노드까지 포함됩니다
- 파이어폭스나 기타 브라우저들은 띄어쓰기나 줄 바꿈을 텍스트 노드(text node)로 취급합니다  
  ---> 요소와 요소 사이의 줄바꿈을 text 요소로 인지 = 11개

<pre><code>
var listUp = document.getElementById("list_up");
var listNode = listUp.childNodes;

for (var i = 0; i < listNode.length; i++) {
  var listgroup =  listNode.item(i);
  console.log(listNode.item(i));
}

</code></pre>

### 3.2.3 firstChild: 첫 번째 자식 노드

<pre><code>
var listUp = document.getElementById("list_up");
var listNode = listUp.childNodes;

var firstKids = listUp.firstChild; //ul요소와 li요소 사이의 text노드
console.log(firstKids);

var firstSon = listUp.firstElementChild; //첫 번째 li
console.log(firstSon);

</code></pre>
 
### 3.2.4 lastChild: 마지막 자식 노드

<pre><code>
var listUp = document.getElementById("list_up");
var listNode = listUp.childNodes;

var lastKids = listUp.lastChild;
console.log(lastKids);

ver lastDaughter = listUp.lastElementChild;
console.log(lastDaughter);

</code></pre>

### 3.2.5 nextSibling: 다음 형제 노드

<pre><code>
var listUp = document.getElementById("list_up");
var listNode = listUp.childNodes;

listUp.firstChild.nextSibling.style.color = "blue";

</code></pre>
 
### 3.2.6 previousSibling: 이전 형제 노드

<pre><code>
var listUp = document.getElementById("list_up");
var listNode = listUp.childNodes;

listUp.lastChild.previousSibling.style.color = "green"; 
</code></pre>

