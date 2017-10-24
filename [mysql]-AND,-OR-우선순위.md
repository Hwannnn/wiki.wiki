## AND 연산자와 OR 연산자의 우선순위

### `SELECT * FROM ex` 의 결과
![](https://github.com/Hwannnn/wiki/blob/master/sql_and_or/sqlEX.PNG?raw=true)
<br/>

### [문제1]a가 1이나 2이고 b도 1이나 2인 경우를 조회할 시,
### `SELECT * FROM ex WHERE a=1 OR a=2 AND b=1 OR b=2`의 기대했던 결과
![](https://github.com/Hwannnn/wiki/blob/master/sql_and_or/sqlEX2.PNG?raw=true)
<br/>

### 실제 결과
![](https://github.com/Hwannnn/wiki/blob/master/sql_and_or/sqlEX3.PNG?raw=true)
<br/>

### AND가 OR보다 우선순위가 높으므로 나타난 결과
### 실제로는 `SELECT * FROM ex WHERE a=1 OR (a=2 AND b=1) OR b=2`과 같이 실행된 것.
<br/>

### 그러니 `SELECT * FROM ex WHERE (a=1 OR a=2) AND (b=1 OR b=2)`처럼 문제의 목적?에 맞게 괄호를 잘 적으면 기대했던 결과를 조회할 수 있다. 