## @ModelAttribute 란...
* 이 어노테이션은 메소드에도 쓸 수 있고 메소드의 파라미터에도 쓸 수 있는데,
* 어디서 쓰이냐에 따라 다른 의미로 동작한다.


## 파라미터 @ModelAttribute String article
* 객체변환의 기술 중 하나로써, 클라이언트가 전송하는 정보와 자바 빈의 프로퍼티가 1:1로 바인딩 된다.
* 또한, 커맨드 오브젝트라고도 불리는데, 그 이유는 클라이언트가 전달하는 파라미터를 1:1로 자바 빈 프로퍼티에 담아내는 방식이 커맨드 패턴 그 자체이기 때문이라고 한다.

### 바인딩 규칙!
* 1:1 바인딩 되기 위해서는 클라이언트가 전달하는 파라미터의 명과 자바 빈의 프로퍼티 명을 맞춰주어야 한다.

### 바인딩 과정!
* 클라이언트에서 전송하는 XXX라는 파라미터와 자바 빈의 setXXX() 메소드를 통해 바인딩 된다.

### 생략가능
* @ModelAttribute를 생략해도 위의 규칙을 지키면 자바 빈의 프로퍼티에 바인딩된다.
* 즉, 생략가능하다.

### 또 다른 역할? 기능?
* model.addAttribute()와 같이 자동으로 뷰에 리턴하는 모델 파라미터로 추가된다.
* 기본적으로 자바 빈 클래스의 이름을 키로 모델이 등록되지만, @ModelAttribute("article") 과 같이 다른 이름을 지정할 수 도 있다.
* 또한, 지정하지 않았을 경우에 param.을 통해서도 접근 가능하다!

### @RequestParam과 차이점
* 클라이언트의 요청 파라미터를 메소드 파라미터와 1:1로 바인딩 받는 것은 RequestParam이고 자바 빈 오브젝트의 프로퍼티에 바인딩받는 것은 ModelAttribute이다.


## 메소드 @ModelAttribute("article") public Article setArticle() {...}
* requestMapping이 일어나기 전에 실행되며, 같은 @ModelAttribute를 파라미터로 쓸 때 커스텀으로 셋팅된 모델을 가져올 수 있다.
* 클래스 내의 다른 컨트롤러 메소드의 모델 파라미터에 자동으로 추가된다.
* 공통적으로 추가되는 모델 파라미터를 따로 정의해놓고 자동으로 추가시키는 것 같다.
<br/>

* 아래 사진을 보면 @ModelAttribute("department") 메소드를 선언하여 어떤 부서정보를 가져온 Department를 셋팅해놓고
* @ModelAttribute("department") 파라미터를 사용하면 커스텀으로 지정한 Department를 가져올 수 있다.
![](https://github.com/Hwannnn/wiki/blob/master/modelAttribute/modelAttribute%EB%A9%94%EC%86%8C%EB%93%9C.PNG?raw=true)