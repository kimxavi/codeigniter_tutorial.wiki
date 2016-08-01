CodeIgniter 는 Model-View-Controller (MVC) 개발 패턴을 기반으로 한다. MVC는 어플리케이션 로직과 표현을 나누는 소프트웨어 접근이다. 실제로, 프레젠테이션은 PHP 스크립트에서 분리되어 있기 때문에 최소한의 스크립트를 포함하는 웹 페이지를 가능하게 합니다.

![](http://www.tutorialspoint.com/codeigniter/images/mvc_framework.jpg)

* Model : 데이터 구조를 나타낸다. 전형적으로 모델 클래스들은 데이터베이스의 정보를 가져오고, 삽입하고 업데이트하는 것을 돕는 기능들을 포함합니다.
* View : 유저에게 전달되는 정보이다. 뷰는 보통 웹페이지이다. 그러나 CodeIgniter에서 뷰는 헤더나 footer와 같은 페이지 fragment  일 수 있습니다. 이 것은 또한 RSS 페이지거나 다른 유형의 페이지 일 수 있습니다.
* Controller : 모델, 뷰,HTTP 요청을 처리하고 웹 페이지를 만드는 다른 자원들의 사이에 중재자 역할로써 돕습니다.
