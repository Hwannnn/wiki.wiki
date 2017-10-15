## httpd.conf 파일 설정 [feat. http://webdir.tistory.com/178]
### ServerTokens {Prod, Major, Minor, Min, OS, Full}
* 아파치의 HTTP로서 응답할 헤드를 설정하는 속성이다.
* 이 속성에 의해 운영체제의 OS 타입이나 컴파일 된 모듈들의 정보들이 노출 될 수 있기에 최소한의 정보만을 제공하도록 prod로 설정하는 것이 좋다.
![](https://github.com/Hwannnn/wiki/blob/master/apache/httpd.conf/%EC%95%84%ED%8C%8C%EC%B9%98ServerTokens%EC%86%8D%EC%84%B1.PNG?raw=true)

### ServerRoot
* 아파치의 홈 디렉토리를 지정하는 속성이며 절대경로로 지정한다.
&nbsp;&nbsp;
* 이후에 나오는 대부분의 경로들은 이 경로를 상대경로로 지정된다.

### PidFile
* 서버가 시동할 때 자신의 프로세스 고유 번호(PID)를 기록할 파일 위치를 지정하는 속성이다.

### Timeout
* 클라이언트와 서버의 연결 이후에 아무런 통신이 발생하고있지 않을 때, 연결을 끊을 시간을 초단위로 설정하는 속성이다,

### KeepAlive
