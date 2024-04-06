- Layer를 슬라이스 해서 관리한다.


![image](https://github.com/ccondae/anycode/assets/87116017/ce1f0b65-07c6-429b-879d-e6fe4860d890)

- shared - 어디에서나 의존될 수 있는 코드들,
- entities - 우리 서비스에 있는 핵심적인 비즈니스 단위가 들어가는 곳, 비즈니스 로직이 담긴다, 최대한 순수하게 비즈니스 로직만 작성하기 때문에 shared 계층의 view는 안들어가게 될 수 있다.
    - slices로 구분된다.
        - Segments → react를 쓰면 ui랑 비즈니스 로직을 분리하는게 어렵던데 어떻게 관리되냐
            - ui - view
            - model - 전역상태, 타입등등
            - api - react-query 함수 같은 것들
- features - 유저 행동에 관한 로직을 entities와 shared를 버무려서 담는다
- widgets - feature들을 묶는다, ui의 배치만 수행된다, feature와 헷갈릴 수 있으니 처음에는 widgets은 빼고 수행한다.
    
    

### 어느계층까지 의존이 가능한가를 생각해보면 담길 것을 구분하기 쉽다.

- 모든 폴더에 index를 만듬으로써 외부에서 사용할 모듈을 확실히 보여줄 수 있다.
- 밖에서 이것만 알고싶어 이런것들을 넣어준다.
- index에서 내보낸 것만 import 하기