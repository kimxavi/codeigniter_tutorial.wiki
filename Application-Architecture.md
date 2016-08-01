![](http://www.tutorialspoint.com/codeigniter/images/architecture_codeigniter.jpg)


* 이 그림에서 보여지는 것 처럼, CI에 요청이 올 때마다 index.php 페이지로 첫 번째로 간다.
* 두 번째 단계로, Routing는 요청을 3번의 캐싱으로 보낼 것인지, 4번의 security로 보낼 것인지 결정한다.
* 만약 요청 페이지가 이미 캐싱되어 있다면, Routing은 요청을 3번으로 보내고 응답은 유저에게 갈 것이다.
* 만약 캐싱된 페이지가 없다면, Routing은 4의 security 로 보낸다.
* Application Controller에 요청을 전달하기 전에, 제출된 데이터의 Security를 검사한다. 그 검사 후에 Application Controller는 필요한 Models, Libraries, Helpers, Plugins, Scripts를 불러들이고 View에 이 것을 전달한다.
* View는 데이터와 함께 페이지를 렌더링하고 그 것을 Caching에 전달합니다. 요청된 페이지가 이전에 캐시되지 않았다면 이 때 캐시될 것이다. 이 페이지는 미래에 요청에 대해서는 빠르게 처리될 것입니다.

# Directory Structure

![](http://www.tutorialspoint.com/codeigniter/images/directory_structure.jpg)

## Application
어플리케이션 폴더는 빌딩할 어플리케이션의 코드들을 포함한다. 이것은 프로젝트를 개발할 폴더이다. 어플리케이션 폴더는 몇가지 다른 폴더들을 가진다.
* Cache : 이 폴더는 어플리케이션의 캐시된 모든 페이지를 포함한다.
* Config : 이 폴더는 어플리케이션을 설정하는 다양한 파일들을 포함한다. config.php 파일의 도움으로 사용자는 어플리케이션을 설정할 수 있다. database.php 파일을 사용해서 사용자는 어플리케이션의 데이터베이스를 사용할 수 있다.
* Controllers : 이 폴더는 어플리케이션의 컨트롤러들을 쥐고 있다. 이 것은 어플리케이션의 기본적인 부분이다.
* Core : 이 폴더는 어플리케이션의 기본적인 클래스를 포함한다.
* Helpers : 이 폴더에 어플리케이션의 헬퍼 클래스를 놓을 수 있다.
* Hooks : 이 폴더의 파일들은 활용할 수 있는 방법을 제공한다 그리고 프레임워크의 해킹 없이 프레임워크의 내부 동작을 수정한다.
* Language : 언어 관련된 파일들을 포함한다.
* Libraries : 어플리케이션을 위해 개발된 라이브러리 파일들이 포함된다.
* Logs : 시스템의 로그와 관련된 파일들이 포함된다.
* Models : 데이터베이스의 로그인이 이 폴더에 놓여질 것이다.
* Third_party : 이 폴더에는 어플리케이션에 사용될 플러그인 들을 놓을 수 있다.
* Views : 어플리케이션의 HTML 파일들이 놓인다.

## System

이 폴더는 CodeIgniter 코어 코드들, 라이브러리들, 헬퍼들 그리고 코딩을 쉽게 만들도록 돕는 다른 파일들을 포함한다. 이 라이브러리들과 헬퍼들은 웹 앱 개발에 사용되어지고 불려진다.
이 폴더는 CodeIgniter의 모든 중요한 코드들을 포함한다. 아래의 다양한 폴더들고 구성된다.
* Core : CodeIgniter의 코어 클래스를 포함한다. 여기에 아무것도 수정해서는 안된다. 모든 작업들은 어플리케이션 폴더 안에서 이루어진다. 목적이 CodeIgniter 코어의 확장이라할지라도 hook에서 이 것을 해야한다. 그리고 hook은 어플리케이션 폴더에 있다.
* Database : 코어 데이터베이스 드라이버들 과 다른 데이터베이스 유틸리티 들을 포함한다.
* Fonts : 폰트 관련된 정보와 유틸리티들을 포함한다.
* Helpers : 기본적인 CodeIgniter 헬퍼들(날짜, 쿠키, URL 헬퍼) 들을 포함한다.
* Language : 언어 파일들. 
* Libraries : CodeIgniter 라이브러리들(e-mail, 달력, 파일 업로드 등등). 자신만의 라이브러리나 스탠다드를 확장할 수 있다. 그러나 그러한 것들은 이 특정한 폴더와 나눠서 application/libraries 디렉토리에 저장해야 한다.

## User_guide
이 것은 CodeIgniter의 유저 가이드 이다. 기본적으로 CodeIgniter 웹사이트의 오프라인 버전의 유저가이드 이다. 이 것을 사용해서, 다양한 라이브러리, 헬퍼들 그리고 클래스들의 함수들을 배울 수 있다. CodeIgniter의에서 첫 번째 웹 응용 프로그램을 구축하기 전에 이 사용 설명서를 통해 검토하는 것이 좋습니다.

