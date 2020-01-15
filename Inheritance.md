### 상속성(inheritance)
- 부모에 있는 member(method, field)를 물려 받는 것
- 상속 키워드 `extends`

  자식 클래스 `extends` 부모 클래스
```
class Student extends People(
	  ...
)
```
- 상속이 되는 의미는 is 관계이다.
```
Student is People이 true 인 관계이다. 
(자식)	   (부모)
```