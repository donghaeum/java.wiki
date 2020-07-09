## for 문
- 어떤 기준값이 존재하고, 일정한 증감이 있을 경우에 반복하는 반복문
```java
for(int i=0;i<10;i++){
    ...
}
```

### 향상된 for 문 (Enhanced for)

  - iterator pattern

  - 값을 꺼낼때만 사용

  - 값을 넣을때 사용하면 오류가 발생할 수 있다.

```java
for(type a : array or collection 형태의 변수){
     System.out.print(a);
}
```