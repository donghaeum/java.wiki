### this/super 키워드
- this 자기 자신의 클래스에서 자기자신의 refernce를
    가리킬 때 사용하는 키워드
```
People p = new People();
               this();
```  
- this는 생성자로도 사용이 가능하고,
    자기자신의 멤버 필드나 멤버 메소드를 가져올때도 사용한다.
```
class People {
    private String name;
    public setName(String name){
       this.name = name;
```