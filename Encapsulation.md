### 은닉성(encapsulation)

- member field private, member method public
```
class People{
	private in age;
	public void setAge(int age){
		this.age = age;
	}
	public int getAge(){
		return age;
	}
}
```
```
class Main{
	public static void main(String[] args){
		People p = new People();
		p.age = 10; // X
		p.getAge(); // O
	}
}
```
