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
