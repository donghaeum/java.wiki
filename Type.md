## 타입 (Type)
Java의 데이터 타입에는 크게 기본타입(primitive type)과 참조 타입(reference type)으로 분류됩니다. 

여기서 기본 타입은 정수, 실수, 문자, 논리 리터럴을 저장하는 타입을 말합니다. 

참조 타입이란 객체의 번지를 참조하는 타입으로 배열, 열거, 클래스, 인터페이스 타입을 말합니다.

### 기본타입 (primitive type)

* `byte` -   정수 (1BYTE)


* `short`  -  정수 (2BYTE)


* `int`  -   정수 (4BYTE)


* `long` -  정수 (8BYTE)


* `float` -  실수 (4BYTE)


* `double` - 실수 (8BYTE)


* `boolean`- 논리값 (1BYTE)


* `char`  -  캐릭터 (2BYTE)


* `enum`  -  열거형 (값을 저장하는 타입)

ex)

```
int a = 10;
System.out.println(a); // 10
```


### 참조타입 (reference type)
  - 배열타입

    - User define(개발자 정의한 타입)

    - API Dovument에 정의된 클래스

       - reference를 저장하는 타입

ex)
```
A a = new A();
System.out.println(a); // 주소출력
```