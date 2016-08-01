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

두 번째 URI를 브라우저를 통해 방문해보면, 위 그림에 보여지는 것과 같은 출력을 얻을 수 있다. 여기서 URI에 메소드의 이름을 컨트롤러의 이름 뒤에 전달했다. 메소드의 이름이 index인 것으로 동일한 출력을 얻을 수 있다.

세 번째 URI를 보면, 아래 그림과 같은 결과를 얻을 수 있다. 보이듯 hello를 컨트롤러 test 뒤에 메소드 이름으로 전달했기 때문에 hello 메소드의 출력을 얻을 수 있다.

![](http://www.tutorialspoint.com/codeigniter/images/hello_output.jpg)

기억할 점.

* 컨트롤러 클래스 이름은 대문자로 시작해야 한다.
* 컨트롤러는 소문자로 호출되어야 한다.
* 부모 클래스의 메소드와 같은 이름을 쓰면 안된다. 부모 클래스의 함수를 대체한다.

## Views
이 것은 컨트롤러에 의해 호출되어지는 복잡하거나 간단한 웹페이지가 될 수 있다. 웹페이지는 header, footer, sidebar 기타 등등을 포함한다. 뷰는 직접적으로 호출할 수 없다. 간단한 뷰를 생성해보자. application/views 폴더 밑에 test.php 파일을 생성ㅎ자ㅏ. 그리고 아래의 코드를 넣어보자.
```
<!DOCTYPE html> 
<html lang = "en"> 
   <head> 
      <meta charset = "utf-8"> 
      <title>CodeIgniter View Example</title> 
   </head>
	
   <body> 
      CodeIgniter View Example 
   </body>
</html>
```
application/controllers/test.php 의 코드를 아래와 같이 바꿔보자.
## Loading the View
뷰는 아래의 문법에 의해 불려질 수 있다. 
```
$this->load->view('name');
```
name 이 랜더링될 뷰 파일이다. 몇몇의 디렉토리에 뷰 파일을 저장할 계획이라면 아래의 문법을 사용하면 된다.
```
$this->load->view('directory-name/name');
```
.php보다 다른 것이 사용되지 않았다면 php 확장자를 명시하지 않아도 된다. 
index() 메소드는  view() 메소드를 호출하고 application/views/test.php 아래에 test.php에 html 코딩을 저장해 놓았기 때문에 test를 인자로 전달한다.
```
<?php 
   class Test extends CI_Controller { 
	
      public function index() { 
         $this->load->view('test'); 
      } 
   } 
?>
```
![](http://www.tutorialspoint.com/codeigniter/images/test_output.jpg)

아래 flowchart는 어떻게 모든 것이 작동하는지를 설명한다.

![](http://www.tutorialspoint.com/codeigniter/images/flow_charts.jpg)

1. 위 URI는 먼저 CodeIgniter 폴더에 index.php 파일을 호출한다.
2. index.php 파일은 application/controllers/Test.php 클래스를 호출한다. 메소드 이름은 URI에 전달되지 않았기 때문에 기본 index() 메소드가 간접적으로 호출되어진다.
3. $this->load->view('test') 는 applications/views/test.php 뷰 파일을 렌더링하고 출력한다.

## Models
모델 클래스들은 데이터베이스의 정보들과 함께 작동하도록 디자인되어졌다. 예를 들어, CodeIgniter 를 사용해서 유저들을 어플리케이션에서 관리하면 유저의 데이터를 삽입,삭제,갱신,검색하는 모델 클래스를 가져야 한다. 
## Creating Model Class
모델 클래스들은 application/models 디렉토리에 저장되어진다. 아래 코드는 어떻게 모델 클래스를 만드는지 보여준다.
```
<?php 
   Class Model_name extends CI_Model { 
	
      Public function __construct() { 
         parent::__construct(); 
      } 
   } 
?> 
```
Model_name 은 모델 클래스의 이름이다. 각각의 모델 클래스는 CodeIgniter의 CI_Model 클래스를 상속받아야 한다. 모델 클래스의 첫 번째 문자는 대문자여야 한다. 아래는 유저의 모델 클래스이다.
```
<?php 
   Class User_model extends CI_Model {
	
      Public function __construct() { 
         parent::__construct(); 
      } 
		
   } 
?>
```

위 모델 클래스는 User_model.php로 저장되야 한다. 클래스 이름과 파일 이름은 반드시 같아야 한다.

### Loading Model
모델은 컨트롤러에서 호출될 수 있다. 아래 코드는 어떠한 모델을 불러들이는데 쓸 수 잇다.
```
$this->load->model('model_name');
```
model_name 에 불러들일 모델의 이름을 넣어준다. 모델이 불러진 다음에 간단하게 이것의 메소드를 호출한다.
```
$this->model_name->method();
```
## Auto-loading Models
어플리케이션 도처에 몇몇의 모델 클래스들을 원하는 상황이 있을 수 있다. 이러한 상황에서 만약 autoload를 사용한다면 더 좋다.
```
/*
| ---------------------------------------------------------------
|  Auto-Load Models
| ---------------------------------------------------------------
| Prototype:
|
|   $autoload['model'] = array('first_model', 'second_model');
|
| You can also supply an alternative model name to be assigned
| in the controller:
|  
|   $autoload['model'] = array('first_model' => 'first');
*/
$autoload['model'] = array();
```
위 보여지는 것 처럼, 시스템이 초기화 할 때 자동으로 불러들여질 모델의 이름을 배열에 전달한다. 그리고 어플리케이션 도처에서 접근 된다.

## Helpers
이름에서 보여지듯 이는 시스템의 빌드를 돕는다. 다른 기능들을 돕기 위해 작은 함수들로 나누어진다. 아래 테이블에 놓인 많은 헬퍼들이 CodeIgniter에서 사용할 수 있다. 자신의 헬퍼들을 생성할 수 있다. 헬퍼들은 전형적으로 system/helpers나 application/helpers 디렉토리에 저장된다. 커스텀 헬퍼는 application/helpers 디렉토리에 저장되고 시스템 헬퍼는 system/helpers 디렉토리에 저장된다. CodeIgniter 는 우선 application/helpers 디렉토리를 보고 존재하지 않으면 대신에 system/helpers/ 디렉토리를 찾아본다. 각각의 헬퍼는 사용하기 전에 로드되어야 한다.
* Array Helper : 배열의 자동을 돕는 함수들을 포함한다.
* CAPTCHA Helper : CAPTCHA 이미지를 생성하는 것을 돕는 함수들을 포함한다.
* Cookie Helper : 쿠키 관련 일을 돕는다.
* Date Helper : 날짜 관련 일을 돕는다.
* Directory Helper : 디렉토리 관련 일을 돕는다.
* Download Helper : 데스크톱에 데이터를 다운로드 할 수 있게한다.
* Email Helper : 이메일의 작동을 돕는 함수를 제공한다. 좀 더 탄탄한 이메일 솔루션을 위해 CodeIgniter의 email 클래스를 보자.
* File Helper : 파일 관련.
* HTML Helper : HTML 관련.
* Inflector Helper : 단어를 복수형, 단수형, 낙타형 등등으로 바꾸는 것을 허락한다.
* Language Helper : 언어 관련
* Number Helper : 숫자 데이터 관련
* Path Helper : 서버 상의 파일 경로 관련 일을 가능하게 한다.
* Security Helper : 보안 관련
* Smiley Helper : 이모티콘 관련.
* String Helper : 문자열 관련
* Text Helper : 텍스트 관련.
* Typography Helper : 텍스트의 형태 관련
* URL Helper : URL 관련.
* XML Helper : XML 데이터 관련.

## Loading a Helper
헬퍼는 아래 보여지는 것 같이 로드되어진다.
```
$this->load->helper('name');
```
'name'는 헬퍼의 이름이다.  예를 들어 URL 헬퍼를 로드하도록 하면
```
$this->load->helper('url');
```
# Routing
CodeIgniter는 쉽게 re-route URL 할수 있는 유저 친화적인 URI 라우팅 시스템을 가진다. 전형적으로 URL과 이에 부합하는 컨트롤러 클래스/메소드는 one-to-one 의 관계이다. URI의 부분은 일반적으로 아래 패턴이다.
```
your-domain.com/class/method/id/
```
1. 첫 번째 부분은 불러야할 컨트롤러 클래스를 나타낸다.
2. 두 번째 부분은 클래스 호출될 함수, 메소드를 나타낸다.
3. 세 번째와 다른 추가되는 부분은 컨트롤러에 전달할 ID와 변수들을 나타낸다.

기본 라우팅 메카니즘을 바꾸고 싶다면 CodeIgniter는 자신만의 라우팅 룰을 설정할 수 있는 기능을 제공한다.

## Customize Routing Rules
그 것 모두를 다룰 수 있는 특정 파일이 있다. 파일은 application/config/routes.php에 위치한다. 라우팅 룰을 커스터마이징 할 수 있는 $route 라는 배열을 찾을 수 있을 것이다. $route의 key는 무엇을 라우트하고 값을 어디에 라우팅할지를 결정한다. 세가지 예약된 라우트가 있다.

1. $route['default_controller'] : 만약 URI가 데이터를 포함하지 않는다면 사람들이 root URL을 불러들이는 상황일 것이다. 이 라우트는 로드되어야하는 컨트롤러 클래스를 나타낸다. 기본 라우트를 가지는 것이 좋다. 그렇지 않으면 404 페이지가 나타날 것이다. 웹사이트의 home을 설정하면 기본적으로 로드될 것이다.
2. $route['404_override'] : 만약 요청 컨트롤러가 찾아지지 않을 때 로드해야할 클래스를 나타낸다. 기본 404 에러페이지를 덮어쓸 것이다. show_404() 함수에 영향을 끼치진 않았지만, 기본적인 application/views/errors/error_404.php에 있는 error_404.php 이 로딩될 것이다.
3. $route['translate_uri_dashes'] : 이 옵션은 자동적으로 -를 _로 컨트롤러와 메소드 URI 부분에서 대체한다. 만약 그렇게 하면 추가적인 라우트 엔트리를 저장한다. 이 것은 필수적이다. 왜냐하면 -는 유효한 클래스나 메소드 이름의 문자가 아니고 이것을 쓰면 심각한 에러를 유발할 수 있기 때문이다.

라우트는 wildcards나 regular expressions를 씀으로써 커스터마이징 될 수 있다. 그러나 그러한 라우팅 룰은 예약된 룰 다음에 와야 한다는 것을 염두에 두어야 한다.

## Wildcards
두개의 wildcard 문자들을 사용할 수 있다.
* (:num) : 숫자로만 구성된 세그먼트와 일치합니다.
* (:any) : 모든 문자와 일치합니다.
### 예시
```
$route['product/:num']='catalog/product_lookup';
```
라우팅 설정에서 배열의 키는 호출될 URI 를 나타내며, 배열의 값은 매핑될 도착지(실제로 사용자에게 보여질 URI)를 나타냅니다.

위 예제에서 요청되는 URL 의 첫번째 새그먼트가 "product"이고 두번째 새그먼트가 숫자 가 됩니다. 이런 URL 요청이 들어오면 자동으로 catalog 클래스의 product_lookup 함수가 호출됩니다.

## Regular Expressions
와일드카드 처럼 정규 표현식을 $rout 배열 key 부분에 쓸 수 있다. 만약 어떠한 URI가 정규표현식에 부합하면, 이것은 $route 배열에 세팅된 값에 라우트되어질 것이다.
### 예시
```
$route['products/([a-z]+)/(\d+)']='$1/id_$2';
```
위 예제에서는, products/shirts/123 같은 경로가 shirts 컨트롤러의 id_123 함수로 매핑될 것입니다.
또한,와일드 카드 및 정규표현식경로를 섞어 쓸수있습니다.