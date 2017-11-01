### 문자열도 전부 수치다.
* 컴퓨터에 저장되는 문자열 데이터는 결국 수치로 저장된다.
* SQL도 역시 문자열 데이터를 수치로 저장하는데, 인코딩 방식에 따라 저장공간의 크기가 달라진다.
* 즉, 문자열을 수치화하는 과정(인코딩 과정)에 따라 저장공간의 크기가 달라진다.
<br/>

* UTF-8은 아스키 문자는 1바이트 한글은 3바이트를 가지고, euc-kr은 아스키문자는 바이트, 한글은 2바이트의 저장공간을 가진다.
* 테스트.
* `select char_ex, char_length(char_ex), octet_length(char_ex) from utf8_table;`
![](https://github.com/Hwannnn/wiki/blob/master/mysql/character/utf8char.PNG?raw=true)
* `select char_ex, char_length(char_ex), octet_length(char_ex) from euckr_table;`
![](https://github.com/Hwannnn/wiki/blob/master/mysql/character/euckrchar.PNG?raw=true)
<br/>

### 테스트 하면서 알게된 점
* 처음에 create table를 이용해 테이블을 만들면 utf8이 디폴트여서 euckr로 바꾸고 테스트를 진행했는데, 한글 1자에 3바이트로 저장되었다. 
* utf8로 생성한 후에 euckr로 바꾸면 적용이안되는건가 해서, 인코딩을 변경한후 다른 컬럼을 추가해서 시도해보니 


### 추가
* table을 정의할때 varchar(60)처럼 (n)으로 열 타입의 크기를 정하는데, mysql 4.1 이전에는 n이 바이트였다면, 4.1 이후부터는 문자 수다.
* 즉 varcher(60)이면 아스키 문자든 한글이든 60자만큼 입력가능하다는 의미이다.
* charater_length(char_length)는 문자수를 계산하는 연산이지만, octet_length는 바이트 수를 계산하는 연산 이므로 인코딩방식을 주의하여 사용해야합니다.
