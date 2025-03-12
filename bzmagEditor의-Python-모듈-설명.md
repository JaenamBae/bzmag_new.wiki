bzmagEditor는 유한요소해석을 위한 Python 모듈을 제공하고 있습니다.
예를 들면 공학분야에서 많이 쓰이는 numpy라는 Python모듈이 있지요. 이런것 처럼 모듈로 제공되는 것이지요.
파이선에서는 다음과 같이 모듈을 import하면 됩니다.

> import bzmagPy as bzmag

bzmagPy 모듈에서는 크게 두 가지의 객체를 제공하는데, Object와 Node입니다.
Node는 Object를 상속한 객체이며 둘의 차이점은 Tree구조로 관리가 되느냐 아니냐의 차이라고 할 수 있겠습니다.
Node는 Tree구조로 관리되며 bzmagPy 모듈의 핵심 객체라 할 수 있습니다.
모듈에서는 Object를 상속한 Expression객체가 존재하고 있으며 이는 변수(수식)을 등록할 때 사용됩니다.
Node를 상속한 객체는 매우 많은데, 다음 그림과 같이 bzmagEditor의 좌측 트리뷰에서 보이는 모든 트리노드들이 Node객체를 상속한 객체입니다.

![image](https://github.com/user-attachments/assets/7cd71ffe-6dd5-4628-9a7d-d26b0bb4ee12)

Object이든, Node이든 이들을 상속한 객체는 Property와 Method를 가지고 있으며, Property들을 적절히 설정하여 모델링을 하게 됩니다.
감이 잘 안오실겁니다. 예를 들어 보겠습니다. 
이제 우리가 변압기를 해석하기 위해 그림을 그린다고 생각해 봅시다.
변압기 코어를 먼저 그려야 하는데, 사각형 두개를 그려서 빼서 코어를 만들어 볼 수 있을 것입니다.

재질이 공기이고 반지름이 1인 원을 하나 그린다고 생각하지요. 프로그램에서는 다음과 같이 보일 것입니다.

![image](https://github.com/user-attachments/assets/6ccff807-5d28-479b-977a-1a3cf45a7c20)

좌측 트리를 유심히 보아야 하는데, Core라는 눈에 보이는 오브젝트를 만들기 위해서 실제 내부적으로는 어떠한 작업을 거치냐면,
일단 Core를 만들고(이를 헤더노드라 합니다) 그다음 그 자식노드로 Rectangle이라는 실제 원을 그리는 노드가 존재하고요
마지막으로 Cover라는 노드가 Rectangle노드의 자식노드로 존재하고 있습니다. 
이를 해석해 보겠습니다.
우선 헤더노드에서는 실제 눈에 보이는 오브젝트가 가져야할 속성을 가집니다. 헤더노드를 클릭하면 다음과 같은 속성창을 확인 할 수가 있지요.

![image](https://github.com/user-attachments/assets/00abcfdd-b244-48d3-b509-25935e869966)

컬러, 참조좌표계, 숨길것인지?, 모델로 활용할 것인지?, 재질은 무엇인지?, 요소를 어떻게 나눌것인지 등등 정보가 나옵니다. 이러한 정보가 헤더노드의 속성이라 보시면 됩니다. 헤더노드에는 실제 어떻게 그릴지 즉 형상 모델링에 대한 정보는 담겨있지 않습니다. 이에 대한 정보는 Rectangle노드에 포함되어있지요. 다음과 같이 말이지요.

![image](https://github.com/user-attachments/assets/0de66f88-8783-41b7-b7ab-dd72898612b4)

속성을 살펴보면 높이, 시작점, 너비가 보입니다.
마지막으로 Cover 노드를 클릭하면 다음과 같은 속성이 보입니다.

![image](https://github.com/user-attachments/assets/33b89069-8883-44a6-b59f-d4d975763d12)

이 노드에서는 특별한 속성을 확인하실 수가 없습니다.
참고로 모든 Node는 Object를 상속해 만들어지고, 특정노드는 다른 Node를 상속해 만들어집니다. 이러한 상속관계가 속성창에 보이고 있는데,
위 그림에서 아래화살표(v) 뒤에 보이는 이름이 Object, Node혹은 Node를 상속한 클래스의 이름이라고 보시면 됩니다.
모든 노드들은 Object->Node 형태로 상속이 되기에 Node속성과 Object속성은 항상 보이게 됩니다.

결국 헤더노드, 프리미티브노드(형상그리기), 커버노드 가 합쳐저서 화면에 보이는 솔리드 오브젝트가 그려지는 것입니다.

***
지금까지의 설명의 핵심은 모델링을 하기 위해 그 정보를 노드로 표현하고 노드의 속성을 설정하여 내가 원하는 모델링을 하게 된다 입니다.




* newobj
> import bzmagPy as bzmag
> a = bzmag.new()
* new

* getObject

* getNode

ls


