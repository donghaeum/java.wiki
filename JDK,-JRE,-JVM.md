## JDK

* **JDK(Java Development Kit)** 란 Java 개발을 위한 도구(Kit) 입니다. 

* Java Compiler(Javac), Java Virtual Machine(JVM), 각종 Java Libary 등을 포함하고 있어서 

  Java 개발을 위한 필수 도구(Kit) 입니다. 

* JDK는 JRE를 포함하고 있습니다. (JDK 설치 시 JRE도 설치된다.)
----
  * [**openjdk-github**](https://github.com/ojdkbuild/ojdkbuild)

  * [**openjdk-java**](https://jdk.java.net/java-se-ri/8)

  * [**oraclejdk**](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)

## JRE

* **JRE(Java Runtime Environment)** 란 Java 실행 환경입니다. 

*  Java 파일 실행을 위한 환경이며 JVM이 실행되도록 도와 주는 역할을 합니다. 
  
*  만약 자바 개발이 필요없고 실행만을 원한다면 JRE만 설치하고 Java 파일을 실행하면 됩니다. 
  
  (JRE 설치 시  JVM도 설치된다.)

## JVM

* **JVM(Java Virtual Machine)** 이란 사용자가 Java 파일을 생성한 후 
  
  JDK의 컴파일을 거쳐 바이트코드(.class)가 되어 JVM을 거치면 
  
  컴퓨터가 사용할 수 있는 기계언어로 변경해주는 역할을 합니다.
----
### Path 설정

* `C:\Program Files\ojdkbuild\java-1.8.0-openjdk-1.8.0.232-2\bin` -> JAVA_HOME 으로 저장

* Path 에 `%JAVA_HOME%\bin` / `%JAVA_HOME%\jre\bin` 추가

