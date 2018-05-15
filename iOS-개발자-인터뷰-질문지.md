1. @property
   1. atomic: 멀티 스레드에서 한번에 하나의 스레드의 접근을 허용
   2. nonatomic: 멀티 스레드에서 한번에 여러 개의 스레드의 접근을 허용
   3. assign: 단순히 값을 대입, nil 처리 되지 않음
   4. retain: 이전 값을 release하고, 새로운 값을 retain
   5. copy: 새로운 값을 복사하고, 복사한 값을 대입
   6. readonly: synthesize가 getter만을 작성
   7. readwrite: synthesize가 getter, setter를 모두 작성
   8. strong: object에 nil이 대입될 때까지 메모리에서 해제되지 않음
   9. weak: 어떤 이유로 인해 메모리가 해제될 수 있으며, 해제되면 자동으로 nil이 대입
   10. unsafe_unretained: 단순히 값을 대입 (assign과 비슷함) 해제되어도 자동으로 nil로 대입되지 않음
   11. property = underscore value: 선언부에 별도로 선언된 변수와는 다른 변수로 간주됨
2. @synthesize
   1. 선언부의 property와 바인딩하여 getter, setter를 생성
3. @synchronized
   1. 한번에 하나의 스레드의 접근을 허용
4. autoreleasepool
   1. 앱 시작 시 생성
   2. 다른 풀이 생성되면 autoreleasepool stack의 최상위에 추가됨
   3. 객체에 autorelease가 선언되면 autoreleasepool stack의 최상위에 추가됨
   4. autoreleasepool에 release가 호출되면, 내부의 모든 객체에 release가 호출됨
      1. main event run loop의 끝에서 자동적으로 발생됨
5. GCD (grand central dispatch)
   1. dispatch_once: 앱의 라이프사이클에서 한번만 동작하는 것을 보장. thread-safe
   2. dispatch_semaphore: 동시에 실행하는 스레드의 갯수를 제한
   3. dispatch_queue: 작업을 넣는 큐
      1. dispatch_get_main_queue(): 메인 스레드에 작업을 매칭
      2. dispatch_queue_create(): 별도의 큐를 생성
      3. dispatch_global_queue(): Thread Pool 방식으로 동작, 임의의 스레드에서 비동기 실행
   4. dispatch_async: 큐에 block을 넣는 함수, 블록은 비동기식으로 작동
   5. dispatch_sync: 큐에 block을 넣는 함수, 블록은 동기식으로 작동
6. ivar 변수의 메모리 관리
   1. strong으로 간주
7. ARC: Auto Reference Counting
   1. 컴파일러 수준에서 코코아 어플리케이션들의 메모리 관리를 단순화 시키는 기능 (Compile Time)
8. Method
   1. class method: 객체의 생성없이 클래스를 바탕으로 호출되는 메소드
   2. instance method: 인스턴스의 생명주기로 하는 메소드로 하나의 독립된 개체를 만들고 그 인스턴스를 이용하여 메소드 호출
9. Threading
   1. NSThread: 코코아 터치가 제공하는 Thread 클래스 (pthread를 wrapping하여 사용하는 클래스)
   2. POSIX Thread - pthread: 유닉스 계열에서 일반적으로 사용되는 라이브러리
   3. Run-Loop: NSThread가 외부와 통신하기 위해서 존재함. 런 루프는 자신에게 전달된 이벤트가 있는지 검사하고, 존재할 경우 알맞은 메소드를 호출
10. Method Overriding
    1. Inheritance: 상속을 통해 부모 클래스의 메소드를 수정, 상속 받은 클래스는 항상 영향을 받음
    2. Category: 클래스의 특정 함수를 수정/추가. 앱 내의 모든 클래스에서 항상 영향을 받음
    3. Method Swizzling: 일시적으로 특정 함수를 대체.
11. Localization in iOS Project
    1. 국가별 폴더에 같은 이름의 리소스를 생성하여 구현
    2. 소스 코드 내부에서 사용자의 국가코드나 언어코드에 접근하여 구현
12. View Controller Method
    1. viewDidLoad: view가 메모리 상에 처음 로드되었을 때 호출
    2. viewWillAppear: view가 화면에 보이기 직전 호출
    3. viewDidAppear: view가 화면에 보인 직후 호출
    4. viewWillDisappear: view가 화면에서 사라지기 직전 호출
    5. viewDidDisappear: view가 화면에서 사라진 직후 호출
    6. didReceiveMemoryWarning: 메모리가 부족할 때 iOS에서 호출
    7. viewDidUnload:view가 메모리 상에서 해제되었을 때 호출 (사라짐)
13. NSUserDefault
    1. 앱에서 적은 데이터나 유저정보와 같은 데이터를 저장해 놓고 전역적으로 활용하고자 할 때 사용. 앱이 삭제되기 전까지 유지.
14. Associated Object
    1. objc_setAssociatedObject: 특정 키를 이용하여, 하나의 오브젝트에 다른 오브젝트를 연결
    2. objc_getAssociatedObject: 특정 키를 이용하여, 하나의 오브젝트에 연결된 다른 오브젝트를 가져옴
15. NSNull, null, nil
    1. 모두 같은 값을 의미하나, NSNull은 객체로서 사용가능 (NSArray, NSDictionary에 삽입 가능)
16. Library, Framework, Platform
    1. Library: 다른 프로그램들과 링크되기 위해 존재하는 하나 이상의 서브 루틴이나 함수들이 저장된 파일들의 모음. 언제든 자유롭게 이용할 수 있음
    2. Framework: 소프트웨어 프로젝트를 개발할 수 있도록 하는 뼈대 구조
    3. Platform: 소프트웨어가 실행되는 환경
17. Variable
    1. __strong: 변수 선언 시 강한 참조로 선언, 기본 값
    2. __weak: 변수 선언 시 약한 참조로 선언. release시 자동으로 nil로 초기화 됨.
    3. __unsafe_unretained: 단순히 값을 대입. (assign과 비슷함) 해제 되어도 nil로 재설정되지 않음.
    4. __autoreleasing: 메소드의 id pointer 타입 파라미터 인수에 사용. 함수 리턴 시 자동 해제.
18. bridge
    1. __bridge: NSObject 타입을 Core Foundation 타입으로 변환할 때 사용. ARC가 메모리 해제의 책임을 가짐
    2. __bridge_retained: NSObject 타입을 Core Foundation 타입으로 변환할 때 사용. ARC가 메모리 해제의 책임을 가지지 않음
    3. __bridge_transfer: Core Foundation 타입을 NSObject 타입으로 변환할 때 사용. ARC가 메모리 해제의 책임을 가짐
19. IBOutlet
    1. 권장하는 property는 weak
    2. 메모리가 자동으로 해제되기 때문 
20. Block
    1. ex> int (^myblock)(int) = ^(int num) { return num * 7; };
    2. block에서 접근하는 외부 로컬 변수는 block이 선언되는 시점의 값이 상수로 복사됨
    3. __block
       1. block에서 접근 가능한 변수로 선언
       2. 해당 변수가 자동으로 retain, release 되지 않도록 설정됨 (개발자가 알아서 하도록 함)
       3. swift closure에서는 기본 동작으로 지정
    4. block method를 property로 선언할 때는 copy로 설정
       1. block method는 내부적으로 struct로 되어 있어, 일반적인 obj-c object와 달리 stack에 할당됨
21. Model-View-Controller
    1. Model: 데이터 구조. 데이터 추출/입력/갱신 함수를 포함
    2. View: 사용자에게 보여지는 부분
    3. Controller: 모델과 뷰의 중간 관리
22. Key-Value Coding
    1. 키를 통해 간접적으로 객체의 속성에 접근할 수 있는 방식
    2. valueForKey: / setValue:ForKey:
    3. valueForKeyPath: / setValue:ForKeyPath:
23. Key-Value Observing
    1. 특정 키에 상응하는 값이 변경되었을 경우, 이를 관찰할 수 있는 옵저버를 적용하여, 딜리게이트를 통해 이에 반응할 수 있도록 하는 방식
24. View와 ViewController
    1. View: 각각의 View 객체
    2. ViewController: View의 Container (View의 계층 구조를 작성)
25. UIApplicationState
    1. Not Running
    2. Inactive
    3. Active
    4. Background
    5. Suspended
26. Class Cluster
27. Retain Cycle
    1. [NSObject performSelector]
    2. block method
       1. block은 내부에서 사용되는 NSObject 객체들을 retain하려고 함
       2. MRC에서는 __block을 통해 retain 방지가 되었으나, ARC에서는 retain됨
28. Runloop & thread
29. nonnull / nullable
30. CoreData
    1. CoreData - Thread Safe 문제
31. Auto Layout
    1. Auto Layout or Auto Resizing Mask
    2. multiplier
    3. constraint - view hierarchy에 따른 가장 가까운 공통 superview
32. responder chain
33. Storyboard
    1. 빈번한 source conflict에 대한 대안 (형상 관리)
34. OOP (객체 지향 프로그래밍)
    1. 추상화 (Abstraction) : 객체들의 공통적인 특징을 뽑는 것
    2. 캡슐화 (Encapsulation) : 데이터 구조와 데이터를 다루는 방법(명령)을 결합
    3. 다형성 (Polymorphism) : 명령의 해석을 연결된 객체에 의존. 다른 방법으로 일을 하는 함수를 동일한 이름으로 호출해주는 것
    4. 상속 (Inheritance) : 부모 클래스의 특징을 자식 클래스가 물려 받음
    5. 코드 재사용을 증가시키고, 유지보수를 감소시키는 장점
35. Swift
    1. var vs let
    2. NSArray와 Array의 차이점
       1. NSArray : reference
       2. Array : value
    3. Optional Chaining
    4. "if let” vs “guard let"
    5. defer
    6. struct vs Class
    7. unowned vs weak
36. value type vs reference type
    1. value type
       1. struct
       2. 전체가 stack에 저장됨 (과도하게 크지 않다면)
       3. 물론 하위 변수에 reference type이 있으면 주소값만 저장됨
    2. reference type
       1. class
       2. 주소값은 stack에 데이터는 heap에 저장됨
37. RxSwift
    1. 개념과 활용
    2. Driver
    3. Scheduler
38. Method Dispatch
    1. Dynamic
       1. 런 타임이 해당 method를 찾음
       2. 클래스의 다형성에 의해 구동 속도가 느려질 수 있음
       3. method 탐색 순서
          1. protocol에 선언되지 않았으나 protocol extension에 구현된 method
          2. protocol에 선언되었고 class/struct에 구현된 method (V-Table 탐색)
          3. protocol에 선언되었고 protocol extension에 구현된 method
    2. Static / Direct
       1. 컴파일 타임
       2. 코드 상에서 명확하게 method 호출 대상을 지정
    3. Message Dispatch
       1. Objective-C는 객체의 method를 직접 호출하는 것이 아닌 메시지를 보내는 방식으로 동작
       2. objc_msgSend
       3. KVO, swizzling에서 사용
39. Explain CodingKey Protocol
40. What is URLSession?
41. Explain IteratorProtocol
42. What is Sequence protocol?
43. Explain rethrows keyword
44. Explain @objc inference
45. What is Safe area?
46. Explain type inference (타입 추론)
47. What is NSLayoutAnchor?
48. What is the mutating keyword?
49. What is the difference Stack and Heap ?
50. Explain Dependency Injection Container
51. Explain Encoding, Decoding and Serialization, Deserialization
52. Explain Semaphore in iOS
53. Explain Tuples
54. Explain the difference between Generics and AnyObject in Swift
55. Explain Dependency Inversion Principle
56. What is the meaning of id ?
59. 형상 관리
    1. git flow
57. IoC (Inversion of Control, 제어 반전)
    1. 클래스 호출 방식
       1. 하나의 클래스에서 다른 클래스를 생성, 호출, 사용
    2. 인터페이스 호출 방식
       1. 하나의 클래스에서 구현 클래스를 생성, 호출
       2. 구현 클래스는 인터페이스를 구현
       3. 인터페이스를 통해 사용
    3. 팩토리 호출 방식
       1. 하나의 클래스에서 팩토리를 호출
       2. 팩토리는 구현 클래스 생성
       3. 구현 클래스는 인터페이스를 구현
       4. 인터페이스를 통해 사용
    4. 조립기에 의한 제어 반전
       1. 조립기가 구현 클래스를 생성
       2. 조립기가 클래스에 의존성 삽입 (Dependency Injection)
       3. 구현 클래스가 인터페이스 구현
       4. 인터페이스를 통해 사용
58. Design Pattern
    1. Singleton
       1. 단일 객체 생성
    2. Observer
       1. 주체가 특정 이벤트 발생 시 등록된 옵저버를 호출
    3. Factory
       1. 의존성 뒤집기
       2. ex> 피자 재료 공장 -> 재료 -> 피자 가게 -> 피자 
    4. Decorator
       1. 객체를 감싸면서 구조/특성 추가
       2. ex> InputStream
    5. Command
       1. 다수의 버튼을 가진 리모컨 클래스
    6. Adapter
       1. 다른 성향의 두 클래스를 연결하기 위한 어댑터
    7. Facade
       1. 명령 묶음
       2. 리모컨 기능 결합
    8. Template Method
       1. 유사한 명령 집단을 템플릿화하여 필요에 따라 상속하여 사용 (abstract)
    9. Iterator
       1. hasNext(), next()
    10. Composite
        1. 트리 구조
        2. 메뉴에 포함된 하위 메뉴
    11. State
        1. 상태에 대한 클래스 구현
    12. Proxy
        1. 객체에 대한 접근 제한 목적
        2. 클라이언트에서 Stub/Proxy 요청 -> Proxy를 통해 Skeleton 접근 -> Skeleton에서 서버 접근하여 요청 처리
    13. Compound
        1. 복합 디자인 패턴
        2. MVC (Model-View-Controller)
    14. Bridge
    15. Builder
    16. Chain of Responsibility
    17. Flyweight
    18. Interpreter
    19. Mediator
    20. Memento
    21. Prototype
    22. Visitor