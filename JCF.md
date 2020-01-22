## JCF (Java Collection Framework)

- 자료 구조
- 데이터를 구조적으로 정리하는 방법
```
				     << collection >>

		<Set> 계열		<List> 계열		<Map> 계열
		  순서 X	          순서 O	 key, value가 한 쌍으로 존재
		  중복 X		  중복 O		 key 중복 X
							key로 가져오면, value가 리턴된다.

		HashSet			ArrayList		 HashMap
		XxxSet			LinkedList		 XxxMap
		 ...			Vector
```

### Vector / ArrayList

- vector는 동기화 되어있는 list 자료구조

- ArrayList는 비동기화 되어있는 list 자료구조

동기화는 vector라는 그릇에 데이터를 저장할때 다른 사람이 접근 못하게 막고 데이터를 처리하는 형태

비동기는 ArrayList라는 그릇에 데이터를 저장할 때 다른사람이 접근해서 데이터가 깨질수도 있음.

동시에 여러사람이 하나의 데이터에 접근할 수 있는 경우가 생기면 vector를 사용하는 것이 더 좋음