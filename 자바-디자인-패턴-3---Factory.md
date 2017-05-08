## 자바 디자인 패턴 3 - Factory


#### 1. Factory method 패턴은...

factory는 공장이죠. 객체를 막 찍어내는 놈입니다. 객체 선언은 보통 new 객체() 이런식으로 하죠. factory는 내부에서 그런 일을 해줍니다.<br />
즉, factory를 가져다가 쓰는 부분에서는 new 객체와 같은 식으로 변수를 선언할 필요가 없습니다.<br />
Abstract class나 인터페이스에 대해서 다양한 하위 구현체가 있을 경우에 사용하면 좋습니다. 사용법은 Factory.create와 같이 됩니다.

#### 2. 예제

```java

public interface Animal {
	public void printDescription();
}

public class AnimalFactory {
	
	public static Animal create(String animalName){
		
		if(animalName == null){
			throw new IllegalArgumentException("not null");
		}
		
		if(animalName.equals("소")){
			return new Cow();
		}else if(animalName.equals("고양이")){
			return new Cat();
		}else if(animalName.equals("개")){
			return new Dog();
		}else{
			return null;
		}
	}
	
	public static void main(String[] args) {
		Animal an = AnimalFactory.create("소");
		an.printDescription();
		Animal an1 = AnimalFactory.create("고양이");
		an1.printDescription();
		Animal an2 = AnimalFactory.create("개");
		an2.printDescription();
	}
	
}

public class Cat implements Animal{

	@Override
	public void printDescription() {
		System.out.println("고양이");
	}

}

public class Cow implements Animal{

	@Override
	public void printDescription() {
		System.out.println("소우");
	}

}

public class Dog implements Animal{

	@Override
	public void printDescription() {
		System.out.println("강아지");
	}

}

```
#### 3. 유용성

Animal a1 = AnimalFactory.create("소"); 와 같은 코드에서 a1이 Cow라는 것을 신경쓰지 않겠다는 겁니다.<br />
정확히 어떤 클래스의 인스턴스인지 신경쓰지 않고 구현할 수 있는 장점이 있습니다.

### 4. JAVA API에 있는 Factory Method

Factory 패턴의 중요한 특징 중 하나는 Factory에서 리턴할 때는 매번 객체를 새로 만들지 않을 수도 있다는 것이다.<br />
Factory method라고 하면, factory의 인스턴스를 만들어서 쓰는 방식입니다.
