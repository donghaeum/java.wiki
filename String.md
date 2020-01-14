### String class(문자열 클래스)
- 문자열을 받을 때 사용하는 참조타입 클래스
- 참조타입이지만 기본타입의 성질을 갖고 있는 클래스
- 특징
  - immutable
    - 값을 재할당 하기 전까지는 값이 변하지 않는다.
  - concatenation
    - String 타입을 만나는 순간 String 타입이 된다.
- String s = new String("음동하"); // 참조타입
- String s1 =  "음동하"; // 기본타입
```
System.out.println(s==s1);                  // false
System.out.println(s.equals(s1));           // true
System.out.println(s.equalsIgnoreCase(s1)); // true
```
- immutable, 다시 할당할 때 까지
```
String str = "배새연";		// int a = 10
str.replace("배","임");	        // int c = a+20
System.out.println(str);	// System.out.println(a);
                                // 배새연
```
- concatenation, String 타입을 만나는 순간 String 타입이 된다.
```
System.out.println(1+2+3+"유창용"); 	// 6유창용
System.out.println("유창용"+1+2);	// 유창용12
System.out.println("유창용"+1+(2+3));	// 유창용15
System.out.println(1+"유창용"+2+3);	// 1유창용23
System.out.println((1+2)+3+"유창용");	// 6유창용
```
