### ORDER BY를 할 때, 같은 값에 대한 행의 순서는 일정하지 않다.
* 다음과 같은 테이블이 있다고 하자.  
![](https://github.com/Hwannnn/wiki/blob/master/mysql/orderby/%EC%9B%90%EB%B3%B8.PNG?raw=true)
<br/>

* `select * from category order by main_no ASC` 쿼리를 실행해보자.  
![](https://github.com/Hwannnn/wiki/blob/master/mysql/orderby/%EC%A0%95%EB%A0%AC%ED%9B%84.PNG?raw=true)
<br/>

* 같은 main_no의 행들의 순서가 일정하지 않다는 것을 볼 수 있다. 는 개뿔. 여러번 실행해도 삽입한 순서대로 조회된다.
* 뭐지 순서가 일정하지 않다는 부분이 랜덤하게 조회되는 줄 알았더니...
* row에 대한 index나 pk에 대해 정렬된다고 한다.. 무조건 삽입되는 순서가 아니다
<br/>

### ORDER BY 디폴트 값은 ASC
* 보통 main_no에 대해 sub_no도 오름차순 정렬된 결과를 얻고자 할 때, 다음과 같이 쿼리를 작성했었다.
* `SELECT main_no, sub_no, FROM category ORDER BY main_no, sub_no`
* 그 이유는 ASC가 디폴트 값이라고 생각했기 때문이었다.
* 그런데, 이 디폴트 값이란 것이 데이터베이스 제품에 따라 DESC가 될 수도 있다고 한다.
<br/>

* **즉, 데이터베이스 제품마다 다르기 때문에, 디폴트 값이더라도 명시적으로 적어주는 습관을 가져야 할 거같다.**
<br/>

### NULL 정렬
* 상식적으로 정렬을 하기위해 대소비교를 해야한다. 그런데 NULL이란게 데이터가 들어있지 않은 특별한 값이라 대소비교를 할 수가 없다.
* 그래서 NULL의 대소비교 방법은 그냥 가장 크다, 가장 작다 라는 값으로 취급되어 가장 먼저 정렬되거나 제일 뒤에 정렬된다.
* 가장 큰 값으로 취급되는지, 가장 작은 값으로 취급되는지는 데이터베이스 제품에 따라 다르다고 한다.
* MySQL은 NULL을 가장 작은 값으로 취급하여 ASC에는 가장 먼저, DESC에는 제일 뒤에 정렬된다.
<br/>

* 추가적으로, NULL에 대한 대소비교 방법은 표준 SQL에도 규정되어 있지 않아 데이터베이스 제품에 따라 그 기준이 다르다고 한다.
<br/>

### 추가
* mySQL 기준으로 NULL을 가장 작은 값으로 취급한다면, 위의 예시에 NULL 행을 추가하고 한번 다음과 같은 쿼리를 실행해봤다.
* `SELECT main_no FROM category WHERE main_no < 0`
* 가장 작은 값으로 취급된다면 NULL < 0 이므로 조회가 될까 했는데 안되었다.ㅎㅎ 그냥 특이한 자료형인가보다.
<br/>

* WHERE에서 NULL 값을 검색할 때, = 연산자는 검색할 수 없고 IS NULL을 이용해야 한다.
<br/>





