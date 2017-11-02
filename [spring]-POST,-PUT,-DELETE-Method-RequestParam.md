## PUT, DELETE RequestParam 도전

### 서론
* 신입 프로젝트를 진행할 때, HTTP DELETE Method로 어떤 컨텐츠 삭제하는 ajax로 쏘고 컨트롤러에 매핑하는 로직을 구현하려 했습니다.
* 변수로는 컨텐츠의 id를 @PathVariable로 받고, 그 외의 필요한 변수들은 @RequestParam으로 받으려고 했습니다.
* **그런데** @RequestParam이 작동되지 않았다... Fiddler로 확인해봤을 때, Request는 application/x-www-form-urlencoded으로 데이터가 body에 잘 담겨서 날라갔다.. POST에선 잘 되었는데..

### 본론 1
* @RequestBody를 통해 Map 형식으로 받을 수 있었는데 그러면 또 get해서 뽑고 하기 싫어서, 곧 죽어도 @RequestParam으로 받고자 구글링을 해 본 결과.
* 이는 spring문제가 아닌 tomcat에서 request의 body 내용을 HTTP POST Method 일 때만 파싱해오도록 설정되어 있기 때문이라고 한다.
* 이를 해결하기 위한 한가지 방법으로, HTTP DELETE Method 일 경우에도 request의 body 내용을 파싱하도록 하는 것이였다.
* 그 설정은 tomcat의 server.xml에서 parseBodyMethods="POST, DELETE" 이런 식으로 작성해 주는 것이다.  
![](https://github.com/Hwannnn/wiki/blob/master/apache/httpd.conf/parsebody%EC%84%A4%EC%A0%95.PNG?raw=true)
<br/>

* 어떻게 실행되는지 톰캣 라이브러리를 슬쩍 봤다.
* Connector.java  
![](https://github.com/Hwannnn/wiki/blob/master/apache/httpd.conf/Connector_parseBody.PNG?raw=true)
* parse할 Method의 디폴트 값이 POST인 것을 확인했다.
<br/>

![](https://github.com/Hwannnn/wiki/blob/master/apache/httpd.conf/Connector_parseBody_getset.PNG?raw=true)
* 스트링 문자열을 받아서 ","로 split하여 List로 set하는 것을 확인했다.
<br/>

* Request.java  
![](https://github.com/Hwannnn/wiki/blob/master/apache/httpd.conf/Request_parseParameter.PNG?raw=true)  
![](https://github.com/Hwannnn/wiki/blob/master/apache/httpd.conf/Request_parseBody%ED%99%95%EC%9D%B8.PNG?raw=true)
* 해당 메소드는 요청이 들어온 request의 HTTP Method가 tomcat sever.xml에 지정해놓은 parseBodyMethods에 있는지 확인하는 부분을 찾았고, 이후에 파싱이 진행되는 것 같다.
<br/>

## 본론 2
* 어느 멘토님께서 보시고 이 방법말고도 다른 방법이 있다고 말씀해주셔서 한번 더 구글링을 해봤다.
* 그 결과. HTTP PUT Method에 대해서는 request를 springframework.web.filter.HttpPutFormContentFilter 를 통해 서블릿에 가기전에 필터에서 request.getMethod()가 PUT과 PATCH이고 미디어 타입이 application/x-www-form-urlencode인 경우에 body를 파싱을 하는 것을 볼 수 있었다.  
![](https://github.com/Hwannnn/wiki/blob/master/apache/httpd.conf/HttpPutFormContentFilter.PNG?raw=true)
<br/>

* HttpDeleteFormContentFilter는 없지만, HttpPutFormContentFilter에 DELETE 검사만 추가하여 똑같은 로직을 태워서 커스텀으로 만든 필터는 볼 수 있었다..
<br/>

** 참고 URL
* https://stackoverflow.com/questions/10994049/spring-mvc-using-requestparam-with-requestmethod-delete-on-tomcat-6-0-35  
* https://stackoverflow.com/questions/25375046/passing-data-in-the-body-of-a-delete-request  
* http://rsiunisma.com/lib/apache-tomcat-7.0.42-src/apache-tomcat-7.0.42-src/java/org/apache/catalina/connector  
* https://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/web/filter/HttpPutFormContentFilter.html
