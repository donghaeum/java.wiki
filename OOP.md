### OOP(Object Oriented Programming)
- 객체지향 프로그래밍
- 객체 : 행위(method)와 속성(attribute)를 갖는 모든 것
- 컴포넌트 단위(객체)로 클래스를 만들어서 필요한 시점에 조합해서 사용할 수 있도록 하는 것
- 각 클래스는 자신의 기능이나 역할을 하도록 구현되며 계층구조를 구성함에 따라서 기능이 실행이 될수도 있고 안될수도 있다.
- 구현된 클래스는 필요한 시점에 호출할 수 있다.
- attribute(속성, member field)
- method(행위, member method)
- member : member field, member method

### OOP의 3대 특징
- 은닉성(encapsulation) 	: member field private, member method private
- 상속성(inheritance) 	: 부모에 있는 member를 물려 받는 것
- 다형성(polymorphism) 	: 다양한 형태를 나타내는 성질, 부모에 있는 메소드가 자식의 형태에 따라 다양하게 호출되는 것

member field에 값을 선언하지 않으면 참조차입은 null로 초기화가 되고, 기본타입은 기본타입의 기본값으로 초기화가 된다.
```
class A(
	int sum; // member field, 전역 변수
		 // sum = 0;
	)
```