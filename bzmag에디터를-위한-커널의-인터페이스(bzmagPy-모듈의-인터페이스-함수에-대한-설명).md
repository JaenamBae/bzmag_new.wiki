# bzmag에디터를 위한 커널의 인터페이스(bzmagPy 모듈의 인터페이스 함수에 대한 설명)


newobject(type_name)

Object클래스를 상속한 클래스(type_name)의 인스턴스를 생성. type_name는 클래스 이름으로 타입은 스트링임

예) “Object” 클래스의 인스턴스를 생성

\>>> import bzmagPy as bzmag

\>>> obj = bzmag.newobject(“Object”)

예) Object를 상속한 Expression클래스 인스턴스를 생성함

\>>> import bzmagPy as bzmag

\>>> expr = bzmag.newobject(“Expression”)



new(type_name, path)

Node클래스를 상속한 클래스(type_name)의 인스턴스를 생성. 이때 Node는 트리형태로 관리되므로 생성될 위치인 경로를 두번째 인자로 넘거야 함. 모든 인자의 타입은 스트링임

\>>> import bzmagPy as bzmag

\>>> node = bzmag.new(“Node”, “/geometry”)

\>>> head = bzmag.new(“GeomHeadNode”, “/geometry/stator”)



get(path)

커널의 트리에 존재하는 이미 생성된 Node와 Node를 상속한 클래스 인스턴스를 얻음. 인자로 트리상의 노드 경로를 제공해야 함. 경로는 스트링이며 루트노드는 “/” 임.

예) 경로가 “/geometry/stator”에 위치한 노드를 얻고 싶을 때

\>>> import bzmagPy as bzmag

\>>> geom_root = bzmag.get(“/geometry/stator”)



getObjectByID(id)

모든 Object는 고유 id를 가지는데, 이 id를 알고 있을 때 Object 인스턴스를 얻을 때 사용.

예) id가 1020인 Object 클래스 인스턴스를 얻고싶을 때

\>>> import bzmagPy as bzmag

\>>> expr = bzmag.getObjectByID(1020)



getNodeByID(id)

getObjectByID()함수와 거의 동일하나 Node 인스턴스를 얻을 때 사용함



ls()

윈도우의 커맨트프롬프트나, 리눅스의 쉘과 같은 툴에서 현재 경로상에 존재하는 하위 아이템(파일/폴더)의 리스트를 보는 명령어와 유사하게, 현재 워킹 노드(cwn) 하위에 존재하는 노드의 리스트를 보여줌. pushcwn(node), popcwn() 과 같은 함수와 같이 사용할 수 있음

예)

\>>> import bzmagPy as bzmag

\>>> bzmag.ls()



pushcwn(node)

node를 현재 워킹 노드로 설정함 (커맨트 프롬프트상에서 cd 명령어를 이용해 특정 폴더를 찾아가는 것과 유사함)

예)

\>>> import bzmagPy as bzmag

\>>> n = bzmag.new(‘Node’, ‘/sys/geometry/Example’)

\>>> bzmag.pushcwn(n)

\>>> bzmag.ls()



popcwn()

현재 워킹노드를 없애고, 기존 워킹노드로 돌아감. 워킹노드는 최초 루트 (경로상으로는 ‘/’)이고 pushcwn함수를 이용해 워킹노드를 스텍에 쌓을수 있음



getModuleList()

커널에 등록된 모듈이름의 리스트를 얻는다

예)

\>>> import bzmagPy as bzmag

\>>> bzmag.getModuleList()

('Built-in', 'Engine', 'bzmagPy')



getTypeList("Engine")

커널에 등록된 특정 모듈에서 사용할 수 있는 클래스 타입 리스트를 얻음

예)

\>>> import bzmagPy as bzmag

\>>> bzmag.getTypeList("Engine")

('BCNode', 'CSNode', 'CoilNode', 'DataSetNode', 'DirichletBCNode', 'Expression', 'ExpressionServer', 'GeomBandNode', 'GeomBaseNode', 'GeomBooleanNode', 'GeomCircleNode', 'GeomCloneFromNode', 'GeomCloneToNode', 'GeomCoverLineNode', 'GeomCurveNode', 'GeomHeadNode', 'GeomHeadRefNode', 'GeomIntersectionNode', 'GeomLineNode', 'GeomMoveNode', 'GeomPrimitiveNode', 'GeomRectNode', 'GeomRotateNode', 'GeomSplitNode', 'GeomSubtractNode', 'GeomToTriangle', 'GeomUniteNode', 'MasterPeriodicBCNode', 'MaterialNode', 'MovingBandNode', 'SlavePeriodicBCNode', 'SolutionSetup', 'Transient', 'WindingNode')



getDerivedTypes(type)

주어진 타입을 상속한 타입들의 리스트를 출력함

예)

\>>> import bzmagPy as bzmag

\>>> bzmag.getDerivedTypes("Node")

('GeomToTriangle', 'MaterialNode', 'WindingNode', 'GeomHeadRefNode', 'CoilNode', 'DataSetNode', 'Transient', 'ExpressionServer', 'CSNode', 'BCNode', 'SolutionSetup', 'GeomBaseNode')


getTypeInfo(type)

주어진 타입의 정보를 얻음. 출력은 (타입, Abstract인지, 타입이 포함된 모듈이름)

예)

\>>> import bzmagPy as bzmag

\>>> bzmag.getTypeInfo("Node")

('Node', False, 'Built-in')

isNode(type)

주어진 인스턴스가 오브젝트인지 판별함(오브젝트인지 노드인지 판별하고 싶을 때)

예)

\>>> import bzmagPy as bzmag

\>>> bzmag.isNode("Node")

True