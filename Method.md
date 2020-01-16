## 메소드 (Method)


보통 다른언어에는 함수라는 것이 별도로 존재한다. 

하지만 자바는 클래스를 떠나 존재하는 것은 있을 수 없기 때문에 자바의 함수는 따로 존재하지 않고 클래스 내에 존재한다. 

자바는 이 클래스 내의 함수를 메소드라고 부른다.

데이터를 가지고 어떤 로직을 만들어서 데이터를 출력하거나 넣을때 사용한다.

### Method 의 구조

```
public 리턴자료형 메소드명(입력자료형1 입력변수1, 입력자료형2 입력변수2, ...) {
    ...    
    return 리턴값;  // 리턴자료형이 void 인 경우에는 return 문이 필요없다.
}
```

#### return 값이 있는 경우
```
int count(){
  int cup = 1000/100;
  return cup;
}
```
```
int count(){
  return 1;
}
```

#### return 값이 없는 경우
```
void isSarangOK(){
  System.out.println("...");
}
```

### Parameter / Argument

- 메소드의 괄호안에 타입+변수 명의 형태로 받을 값을 지정해주는 것을 이야기한다.

```
P p = new P();
p.setName(String name); // P클래스에 name 이라는 변수로 값을 넣어준다.
```