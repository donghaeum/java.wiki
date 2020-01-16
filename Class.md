## 클래스 (Class)

자바에서 클래스(class)란 객체를 정의하는 틀 또는 설계도와 같은 의미로 사용됩니다.

자바에서는 이러한 설계도인 클래스를 가지고, 여러 객체를 생성하여 사용하게 됩니다.

클래스는 객체의 상태를 나타내는 필드(field)와 객체의 행동을 나타내는 메소드(method)로 구성됩니다.

즉, 필드(field)란 클래스에 포함된 변수(variable)를 의미합니다.

또한, 메소드(method)란 어떠한 특정 작업을 수행하기 위한 명령문의 집합이라 할 수 있습니다.

- 속성(attribute)과 행위(method)가 들어 있는 설계도

- 설계도, 붕어빵 틀

- 블루프린트(청사진)

- .java

### 인스턴스 (Instance)

자바에서 클래스를 사용하기 위해서는 우선 해당 클래스 타입의 객체(object)를 선언해야 합니다.

이렇게 클래스로부터 객체를 선언하는 과정을 클래스의 인스턴스 화라고 합니다.

또한, 이렇게 선언된 해당 클래스 타입의 객체를 인스턴스(instance)라고 합니다.

즉, 인스턴스란 메모리에 할당된 객체를 의미합니다.

 

자바에서는 하나의 클래스로부터 여러 개의 인스턴스를 생성할 수 있습니다.

이렇게 생성된 인스턴스는 독립된 메모리 공간에 저장된 자신만의 필드를 가질 수 있습니다.

하지만 해당 클래스의 모든 메소드(method)는 해당 클래스에서 생성된 모든 인스턴스가 공유하게 됩니다.

### 객체 (Object)

- 붕어빵

- .class

### java.lang.Object

java.lang 패키지 중에서도 가장 많이 사용되는 클래스는 바로 Object 클래스입니다.

Object 클래스는 모든 자바 클래스의 최상위 클래스가 됩니다.

따라서 자바의 모든 클래스는 Object 클래스의 모든 메소드를 바로 사용할 수 있습니다.

#### java.lang.Object 의 4대 메소드

- `boolean equals(Object o)` : 객체끼리 같은지를 판단할때 사용하는 메소드

```
   A a = new A();
   A a2 = new A();
   System.out.println(a.equalse(a2)); // false
   // equals를 오버라이딩해서 값이 같으면 객체가 같다라고 판단하게
   // 구현을 해주면 된다.
   // String str = new String("이재기");
   // String str2 = "이재기";
   // str.equals(str2); // true;
```

- `String toString();`
   문자열 타입으로 변경시켜주는 메소드

- `int hashcode();`
   객체의 해쉬코드를 가져오는 메소드

- `Class getClass();` 
   객체의 package명+클래스이름 을 가져오는 

  클래스 타입의 메소드 

  ` edu.medici.magic.OddMagicSqaure`

----

### Wrapper Class

- 참조타입을 기본타입으로 바꿀때 사용하는 클래스 

- 기본타입의 앞의 글자를 대문자로 만들면 클래스명이 된다. 
```
 Boolean
 Byte 
 Character 
 Short
 Integer 
 Long
 Float
 Double 
```

### Integer.parseInt(String str);

- 문자열을 int형으로 변환할때 사용하는 Wrapper class 메소드 

- `int passwd = Integer.parseInt("12345");`

### 추상 클래스

추상 클래스(abstract class)
 - 용도 : 공통적인 것을 구현하고, 상속받은 곳에서 
          다시 구현해야하는 메소드는 추상메소드로 
          선언할때 사용한다.

 - 연관이 있는 클래스들 끼리의 상속관계

 - 추상 메소드가 1개 이상 있는 클래스

 - 추상 메소드는 body({})가 없는 메소드를 
   추상 메소드라고 한다. 

   추상 메소드도 메소드 앞에 abstract키워드를 붙인다.

  `abstract public void make();`

 - 추상 클래스의 상속 키워드도 extends이다.

 - 상속을 강요한다.
   반드시 구현해야 한다.

 - 추상 클래스에서 선언된 추상 메소드는 상속된 클래스
   에서 반드시 구현 되어야 한다. 
   그렇지 않으면 오류가 발생된다. 

   오류가 발생되지 않게 하려면 상속받은 클래스도 추상
   클래스로 만들어야 한다.

 - 추상 클래스는 클래스 앞에 abstract키워드를 붙인다.

 - 추상 클래스는 추상클래스의 이름으로 생성할 수 없다.
