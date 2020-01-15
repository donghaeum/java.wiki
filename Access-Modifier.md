### 접근제한자(access modifier)

* `private	-` : 같은 클래스 내에서만 접근 가능

* `(default)`	  : 같은 패키지 내에서만 접근 가능

* `protected	#`: 상속 O public, 상속 X default

* `public		+` : 모든 곳에서 접근이 가능

```
package com.medici.testa;
public class A(
	private in money = 10;
	public void sendMoney(){
		System.out.println("돈을 보냈습니다.");
	}
)
```
```
package com.medici.testb;
public class B(
	int money2 = 20;
	void getMoney(){
		System.out.println("돈을 받습니다.")
	}
)
```