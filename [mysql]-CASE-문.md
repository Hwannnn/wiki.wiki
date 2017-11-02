## CASE문
* 특정한 값을 특정한 표현으로 나타낼 때 사용할 수 있고 SELECT 구나 WHERE 구, ORDER BY 구 등 어디서나 사용 가능하다.
* 예전에 NULL인 경우는 따로 0으로 조회하고 싶었던 적이 있었는데, CASE문을 생각하지 못했다.
<br/>

### CASE문은 종류?
1. 첫 번째는 CASE WHEN [조건식] THEN [식] 처럼, 조건식을 지정하여 표현하는 검색 CASE문과
2. 두 번째는 CASE [식1] WHEN [식2] THEN [식3] 처럼, 식1이 식2면 식3 아니면 다음 WHEN .. 으로 표현하는 단순 CASE문이 있다.  
![](https://github.com/Hwannnn/wiki/blob/master/mysql/case/sqlcasetype.PNG?raw=true)
<br/>

### 단순 CASE문 NULL 지정
* 단순 CASE문이 CASE [식1] WHEN [식2] THEN [식3] 의 형태로 쿼리작성을 한다고 했는데,
* 식2에 NULL을 넣고, 식1이 NULL이면 식3. 은 문법적으로 오류가 나지 않지만 정상처리는 되지않는다.
* 그 이유는 식1이 식2(NULL)인지 비교하는 과정에서 식2 = NULL의 연산을 거치게 되는데 NULL은 IS NULL로 연산해야한다.
* 따라서, 정상처리가 되지 않고 다음 WHEN이나 ELSE로 넘어가게된다.
<br/>

* 특별히 NULL에 대한 대응을 적고자 하면 검색 CASE문으로 WHEN에 조건식을 IS NULL 조건식을 사용하면 된다.

### NULL처리
* 처음에 말한거 처럼 특별히 NULL일 경우에 어떤 다른 값을 반환하고 싶으면 CASE문을 사용되도 되지만, 더 편한 함수도 있다.
* 데이터베이스 제품에 따라, 오라클은 NVL 함수가 있고 MYSQL은 ISNULL 함수가 있다.
* 그러나 표준 SQL에 COALESCE 함수가 규정되어 있다.

### CASE문 주의사항
* WHEN THEN 을 지정하고 ELSE를 지정하지 않으면, 디폴트로 ELSE NULL이 되어 NULL 값이 반환된다.
* 즉, CASE문의 지정해놓은 WHEN에 대응되지 못하면 NULL이 반환되므로, ELSE 까지 지정해 놓는 편이 낫다.
<br/>

* CASE문의 중첩해서 사용해야 한다면, 3depth 이상 으로 하지말아야 한다.
* 성능상 문제가 된다고 한다

### * 그리고. 오라클은 CASE와 같은 DECODE 함수가 있다.