## Boxing / Unboxing

- boxing : 기본타입을 참조타입으로 바꾸는 것 

- unboxing : 참조타입을 기본타입으로 바꾸는 것
```
int a = 10; 
Integer aa = new Integer(a); // 기 -> 참
Integer aa2 = 10; // 기 -> 참
int c = aa2; // 참 -> 기
int c1 = aa.intValue(); // 참 -> 기

Object o = 10; // 기 -> 참 
int d = (Integer)o; // 참 -> 기
```