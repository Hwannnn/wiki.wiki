## <%@ include file="URL" %>
* jsp 전용태그 지시자로써, 정적 include라고 부른다.
* 부모 jsp 파일이 서블릿 자바 파일로 변환 되기 전에 자식 jsp 파일의 모든 내용이 부모 jsp 파일에 include 한다.
* 따라서, 하나의 서블릿 자바 파일 내에 부모 jsp 내용과 자식 jsp 내용이 모두 포함되어 컴파일 되므로 각 jsp 파일들에서 선언한 변수들이 공유된다.
* 그러나 이런식으로 변수들이 선언된 페이지들을 많이 include 하면, 유지보수시에 어디서 선언된 변수들인지 추적이 어려워 질 수 있다.


## <jsp:include page="URL"></jsp:include>
* jsp 액션태그로써, 동적 include라고 부른다.
* 부모 jsp 파일이 서블릿 자바 파일로 변환되어 컴파일 된 후 html 문서로 실행되어질 시점에서 자식 jsp 파일이 include 되어 웹 브라우저로 보여진다.
* 정적 include 와 달리, 하나의 서블릿 자바 파일에 모든 내용이 포함되어 컴파일 되는 것이 아니라서 변수들이 공유 되지 않는다.
* 단, 부모 jsp 파일에서 선언한 변수를 <jsp:param name="" value="" /> 를 통해 자식 jsp 파일에서 request.getParameter로 꺼내 사용할 수 있다.

## <c:import url="URL" />
* jstl을 이용해 jsp 파일을 include 한 방법이다.
* 위에서 언급한 두 가지 방법으로는 할 수 없는 원격지의 jsp 파일을 include 할 수 있다.
* 사실 동적 include 방법을 조금 더 강력하게 만든 방법이라고 한다. 그 중 가장 큰 특징이 원격지 파일 include.
* 변수를 넘겨 주는 방법 또한 <c:param name="" value=""></c:param> 으로 비슷하다.


***

### 정적, 동적 의미
* 하나의 파일에 모두 포함 시킨 후 컴파일되어 웹 브라우저로 보여지는 부분을 정적이라 표현하고,
* 각각이 컴파일 되어진 것들을 웹 브라우저로 보여질때 include되는 부분을 보고 동적이라고 하는것 같다.

### 정적, 동적 장단점 (feat. 자바 웹 개발 완벽 가이드 141p, 위키북스)
* 정적 include는 하나의 컴파일된 파일이 로드되므로 비교적 속도가 빠를 수 밖에 없다. 그러나 하나의 파일이(구체적으로 _jspServeice 메소드가) 길어지는 단점이 있다. (컴파일 된 자바 메소드의 바이트 코드는 65,534 바이트를 넘길 수 없다고 한다.)
* 동적 include는 이런 바이트 코드 길이에 대해 신경 쓸 필요가 없지만, 페이지 로드시 매번 include 되므로 성능이 떨어질 수 밖에 없다.
* 결국, 상황에 맞게 선택하여 사용해야 하지만, **대부분의 경우 정적 include를 사용하는 것이 좋다고 한다.**

* 얼마나 성능 차이가 나는지는 다음 블로그를 보면 약 38배 차이가 난다고 한다. (feat. http://12bme.tistory.com/135)

***


### <자식의 jsp 코드>

![](https://github.com/Hwannnn/wiki/blob/master/jsp_include/%EC%9E%90%EC%8B%9Djsp.PNG?raw=true)

### <정적 include 부모의 jsp 코드>

![](https://github.com/Hwannnn/wiki/blob/master/jsp_include/%EB%B6%80%EB%AA%A8jsp_%EC%A0%95%EC%A0%81.PNG?raw=true)

### <정적 include 부모의 변환된 서블릿 코드>
### - 자식의 jsp 내용이 모두 포함되어 서블릿 코드로 변환된 것을 볼 수 있다.

![](https://github.com/Hwannnn/wiki/blob/master/jsp_include/%EB%B6%80%EB%AA%A8%EC%84%9C%EB%B8%94%EB%A6%BF%EC%BD%94%EB%93%9C_%EC%A0%95%EC%A0%81.PNG?raw=true)

### <동적 include 부모의 jsp 코드>

![](https://github.com/Hwannnn/wiki/blob/master/jsp_include/%EB%B6%80%EB%AA%A8jsp_%EB%8F%99%EC%A0%81.PNG?raw=true)

### <동적 include 부모의 변환된 서블릿 코드>
### - 자식의 jsp 내용이 포함되는 것이 아니라 런타임시 RequestDispatcher.include()를 수행하는 코드가 들어가 있는 것을 볼 수 있다.

![](https://github.com/Hwannnn/wiki/blob/master/jsp_include/%EB%B6%80%EB%AA%A8%EC%84%9C%EB%B8%94%EB%A6%BF%EC%BD%94%EB%93%9C_%EB%8F%99%EC%A0%81.PNG?raw=true)

### <정적 include 부모 jsp 결과 화면>

![](https://github.com/Hwannnn/wiki/blob/master/jsp_include/%EC%A0%95%EC%A0%81include%EA%B2%B0%EA%B3%BC.PNG?raw=true)

### <동적 include 부모 jsp 결과 화면>
### - 자식 jsp와 변수가 공유되지 않으므로 에러 발생한다.

![](https://github.com/Hwannnn/wiki/blob/master/jsp_include/%EB%8F%99%EC%A0%81include%EA%B2%B0%EA%B3%BC.PNG?raw=true)

