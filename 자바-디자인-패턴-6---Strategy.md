## 자바 디자인 패턴 6 - Strategy


#### 1. Strategy 패턴은...

Template Method 패턴이 상속을 이용해 어떤 구현을 했다면, Strategy패턴은 구성을 이용합니다. Template Method와 마찬가지로 바뀌는 부분과 바뀌지 않는 부분을 나눠서 생각할 수 있습니다.<br />
Template Method가 하위 클래스에서 바뀌는 부분을 처리한다면 Strategy는 바뀌는 부분을 인터페이스로 분리하여 처리합니다. 그 인터페이스의 구현체를 바꿈으로서 로직을 변경하는 것입니다. <br />
또 Template Method와 크게 다른 점은 Template Method에서는 외부로 공개되는 것이 Template Method를 가지고 있는 상위 클래스이지만,인터페이스를 사용하는 클래스입니다.

#### 2. 예제

```java

public interface Seller {
	public void sell();
}

public class CupSeller implements Seller{

	@Override
	public void sell() {
		System.out.println("컵을 팜");
	}
	
}

public class PhoneSeller implements Seller{

	@Override
	public void sell() {
		System.out.println("전화기 팜");
	}

}

public class Mart {
	private Seller seller;
	
	public Mart(Seller seller){
		this.seller = seller;
	}
	
	public void order(){
		seller.sell();
	}
}

public class TestSeller {
	public static void main(String[] args) {
		Seller cupSeller = new CupSeller();
		Seller phoneSeller = new PhoneSeller();
		
		Mart mart1 = new Mart(cupSeller);
		mart1.order();
		Mart mart2 = new Mart(phoneSeller);
		mart2.order();
	}
}

```
테스트 클래스에서는 Seller의 sell()을 호출하지 않습니다. order()를 호출합니다. Seller의 메소드는 외부로 공개되지 않습니다.<br />
Mart클래스가 여기서는 외부로 공개되는 Context가 됩니다. Mart는 멤버 변수로 Seller를 가집니다. Mart에서 가지는 Seller를 바꿔치기함으로써 Mart의 order()에서 실제 실행되는 로직이 달라질 수 있다.

#### 3. Strategy의 유용성

예제에서는 Context 클래스가 한 개의 Strategy 인터페이스만을 가집니다. Seller 외에 여러가지 인터페이스를 가질 수도 있습니다.<br />
예를 들어 만드는 사람,운반하는 사람,파는 사람은 각각 다를 수 있습니다. 예제에서는 코드를 줄이기 위해 파는 사람만 2가지 종류의 클래스를 만들었습니다.<br />
그러나 만드는 사람 인터페이스와 운반하는 사람 인터페이스 등을 만들고 그 구현체 틀을 만들면, 상당히 다양한 로직이 나올 수 있습니다.<br />
만드는 사람의 구현체가 3종류,운반하는 사람의 구현체가 3종류, 파는 사람의 구현체가 3종류라면, 만들어서 운반해서 파는 로직은 27가지가 나옵니다. <br />
이를 상속을 이용한 클래스를 제작하면,27가지의 구현체가 필요합니다. Strategy를 쓰면, 9개의 구현체만 필요하며, 또 인터페이스를 이용한 프로그램이 가능합니다.