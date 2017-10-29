## ODERE BY는 열 형태에 따라 정렬 계산 방식이 다르다.
* 수치나 날짜형은 숫자의 크기로 대소관계를 계산
* 문자열형은 사전식 순서로 대소관계를 계산
<br/>

### 문자열형 열에 숫자형 값들이 있고 ORDER BY할 때 사전식 순서로 정렬되니 주의
* 다음과 같은 테이블이 있다.  
![](https://github.com/Hwannnn/wiki/blob/master/mysql/orderby/dictorder%EC%9B%90%EB%B3%B8.PNG?raw=true)  
<br/>

* 순서대로 char - varchar - int 타입의 열로 정렬해본 결과이다.  
![](https://github.com/Hwannnn/wiki/blob/master/mysql/orderby/dictorderchar.PNG?raw=true)  
![](https://github.com/Hwannnn/wiki/blob/master/mysql/orderby/dictordervarchar.PNG?raw=true)  
![](https://github.com/Hwannnn/wiki/blob/master/mysql/orderby/dictorderint.PNG?raw=true)
