## httpd.conf 파일 설정 [feat. http://webdir.tistory.com/178]
### ServerTokens {Prod, Major, Minor, Min, OS, Full}
* 아파치의 HTTP로서 응답할 헤드를 설정하는 속성이다.
* 이 속성에 의해 운영체제의 OS 타입이나 컴파일 된 모듈들의 정보들이 노출 될 수 있기에 최소한의 정보만을 제공하도록 prod로 설정하는 것이 좋다.
![](https://github.com/Hwannnn/wiki/blob/master/apache/httpd.conf/%EC%95%84%ED%8C%8C%EC%B9%98ServerTokens%EC%86%8D%EC%84%B1.PNG?raw=true)

### ServerRoot
* 아파치의 홈 디렉토리를 지정하는 속성이며 절대경로로 지정한다.
* 이후에 나오는 대부분의 경로들은 이 경로를 상대경로로 지정된다.

### PidFile
* 서버가 시동할 때 자신의 프로세스 고유 번호(PID)를 기록할 파일 위치를 지정하는 속성이다.

### Timeout
* 클라이언트와 서버의 연결 이후에 아무런 통신이 발생하고있지 않을 때, 연결을 끊을 시간을 초단위로 설정하는 속성이다.

### KeepAlive {On, Off}
* 하나의 클라이언트의 지속적인 요청 작업을 하나의 아파치 프로세스가 계속 처리하도록 허용할 것인가 아닌가에 대한 여부를 설정하는 속성이다.

### MaxKeepAliveRequests
* KeepAlive의 속성 값이 On일 경우 유효한 속성이다.
* 하나의 프로세스가 하나의 클라이언트의 요청을 계속 처리할 횟수를 지정한다.
* 하나의 프로세스가 지속적으로 요청을 처리하다 보면 메모리 효율이 저하되고, 이런 일이 쌓이면 시스템 전체 성능이 떨어지게 되기 때문이다.

### KeepAliveTimeout 
* KeepAlive의 속성 값이 On일 경우 유효한 속성이다.
* 하나의 클라이언트의 요청을 처리하는 하나의 아파치 프로세스와의 연결 이후에 아무런 통신이 발생하고 있지 않을 때, 연결을 끊을 시간을 초단위로 설정하는 속성이다.
<br/>

* 이 속성은 KeepAlive 프로세스와 연결을 끊기 위한 Timeout, 위에서 언급한 Timeout은 서버와 연경을 끊기 위한 Timeout

### Listen
* 시스템의 기본값 이외에 다른 IP 주소와 포트에 대해서도 연결할 수 있도록 해준다.
* 주로 가상 호스트 부분에서 기본 80번 이외에 다른 포트를 이용하여 설정하고자 할 때 필요하다.
* (가상호스트 설정파일에서 NameVirtualHost 속성에 똑같은 포트를 주고 <VirtualHost>...</VirtualHost> 설정을 해준다.)

### Include
* 다른 설정파일들을 불러오기 위한 속성으로, 파일 위치를 지정하는 속성이다.

### ExtendedStatus {On, Off}
* 아파치의 상태를 모니터링 할 때, 자세한 상태정보기능을 제공할지를 지정하는 속성이다.

###


