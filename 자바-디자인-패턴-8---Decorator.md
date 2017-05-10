## 자바 디자인 패턴 8 - Decorator


#### 1. Decorator 패턴은...

기존에 구현되어 있는 클래스에 기능을 추가하기 위한 패턴입니다. 기존에 있던 클래스를 상속하여 만들기 때문에 기존 클래스와 사용법이 크레 다르지는 않습니다.

#### 2. 예제

```java

public class Decorator {
	
	public String getMerong(){
		return "merong";
	}
	
}

public class ChildDecorator extends Decorator{
	
	private Decorator decorator;
	
	public ChildDecorator(Decorator decorator){
		this.decorator = decorator;
	}
	
	@Override
	public String getMerong(){
		return "@" + decorator.getMerong() + "@";
	}
	
}

public class Test {
	
	public static void main(String[] args) {
		Decorator decorator = new Decorator();
		System.out.println(decorator.getMerong());
		Decorator child = new ChildDecorator(decorator);
		System.out.println(child.getMerong());
		Decorator child2 = new ChildDecorator(child);
		System.out.println(child2.getMerong());
		
	}
}

```
데코레이터 패턴ㅇ데서 상위클래스(Decorator)와 하위클래스(ChildDecorator)와의 관계를 알아봅시다.<br />
첫째, 하위 클래스는 상위클래스의 형식을 멤버변수로 가집니다.ChildDecorator는 Decorator를 멤버변수로 받습니다.<br />
일반적으로 생성자의 인자로 받아서 멤버변수로 세팅을 합니다. 별도의 setter를 가지는 경우는 거의 없습니다.<br />
둘째, 하위 클래스는 상위클래스를 상속받아 상위클래스의 메소드를 이용합니다. 하위 클래스의 getMerong()이라는 메소드는 상위 클래스의 getMerong()을 오버라이드 하지만, 내부적으로 상위클래스의 getMerong()을 사용하고 있습니다.

#### 3. Decorator가 일반적인 상속과 다른점
Decorator는 메소드의 확장 개념입니다. 멤버 변수로 받은 객체의 메소드를 이용하여 그 메소드를 확장하는 것입니다.