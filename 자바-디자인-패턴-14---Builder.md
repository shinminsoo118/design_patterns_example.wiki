## 자바 디자인 패턴 14 - Builder


#### 1. Builder 패턴은...

뭔가가 만들어 지는 과정은 꽤나 복잡할 수가 있습니다. 게다가 그 복잡한 과정이 순서대로 실행되어야 할 때도 있습니다.객체에 생성에 있어서 이런 복잡한 과정들을 분리해 내는 것이 Builder 패턴입니다.

#### 2. 예제

```java

public class Hero {
	
	private String armSource;
	private String legSource;
	private String name;
	
	public Hero(String name){
		super();
		this.name = name;
	}

	public void setArmSource(String armSource) {
		this.armSource = armSource;
	}

	public void setLegSource(String legSource) {
		this.legSource = legSource;
	}
	
	public void showResult(){
		System.out.println(armSource +"로 만든 팔과 " + legSource +"로 만든 다리를 가진 " + name);
	}
}

public interface Builder {
	
	void makeArm();
	void makeLeg();
	Hero getResult();
}

public class BatmanBuilder implements Builder {
	
	private Hero batman;
	
	public BatmanBuilder() {
		batman = new Hero("배트맨");
	}
	
	public void makeArm(){
		batman.setArmSource("돈지랄");
	}
	
	public void makeLeg(){
		batman.setLegSource("돈지랄");
	}
	
	public Hero getResult(){
		return batman;
	}
}

public class Director {
	
	private Builder builder;
	
	public Director(Builder builer){
		this.builder = builer;
	}
	
	public void build(){
		builder.makeArm();
		builder.makeLeg();
	}
	
	public Hero getHero(){
		return builder.getResult();
	}
}

public class Test {

	public static void main(String[] args) {
		
		Builder builder = new BatmanBuilder();
		
		Director director = new Director(builder);
		director.build();
		
		Hero hero = director.getHero();
		hero.showResult();
	}
}


```

Hero라는 클래스가 있습니다. 이 클래스는 그냥 생성자만 호출해서는 아무 쓸모없는 클래스입니다. 이런 저런 정보들이 많이 세팅이 되어야 비로소 쓸만한 객체가 됩니다.(예제에서는 setArmSource()와 setLegSource()와 같은 게 그런 복잡한 세팅 과정이 관여하는 메소드입니다.)<br />
따라서 이 클래스의 객체를 생성하는 과정은 매우 번거롭습니다.이런 번거로운 과정을 Diretor에서 간단하게 build()라는 메소드로 해결을 하려고 합니다. build라는 메소드는 참 간단한 것 같은데, 번거로운 과정을 어떻게 다 커버하느냐는 결국 Builder에 위임해서 해결합니다.<br />
Builder는 비교적 세부적인 사항들을 다룹니다. 이에 비해 Diretor는 좀 더 포괄적인 과정은 다릅니다. 위의 예제의 경우는 Builder는 팔은 어떻게 만들어 지고 다리는 어떻게 만들어지는지 등과 같은 것을 다루며 makeArm(), makeLeg()와 같은 메소드,Diretor는 팔을 만들고 다리를 만들면 대략 Hero 하나 완성시킬 수 있다는 전체적인 로직 과정을 다룹니다. 즉 Diretor는 다른 Hero를 만드는데도 활용할 수 있지만, Builder는 각각의 Hero에 국한됩니다.