## Framework

* 에플리케이션 구현시 공통 부분은 미리 만들어진 체계를 이용, 특화된 부분은 직접 구현하여 생산성 향상
* 장점 : 높은 퀄리티로 프로젝트 유지 가능
* 단점 : 프레임워크 도입 초기에는 학습시간이 필요하므로 오히려 생산성이 저해될 수 있음
* 예시 : Spring(Java), Django(Python), CodeIgniter(PHP)


## 디자인 패턴

* 소프트웨어 개발 방법에서 사용되는 디자인 패턴은, 프로그램 개발에서 자주 나타나는 과제를 해결하기 위한 방법 중 하나로, 과거의 소프트웨어 개발 과정에서 발견된 설계의 노하우를 축적하여 이름을 붙여, 이후에 재이용하기 좋은 형태로 특정의 규약을 묶어서 정리한 것이다. 알고리즘과 같이 프로그램 코드로 바로 변환될 수 있는 형태는 아니지만, 특정한 상황에서 구조적인 문제를 해결하는 방식을 설명해 준다. ([위키피디아-디자인패턴](https://ko.wikipedia.org/wiki/%EB%94%94%EC%9E%90%EC%9D%B8_%ED%8C%A8%ED%84%B4)


## MVC Pattern

* 사용자와 상호작용하는 소프트웨어를 Model, View, Controller의 세가지 요소로 분리하여, 불필요 코드의 중복을 피하고 코드 재활용성을 높이고자 함
* 결합도(Coupling)를 줄이고 유지보수성(Maintenance)을 높이는 것을 목표
- Model : 데이터(주로 데이터베이스)를 담당. 코드 관리의 편의성 향상, 데이터베이스 교체 용이
- View : 화면상에 출력되는 내용을 담당. html/css/javascript와 같은 코드를 관리
- Controller : 사용자의 입력 및 흐름제어를 담당. 
사용자 입력을 받아 해당하는 Model을 선택해 입력을 처리하고, 결과에 따라 View를 선택하여 Model과 View를 연결

![MVC Pattern](http://cfile27.uf.tistory.com/image/01351240516DF267214054)
![MVC Pattern](http://cfile4.uf.tistory.com/image/27084F4D5708A4BE122150)


## MVC vs MVP Pattern

* MVC 패턴은 View와 Model간의 의존성을 완벽히 분리할 수 없고, 패턴의 모호함 때문에 해석이 제각각 달라지며 여러가지 변형이 생김
* 이의 대안으로 MVP(Model, View Interface, Presenter) 패턴에서는 View와 Model의 완벽한 분리가 이루어짐

- Model : 데이터와 상태를 유지하며 데이터 처리 로직을 포함
- View : View Interface의 Display 멤버(Properties, Display Methods)를 구현하여 실제적인 UI 요소를 표현
- View Interface : Presenter에서 Concrete View를 직접 참조하지 않고 View Interface를 참조함으로써  View의 실제 UI요소가 어떻게 구현되는지 몰라도 데이처를 올바르게 표현 가능
- Presenter : View와 Model간의 상호작용을 담당. Model의 데이터를 View Interface를 통해 Concrete View에 출력(바인딩)해주고 사용자의 이벤트를 View에서 구동하여(실제적인 이벤트 핸들러 구현)Model의 데이터를 갱신하는 역할 수행

![MVP Pattern](http://cfile24.uf.tistory.com/image/24024C4F516DF8A712D8AE)


* the key differences between the patterns:

MVP Pattern

    View is more loosely coupled to the model. The presenter is responsible for binding the model to the view.
    Easier to unit test because interaction with the view is through an interface
    Usually view to presenter map one to one. Complex views may have multi presenters.

MVC Pattern

    Controller are based on behaviors and can be shared across views
    Can be responsible for determining which view to display



## 기타 참고사이트

* [번역] Android에서는 MVC보다 MVP 쪽이 좋을지도 몰라 http://pluu.github.io/blog/android/2016/04/06/android-mvc-mvp/
* MVC패턴(Model, View, Control) http://lefigaro.tistory.com/39