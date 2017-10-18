# @ModelAttribute 란...
* 이 어노테이션은 반환된 특정 객체를 model에 추가하도록 스프링이 지시하며, 메소드에도 쓸 수 있고 메소드의 파라미터에도 쓸 수 있다.
* RequestMapping 어노테이션이 있는 클래스에서 지원되며, 동작 또한 RequestMapping 보다 먼저 일어난다.
<br/>

## 파라미터 @ModelAttribute Article article
* 메소드의 파라미터에 붙은 @ModelAttribute는 해당 파라미터를 model에 추가해 뷰로 반환한다.
* 즉, model.addAttribute()와 같이 자동으로 뷰에 리턴하는 모델 파라미터로 추가된다.
<br/>

* 기본적으로 해당 파라미터 객체의 이름을 키로 모델이 등록되지만, @ModelAttribute("article") 과 같이 키를 다른 이름을 지정할 수 도 있다.
* 또한, 지정하지 않았을 경우에 param.을 통해서도 접근 가능하다!
<br/>

* 어떤 리스트 검색 조회시, 검색 정보들을 그대로 다시 뷰로 반환할 때 사용하면 유용하다.
<br/>

## 메소드 @ModelAttribute("article") public Article setArticle() {...}
* requestMapping이 일어나기 전에 실행되며, 커스텀으로 셋팅된 모델을 가져올 수 있다.
* 클래스 내의 다른 컨트롤러 메소드의 모델 파라미터에 자동으로 추가된다.
* 공통적으로 추가되는 모델 파라미터를 따로 정의해놓고 자동으로 추가시키는 것 같다.
<br/>

* 아래 사진을 보면 @ModelAttribute("article") 메소드를 선언하여 no 정보를 통해 게시글 정보를 가져와서 article 객체을 반환하도록 셋팅해놓고,
* 다른 메소드에서 커스텀 해놓은 ModelAttribute("article") Article article 객체를 사용할 수 있다.
![](https://github.com/Hwannnn/wiki/blob/master/modelAttribute/modelAttribute%EB%A9%94%EC%86%8C%EB%93%9C.PNG?raw=true)

## 객체 바인딩
* 또한, 이 어노테이션은 객체변환의 기술 중 하나로써, 클라이언트가 전송하는 정보와 자바 빈의 프로퍼티가 1:1로 바인딩 된다.
* 커맨드 오브젝트라고도 불리는데, 그 이유는 클라이언트가 전달하는 파라미터를 1:1로 자바 빈 프로퍼티에 담아내는 방식이 커맨드 패턴 그 자체이기 때문이라고 한다.

### 바인딩
* 1:1 바인딩 되기 위해서는 클라이언트가 전달하는 파라미터의 명과 자바 빈의 프로퍼티 명을 맞춰주어야 한다.
* 클라이언트에서 전송하는 XXX라는 파라미터와 자바 빈의 setXXX() 메소드를 통해 바인딩 된다.
<br/>

* @ModelAttribute를 생략해도 위의 규칙을 지키면 자바 빈의 프로퍼티에 바인딩된다.

### @RequestParam과 차이점
* 클라이언트의 요청 파라미터를 메소드 파라미터와 1:1로 바인딩 받는 것은 RequestParam이고 자바 빈 오브젝트의 프로퍼티에 바인딩받는 것은 ModelAttribute이다.
<br/>