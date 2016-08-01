# Controllers
컨트롤러는 간단한 클래스 파일입니다. 이름이 암시 하듯이, URI에 의해 전체의 애플리케이션을 제어한다.
## Creating a Controller
첫 번째로, application/controllers 폴더에 간다. 거기서 index.html 와 Welcome.php 두 개의 파일을 찾을 수 있을 것이다. 그 파일들은 CodeIgniter에 딸려있다.

같은 경로에 Test.php라는 새로운 파일을 만들자. 
```
<?php 
   class Test extends CI_Controller {
  
      public function index() { 
         echo "Hello World!"; 
      } 
   } 
?>
```
Test 클래스는 CI_Controller라 불리는 내장된 클래스를 상속받는다. 이 클래스는 자신의 Controller 클래스를 만들고 싶을 때마다 상속되어진다.

## Calling a Controller
위의 컨트롤러는 아래와 같이 URI 에 의해 호출되어진다.
```
http://www.your-domain.com/index.php/test
```
위의 URI index.php뒤에 단어 test에 주의하자. 이 것은 컨트롤러의 클래스를 명시한다. Test 컨트롤러의 이름을 받음으로써 index.php 뒤에 test를 적을 수 있다. 클래스 이름은 대문자로 시작하지만 URI를 통해서 컨트롤러를 호출할 때엔 소문자로 적는다. 컨트롤러를 호출하는 일반적인 문법은 아래와 같다.
```
http://www.your-domain.com/index.php/controller/method-name
```
## Creating & Calling Constructor Method
위의 메소드를 수정해서 다른 hello 라는 메소드를 만들어보자.
```
<?php 
   class Test extends CI_Controller {  
	
      public function index() { 
         echo "This is default function."; 
      } 
  
      public function hello() { 
         echo "This is hello function."; 
      } 
   } 
?>
```
위의 컨트롤러를 세가지 방법으로 실행할 수 있다.
```
http://www.your-domain.com/index.php/test
http://www.your-domain.com/index.php/test/index
http://www.your-domain.com/index.php/test/hello
```
첫 번째 URI를 브라우저로 방문한 후에 아래의 그림과 같은 출력을 얻을 수 있다. 보이는 것 처럼 URI에 메소드 이름을 전달하지 않았지만 index 메소드의 출력을 얻을 수 있다. URI에 단지 컨트롤러의 이름만을 사용했다. 이러한 상황에서 CodeIgniter는 기본 메소드인 index를 호출한다.

![](http://www.tutorialspoint.com/codeigniter/images/index_output.jpg)
