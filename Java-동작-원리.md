## Java 동작 원리

* **One source multi-use**
  * 하나의 소스를 만들면 플랫폼에 상관없이 똑같은 결과를 얻을 수 있다.
  * 플랫폼(Operating System, os)

* 컨셉 - 가전기기 통합 oak 코드명으로 제작이 되었다.

* 플랫폼 독립적인 프로그래밍이다.

* Sum Micro Systems -> Oracle

* 만든 사람 : James Gosling


  <img width=400 src=https://base.imgix.net/files/base/ebm/electronicdesign/image/2019/03/electronicdesign_5561_hof_gosling_595x335.png>



----
### 함수형 프로그래밍(functional programming) 지원[JDK8/JDK1.8]

- 람다식

    - filtering

    - mapping

    - 집계

- 변수 값이 변하지 않고 처리된다.

- 한방향으로 진행된다.

- 대용량 데이터 처리를 하기위해서

- multi threading을 사용할 수 있다.

----
### **HelloWorld 만들기** 


* HelloWorld.java 파일을 만들고

* javac HelloWorld.java -> HelloWorld.class 실행파일(Bytecode)

* 실행 java HelloWorld(.class)

----

### Jar (Java Archive)

- java로 만들어진 프로그램을 압축해서 라이브러리 형태로 사용할 수 있다.

- 다른 사람들에게 배포해서 사용하게 할 수 있다.

- jar파일을 만들어서 export(외부로 배포하거나)

- jar파일을 만들어서 import(library로 사용)할 수 있다.

----

### 주석

- // : 한줄 주석

```java
// sample text
// sample text
```

- /* */ : 여러줄 주석
```java
/*
 * sample text
 * 
 * sample text
 * 
 * sample text
 * sample text
 */
```

- /** */ : API Document 만들 때 사용되는 주석
```java
/**
 * sample text
 * sample text
 * sample text
 */
```