## PUT, DELETE RequestParam 도전

### 서론
* 신입 프로젝트를 진행할 때, HTTP DELETE Method로 어떤 컨텐츠 삭제하는 ajax로 쏘고 컨트롤러에 매핑하는 로직을 구현하려 했습니다.
* 변수로 컨텐츠의 id는 @PathVariable로 받고, 그 외의 필요한 변수들은 @RequestParam으로 받으려고 했습니다.
* **그런데** 컨텐츠 id를 제외한 부가적인 변수들은 URL에 포함하지 않고 바디에 넣어 요청하니 @RequestParam에 매핑되지 않았습니다.
* (지금 생각해보니 body에 담지않고 query string으로 날렸으면 될껄...)
<br/>

<br/>

### 본론 1

* @RequestBody를 통해 받을 수 있었지만 그러면 또 추가적인 작업을 하는 것이 싫고, @RequestParam으로 받고자 구글링을 해보니 다소 충격적인 내용을 보게 되었습니다.

* 문제는 spring문제가 아닌 tomcat에 있었습니다. tomcat에서 request의 body 내용을 HTTP POST Method 일 때만 파싱해오도록 설정되어 있기 때문이라는 내용이었습니다.  _참고 [1]_

* 이를 해결하기 위한 한가지 방법으로, HTTP DELETE Method 일 경우에도 request의 body 내용을 파싱하도록 설정하는 것이였습니다.

* 그 설정은 tomcat의 server.xml에서 parseBodyMethods="POST, DELETE" 이런 식으로 설정해 주는 것입니다.   _참고 [2]_

  ![](https://github.com/Hwannnn/wiki/blob/master/apache/httpd.conf/parsebody%EC%84%A4%EC%A0%95.PNG?raw=true)
<br/>  ​

* 이 설정이 어떻게 실행되는지 톰캣 라이브러리를 슬쩍 봤습니다.  _참고 [3]_

* Connector.java  

* 아래 그림을 보면 parseBodyMethods의 디폴트 값이 POST이라서, HTTP POST Method일 때는 별다른 설정없이  body 내용을 잘 가져올 수 있었습니다.

  ![](https://github.com/Hwannnn/wiki/blob/master/apache/httpd.conf/Connector_parseBody.PNG?raw=true)
<br/>


* parseBodyMethods의 getter, setter를 미루어보아, server.xml에서 설정한 문자열을 그대로 저장할 뿐만아니라 여러 개일 경우  ','로 잘라서 hashset 형태로 저장해놓는 것을 볼 수 있었습니다.

![](https://github.com/Hwannnn/wiki/blob/master/apache/httpd.conf/Connector_parseBody_getset.PNG?raw=true)
<br/>


* Request.java 

* 실제로 request가 들어오면 parseBodyMethods로 설정한 HTTP Method에 있는지 비교하는 부분입니다.

* 비교된 이후에, 포함된다면 이후에 파싱이 진행되는 걸로 보았습니다.

  ![](https://github.com/Hwannnn/wiki/blob/master/apache/httpd.conf/Request_parseParameter.PNG?raw=true)  
  ![](https://github.com/Hwannnn/wiki/blob/master/apache/httpd.conf/Request_parseBody%ED%99%95%EC%9D%B8.PNG?raw=true)
<br/>




## 본론 2
* 어느 멘토님께서 보시고 이 방법말고도 다른 방법이 있다고 말씀해주셔서 조금 더 구글링을 해봤습니다.

* 그 결과. 스프링에서 제공하는 필터가 있었습니다.

* request가 들어오면 서블릿에 가기전에 springframework.web.filter.HttpPutFormContentFilter 를 통해 필터단에서 request.getMethod()가 PUT과 PATCH이고 미디어 타입이 application/x-www-form-urlencode인 경우에 body를 파싱을 하는 것을 볼 수 있었습니다.   _참고 [4]_
  ![](https://github.com/Hwannnn/wiki/blob/master/apache/httpd.conf/HttpPutFormContentFilter.PNG?raw=true)
<br/>
  ​

* 그러나 HttpDeleteFormContentFilter는 없었습니다. 물론, 위의 코드를보아 HttpPutFormContentFilter에 DELETE 검사만 추가하여 똑같은 로직을 태워서 커스텀으로 만든 필터를 만들기는 쉬워보였습니다.
<br/>




## 결론

* 결국 1번 방법으로 PUT과 DELETE를 추가해서 설정하여 문제를 해결했습니다.

* 그런데 왜 tomcat은 POST만 디폴트로 하였을는지.. 또 왜 스프링은 HttpDeleteFormContentFilter은 만들지 않았는지 생각이 들지만, 그건 RESTful을 더 공부하면서 생각해봐야 할 것같습니다..(더 공부해서 공유해보자니 오래걸릴 거 같습니다.)
<br/>
  ​

* 두 방법에 대해 알아보고나니 HTTP PUT, DELETE Method를 사용하면서 Body에 데이터를 담아야했나 생각이 들으실 거 같습니다. 저도 지금 그렇게 생각합니다. 근데 당시에는 POST는 되는데 왜 PUT, DELETE는 안되나 싶어서 알아보게 되었고, 전혀 생각치 못한 tomcat의 문제?였다걸 알게 되서 재밌었습니다.



## 참고 URL

* 참고 [1]

https://stackoverflow.com/questions/10994049/spring-mvc-using-requestparam-with-requestmethod-delete-on-tomcat-6-0-35  

* 참고 [2]

https://stackoverflow.com/questions/25375046/passing-data-in-the-body-of-a-delete-request  

* 참고 [3]

http://rsiunisma.com/lib/apache-tomcat-7.0.42-src/apache-tomcat-7.0.42-src/java/org/apache/catalina/connector  

* 참고 [4]

https://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/web/filter/HttpPutFormContentFilter.html