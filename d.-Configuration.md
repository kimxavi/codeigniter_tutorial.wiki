사이트의 세팅을 한 후에, 다음 해야할 일은 사이트를 설정하는 것이다. application/config 폴더는 사이트의 기본적인 설정을 세팅하는 파일의 그룹을 포함한다.

### Configuring Base URL
사이트의 기본 URL은 application/config/config.php 파일에서 설정되어진다. 이는 CodeIgniter 의 root URL 이다. 전형적으로, 끝부분에 슬래쉬(/)가 있는 이것이 베이스 URL이 될 것이다.
```
http://example.com/
```
만약 이것이 세팅되지 않았다면 CodeIgniter 는 프로토콜, 도메인, 설치된 경로를 예측을 시도할 것이다. 그러나, 이것을 항상 명시적으로 설정해야한다. 그리고 절대 자동추측에 의존하면 안된다. $config 배열의 base_url 키를 이용해서 기본 URL을 설정할 수 있다.
```
$config['base_url'] = 'http://your-domain.com';
```
### Database Configuration
사이트의 데이터베이스는 application/database.php 파일에서 설정할 수 있다. 종종 다른 개발과 생산 환경에서 데이터베이스의 세팅이 필요하다. CodeIgniter 제공하는 다차원 배열로 다른 환경의 데이터베이스를 셋업할 수 있다. 아래처럼 설정 세팅은 배열로 저장된다.
```
$db['default'] = array( 
   'dsn'   => '', 
   'hostname' => 'localhost', 
   'username' => 'root', 
   'password' => '', 
   'database' => 'database_name', 
   'dbdriver' => 'mysqli', 
   'dbprefix' => '', 
   'pconnect' => TRUE, 
   'db_debug' => TRUE, 
   'cache_on' => FALSE, 
   'cachedir' => '', 
   'char_set' => 'utf8', 
   'dbcollat' => 'utf8_general_ci',
   'swap_pre' => '', 
   'encrypt' => FALSE, 
   'compress' => FALSE, 
   'stricton' => FALSE, 
   'failover' => array() 
);
```
당신은 호스트 이름, 사용자 이름, 암호, 데이터베이스, DB 드라이버를 제외하고 기본값으로 몇 가지 옵션을 남길 수 있습니다.
* hostname : localhost 나 IP 주소 , 데이터베이스의 위치를 명시
* username : 데이터베이스 유저 이름
* password : 테이터베이스 패스워드
* database : 데이터베이스 이름
* dbdriver : 사용하는 데이터베이스 유형, MySQl,Postgre SQL, ODBC, MS SQL 등등
$db 배열의 키를 변경함으로써 아래와 같이 데이터베이스 설정을 세팅할 수 있다. 다른 데이터베이스 환경을 가지면서 테스트 환경용 데이터베이스를 위해 키를 test로 세팅했다.
```
$db['test'] = array( 
   'dsn'   => '', 
   'hostname' => 'localhost', 
   'username' => 'root', 
   'password' => '', 
   'database' => 'database_name', 
   'dbdriver' => 'mysqli', 
   'dbprefix' => '', 
   'pconnect' => TRUE, 
   'db_debug' => TRUE, 
   'cache_on' => FALSE, 
   'cachedir' => '', 
   'char_set' => 'utf8', 
   'dbcollat' => 'utf8_general_ci', 
   'swap_pre' => '', 
   'encrypt' => FALSE, 
   'compress' => FALSE, 
   'stricton' => FALSE, 
   'failover' => array()
);
```
아래와 같이 변수 값을 바꿈으로써 간단하게 환경을 전환할 수 있다.
```
$active_group = ‘default’; //This will set the default environment

$active_group = ‘test’; //This will set the test environment
```
### Autoload Configuration
기본적으로 이 파일은 시스템이 로드해야할 것을 명시한다. 프레임워크를 가능하면 가볍게 유지하기 위해서, 절대적으로 적은 자원만이 기본적으로 로드된다. 로컬 레벨에서 반복적으로 불러들이는 것 보다 자주 사용되는 시스템을 autoload 해야한다. 아래는 자동적으로 로드해야할 것 들이다.
* Libraries : auto load 해야할 라이브러리의 리스트. CodeIgniter에 의해 자동 로드될 라이브러리의 리스트를 아래와 같이 배열로 제공한다. 예를 들어, 데이터베이스, 이메일, 세션 라이브러리를 자동 로드한다.
```
$autoload['libraries'] = array('database', 'email', 'session');
```
* Drivers : system/libraries/ 나 application/libraries/ 에 클래스들이 위치한다. CI_Driver_Library 클래스를 상속받은 서브디렉토리에도 존재한다. 다양하게 교체할수 있는 드라이버 옵션을 제공한다. 아래는 예시이다.
```
$autoload['drivers'] = array('cache');
```
* Helper files : 자동 로드해야할 헬퍼 파일들 리스트. 
```
$autoload['helper'] = array('url', 'file');
```
* Custom config files : 이러한 파일은 사용자 정의 설정 파일을 만든 경우에만 사용하기위한 것입니다. 그렇지 않으면 비워 둡니다.
```
```
* Language files : 파일의 _lang 부분은 포함되지 않는다는 것을 염두에 두자. 예를 들어 codeigniter_lang.php 는 배열에서 array('codeigniter');로 참조될 것이다
```
$autoload['language'] = array('lang1', 'lang2');
```
* Models : 모델 파일들.
```
$autoload['model'] = array('first_model', 'second_model');
```