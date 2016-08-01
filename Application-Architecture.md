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
* Cache : 