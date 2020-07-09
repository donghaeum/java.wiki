### API(Application Programming Interface)
  - 약속, 규칙
  - 프로그래밍을 구현하기 위해 정리해 놓은 규칙
  - url api

    // restful

    `http://www.medici.co.kr/bigdata/name/{id=1} O`

    `http://www.medici.co.kr/bigdata/{id=1} X`
```java
method api
class People {
   private String name;
   public void setName(String name){
        this.name = name;
   }
}

class Main{
   public static void main(String[] args){
        People p = new People();
        p.setName("김설");
   }
}
```