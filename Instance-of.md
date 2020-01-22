## Instance of 연산자

- 객체가 어떤 인스턴스를 가지고 있는지 판별하는 연산자

- reference변수 instanceof 타입 : reference 변수가 타입의 인스턴스가 맞는가?
```
public void process(People p){
	if(p instanceof Teacher){
		System.out.println("선생님 입니다.")
	}else if(p instanceof Student){
		System.out.println("학생 입니다.")
	}else if(p instanceof People){
		System.out.println("직원 입니다.")
	}
}
```

- 인스턴스 비교를 할 때 부모타입의 인스턴스인지를 먼저 비교하면 안되고, 자식의인스턴스인지를 비교하고 맨 마지막에 부모의 인스턴스를 비교해야 한다.

- 그렇지 않으면 자식 타입으로 비교가 되지 않는다.