### 타입(type)
- 기본타입(primitive type)
```
byte    정수 (1BYTE)
short   정수 (2BYTE)
int     정수 (4BYTE)
long    정수 (8BYTE)
float   실수 (4BYTE)
double  실수 (8BYTE)
boolean 논리값 (1BYTE)
char    캐릭터 (2BYTE)
enum    열거형 - 값을 저장하는 타입
```
```
int a = 10;
System.out.println(a); // 10
```
- 참조타입(reference type)
  - 배열타입
    - User define(개발자 정의한 타입)
    - API Dovument에 정의된 클래스
       - reference를 저장하는 타입
    - A a = new A();
    - System.out.println(a); - 주소출력