### LIMIT 최대 행 수
* LIMIT의 기능은 조회된 결과의 행의 수를 제한하는 것이다.
* 행의 수는 최대 행의 수를 의미한다.
* 만약 10개의 행이 들어있는 테이블이 있다고 치자.
* LIMIT 5을 치면 최대 5개의 행이 반환되고, LIMIT 10을 치면 10개를 반환할 것이다.
* LIMIT 20을 치게 되면, 최대 20개라는 의미이므로, 10개 밖에 없으면 10개만 반환한다.
<br/>

* 그냥 20을 쳐도 10개밖에 없으면 10개만 나오겠지 했지만, 최대 행 수를 의미하는 지는 몰랐다
<br/>

### LIMIT -> WHERE
* LIMIT을 WHERE을 이용해서도 동일한 결과를 보일 수 있지만, 내부적인 처리는 전혀 다르다.
* LIMIT은 WHERE로 다 검색하고 ORDER BY로 정렬한 뒤에 최종적으로 처리된다.
* 다음은 한번 해본건데,
* 전체 행의 수가 10009에서 LIMIT 5000을 타는 경우 COUNT(*)가 10009가 나왔고, WHERE <= 5000을 타는 경우 COUNT(*)가 5009가 나왔다.  
![](https://github.com/Hwannnn/wiki/blob/master/mysql/limit/limit%20%EC%BF%BC%EB%A6%AC.PNG?raw=true)  
![](https://github.com/Hwannnn/wiki/blob/master/mysql/limit/%EC%9B%90%EB%B3%B8limit_.PNG?raw=true)
![](https://github.com/Hwannnn/wiki/blob/master/mysql/limit/limitlimit_.PNG?raw=true)
![](https://github.com/Hwannnn/wiki/blob/master/mysql/limit/wherelimit.PNG?raw=true)

### LIMIT 오프셋
* 보통 오프셋을 주기 위해 LIMIT a, b 이렇게 사용했다.
* a+1 위치에서 b개를 가져와라.
<br/>

* LIMIT a OFFSET b 여기서 OFFSET이 생략된 건 줄 알았다.
* 책을 보니 b + 1위치에서 a개를 가져오는 것이였다..ㅎㅎ