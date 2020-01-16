## java.lang.Object 의 4대 메소드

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