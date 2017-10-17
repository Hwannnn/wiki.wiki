# 읽기 좋은 코드가 좋은 코드다 _ 한빛미디어
<br/>

## Part ONE. 표면적인 수준에서의 개선
### Chapter 2. 이름에 정보 담기
* 변수, 함수 혹은 클래스 등의 이름을 짓는 원리는 항상 같다. **일종의 설명문**으로 간주하는 것이다.
* 이름은 tmp와 같이 모호하면 안되고, 담고있는 정보를 잘 표현할 수 있어야한다.
<br/>

1. 특정한 단어 고르기.
* 무의미한 단어보다는 **매우 구체적이고 화려한 단어**를 선택하기  
* 하지만, 구체적이고 화려한 단어가 꼭 좋은 것은 아니다.
* 같은 의미로 더 일반적인 단어가 보기 좋을 수도 있다!. (explode -> split)  
`send` -> `deliver, dispatch, announce, distribute, route`  
`find` -> `search, extract, locate, recover`  
`start` -> `launch, create, begin, open`  
`make` -> `create, setup, build, generate, compose, add, new`  
<br/>

2. 보편적인 이름 피하기.(혹은 언제 그런 이름을 사용해야하는지 깨닫기)
* tmp, retval, foo 와 같은 이름은 변수를 표현하는데 책임을 회피하는 것과 같다.
* 이런 책임없는 이름보다는 **개체의 값이나 목적을 정확하게 설명하는 이름**을 선택해야 한다.
* 즉, 더 좋은 이름은 변수의 목적이나 담고 있는 값을 설명해주어야 한다.
<br/>

* 하지만! 오히려 보편적인 이름이 필요한 의미를 전달해주는 경우도 있다.  
>if (right < left) {  
nbsp;nbsp;nbsp;nbsp;tmp = right;  
nbsp;nbsp;nbsp;nbsp;right = left;  
nbsp;nbsp;nbsp;nbsp;left = tmp;  
>}


3. 추상적인 이름 대신 구체적인 이름 사용하기.

4. 접두사 혹은 접미사로 이름에 추가적인 정보 덧붙이기.

5. 이름이 얼마나 길어져도 좋은지 결정하기.

6. 추가적인 정보를 담을수 있게 이름 구성하기.







### Chapter 3. 오해할 수 없는 이름들
### Chapter 4. 미학
### Chapter 5. 주석에 담아야 하는 대상
### Chapter 6. 명확하고 간결한 주석 달기
<br/> 
