## 제네릭

 1) 전용타입 
```java
   ArrayList list = new ArrayList(); 
   list.add(Object o);
   Object o = list.get(i); 
   String card = ((Card)list.get(i)).getCard();

   ArrayList<Card> list = new ArrayList<Card>();
   // ArrayList<Card> list = new ArrayList<>();
   list.add(Card o);
   String card2 = list.get(i).getCard();
```
 2) 타입을 파라미터화 해서 컴파일시 구체적인 타입이 결정되도록 하는 방법
     Java5 부터 새로 추가된 내용 
     컬렉션, 람다식(함수형 인터페이스), 스트림, NIO에서 널리 사용됨.

 3) 제네릭을 사용해서 얻는 이점 
    . 미리 타입을 지정해서 casting을 하지 않고 사용할 수 있다.
    . 컴파일시 강한 타입 체크를 할 수 있다.
    . 실행시 타입 에러가 나는 것 보다 컴파일시에 미리 타입을 체크해서 에러를 사전에 방지한다.

### 제네릭 타입(Generic Type)
 - 타입을 파라미터로 가지는 클래스와 인터페이스를 말한다. 
   . 선언시 클래스 또는 인터페이스 이름 뒤에 "<>"기호가 붙는다. 
   . "<>"사이에는 타입 파라미터가 위치한다.
 - 타입 파라미터
   . 일반적으로 대무자 알파벳 한문자로 표현한다. 
   . 개발 코드에서는 타입 파라미터 자리에 구체적인 타입을 지정해야 한다.

 - 제네릭 타입을 사용하지 않을때 
```java
   public class Box{
       private Object object;
       public void set(Object object){
           this.object = object;
       }
       public get(){
           return object;
       }
   }

   Box box = new Box();
   box.set("hi~");
   String str = (String)box.get();
```
 - 제네릭 타입을 사용할 때 
```java
   public class Box<T>{
       private T t; 
       public T get(){
          return t;
       } 
       public void set(T t){
          this.t = t;
       }
   }

   Box<String> box = new Box<String>(); 
   public class Box<String>{
       private String t;
       public void set(String t){
          this.t = t;
       }
       public String get(){
          return t;
       }
   }

   Box<String> box = new Box<String>(); 
   box.set("hi~");
   String str = box.get();
```

#### 두개 이상의 타입 파라미터를 사용해서 선언할 수도 있다. 

`class A<K,V,...>{}`

`interface IB<K,V,...>{}`

```java
public class Product<T,M>{
	private T kind;
	private M model;

	public T getKind(){return this.kind;}
	public M getModel(){return this.model;}
	public void setKind(T kind){
	   this.kind = kind;
	}
	public void setModel(M model){
	   this.model = model;
	}	
}
```

`Product<Tv, String> product = new Product<Tv,String>();`

`Product<Tv, String> product = new Product<>();`

### 제네릭 메소드

- 파라미터 변수 타입과 리턴 타입으로 타입 파라미터를 갖는 메소드를 말한다. 

- 제네릭 메소드 선언방법 

  - 리턴 타입 앞에 "<>"기호를 추가하고 타입 파라미터를 기술한다. 

  - 타입 파라미터를 리턴타입과 파라미터 변수에 사용한다. 

  - `public <타입 파라미터,...> 리턴타입 메소드명(파라미터 변수, ...){}`

  - `public <T> Box<T> boxing(T t){...}`

- 제네릭 메소드를 호출하는 두가지 방법 

  - `리턴타입 변수 = <구체적 타입> 메소드명(파라미터 값)` // 명시적으로 구체적인 타입을 지정

  - `리턴타입 변수 = 메소드명(파라미터 값);`      // 파라미터값을 보고 구체적 타입을 추정 

  - `Box<Integer> box = <Integer>boxing(100);` // 타입 파라미터를 명시적으로 Integer로 지정 

  . `Box<Integer> box = boxing(100);`          // 타입 파라미터를 Integer로 추정

```java
public class Box<T>{
	private T t; 

	public void set(T t){
	   this.t = t;
	}
	public T get(){
	   return t;
	}
}
```
```java
public class Util{
	public static <T> Box<T> boxing(T t){
	   Box<T> box = new Box<T>();
	   box.set(t);
	   return box;
	}
}
```

#### 타입 파라미터에 지정되는 구체적인 타입을 제한할 필요가 있을 경우
 
- 상속 및 구현 관계를 이용해서 타입을 제한 할 수 있다. 

- `public <T extends 상위타입> 리턴타입 메소드명(파라미터 변수, ... ){}`

   - 상위타입은 클래스 뿐만 아니라 인터페이스도 가능하다. 

   - 인터페이스라고 해서 implements를 사용하지 않고 extends로 사용한다.

- 타입 파라미터를 대체할 구체적인 타입 

   - 상위타입이거나 하위 또는 구현 클래스만 지정할 수 있다. 

- 주의할 사항 

   - 메소드의 중괄{}안에서 타입 파라미터 변수로 사용 가능한 것은 상위 타입의 멤버(필드, 메소드)로 제한된다. 

   - 하위 타입에만 있는 필드와 메소드는 사용할 수 없다. 
```java
public <T extends Number> int compare(T t1, T t2){
      double v1 = t1.doubleValue();  //Number클래스에 있는 doubleValue() 메소드 사용가능
      double v2 = t2.doubleValue(); 
      return Double.compare(v1,v2);
}
```
```java
           O
           |
           P
           | 
           S

public <T extends P> int compare(){...}
```

