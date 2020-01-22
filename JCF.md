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