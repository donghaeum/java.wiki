member field에 값을 선언하지 않으면 참조 타입은 null로 초기화가 되고, 기본 타입은 기본 타입의 기본값으로 초기화가 된다.
```
class A(
	int sum; // member field, 전역 변수
		 // sum = 0;
	)
```