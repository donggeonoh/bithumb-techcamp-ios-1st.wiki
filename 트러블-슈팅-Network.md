### 1. 범용적으로 사용할 수 있는 NetworkService 설계 - 허황
> 처음에는 API 별로 request() 메서드를 따로 만드려고 했으니 그렇게 되면 중복 코드가 너무 많다고 생각했습니다.
>
> 하나의 request() 메서드에서 여러 API를 받을 수 있는 방법을 고민해봤습니다.
>
> 열거형을 사용해서 API 별로 연산 프로퍼티를 만들어서 사용하려고 했으나 그렇게 설계하게 되면 API가 추가될 때마다 열거형을 수정해줘야하는 상황이 생겼습니다.(개방 폐쇄 원칙 위반)
>
> 다른 방법을 생각한게 프로토콜을 사용하여 API 별로 구체타입을 가지게 되면 중복 코드도 방지할 수 있고, API가 추가될 때마다 기존 코드를 수정해줄 필요가 없기 때문에 확장에 용이하다 판단했습니다.
>
<img width="1380" alt="스크린샷 2022-03-13 오후 5 21 39" src="https://user-images.githubusercontent.com/98801129/158051876-fd8344b2-4061-4d81-a1d4-7496dcd53e86.png">
<img width="1374" alt="스크린샷 2022-03-13 오후 5 21 45" src="https://user-images.githubusercontent.com/98801129/158051872-de821b6e-b4ff-4784-b10d-684c45ec93db.png">



### 2. WebSocketNetworkService 테스트 - 허황
> 네트워크와 무관한 HTTPNetworkService Unit Test는 다음 [링크](https://techblog.woowahan.com/2704/)를 참고해서 진행했습니다.
>
> WebSocketNetworkService도 네트워크와 무관한 Unit Test를 진행하기 위해 URLSessionWebSocketTask 상속 받은 MockWebSocketURLSesstionTask 타입을 만들어 진행하려고 했습니다.
>
> 문제는 URLSessionWebSocketTask의 send(), receive() 메서드의 접근제어가 public으로 되어있어 override가 불가능하다는 점이였습니다.
>
> 다른 방향으로 접근하기 위해 URLSessionWebSocketTaskProviding 프로토콜 내부에 send(), receive를 정의한 후 MockWebSocketURLSesstionTask 타입을 만들어 채택시켰습니다. 
>
>또 실제 WebSocketNetworkService로는 테스트가 불가능하기 때문에 내부 로직이 동일한 MockWebSocketNetworkService 타입을 만들어 Unit Test를 진행했습니다.
>
> 위와 같이 테스트를 진행하면 실제 프로덕션 코드를 테스트한게 아니기 때문에 테스트의 신뢰성은 조금 떨어질 수 있습니다.
>
> 또, 프로덕션 코드의 로직이 변경된다면 Mock 객체의 로직도 변경해줘야한다는 문제점이 있습니다.
> 
> 여러가지 문제점이 있지만 위와 같이 테스트를 진행한 이유는 실제 네트워크로 테스트를 진행하게 되면 네트워크 상황에 따라 테스트의 결과가 달라질 수 있기 때문에 신뢰성 있는 테스트가 불가능하다고 생각하기 때문에 내부 로직이 동일한 MockWebSocketNetworkService 타입을 사용하여 어느정도 신뢰성을 줄 수 있다고 판단했습니다.