## 제네릭

 1) 전용타입 
```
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
```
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
```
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

### 제네릭 메소드

- 파라미터 변수 타입과 리턴 타입으로 타입 파라미터를 갖는 메소드를 말한다. 

- 제네릭 메소드 선언방법 

  . 리턴 타입 앞에 "<>"기호를 추가하고 타입 파라미터를 기술한다. 

  . 타입 파라미터를 리턴타입과 파라미터 변수에 사용한다. 

  . `public <타입 파라미터,...> 리턴타입 메소드명(파라미터 변수, ...){}`

  . `public <T> Box<T> boxing(T t){...}`

- 제네릭 메소드를 호출하는 두가지 방법 

  . `리턴타입 변수 = <구체적 타입> 메소드명(파라미터 값)` // 명시적으로 구체적인 타입을 지정

  . `리턴타입 변수 = 메소드명(파라미터 값);`      // 파라미터값을 보고 구체적 타입을 추정 

  . `Box<Integer> box = <Integer>boxing(100);` // 타입 파라미터를 명시적으로 Integer로 지정 

  . `Box<Integer> box = boxing(100);`          // 타입 파라미터를 Integer로 추정

```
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
```
public class Util{
	public static <T> Box<T> boxing(T t){
	   Box<T> box = new Box<T>();
	   box.set(t);
	   return box;
	}
}
```