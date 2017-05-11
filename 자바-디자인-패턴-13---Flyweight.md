## 자바 디자인 패턴 13 - Flyweight


#### 1. Flyweight 패턴은...

Flyweight는 동일한 것을 굥유해서 객체 생성을 줄여 가볍게 만드는 것입니다. 클래스 별로 factory를 씁니다.그리고 그 factory에서는 자신이 찍어내는 객체들을 관리합니다. 이미 가지고 있는 객체에 대한 요청이 들어왔을 때는 관리하고 있던 객체를 던져주고,가지고 있지 않은 것을 요청하면 새로 객체를 만들어 관리 리스트에 추가시키고 만져줍니다.

#### 2. 예제

```java

public class PersonFactory {
	
	private static Map<String, Person> map = new HashMap<String, Person>();

	public synchronized static Person getPerson(String name) {
		if (!map.containsKey(name)) {
			Person tmp = new Person(name);
			map.put(name, tmp);
		}
		return map.get(name);
	}

	public static class Person {
		private final String name;

		private Person(String name) {
			this.name = name;
		}

		public String getName() {
			return name;
		}
	}
}

public class Test {
	public static void main(String[] args) {
		
		Person p1 = PersonFactory.getPerson("홍길동");
		Person p2 = PersonFactory.getPerson("김말자");
		Person p3 = PersonFactory.getPerson("홍길동");
		
		System.out.println(p1 == p2);
		System.out.println(p1 == p3);
	}
}

```
테스트 코드에서 p1과 p2는 둘다 홍길동이지만 String을 이용해서 객체를 주문합니다. 같은 String으로 객체를 주문했으므로 같은 객체가 리턴합니다. 두번째 요청에서는 새로 생성하지 않습니다. <br />

위에서 관리하라는 클래스는 Person()입니다. Person은 PersonFactory에 의해 관리합니다. 다시 말해 Person()이 Flyweight를 담당하고, PersonFactory가 Flyweight Factory를 담당합니다.

예제에서는 Map을 이용해서 Person의 인스턴스를 관리합니다.(일반적인 Flyweight는 다 Map으로 관리합니다. Map의 key, value가 어떤 클래스로 결정되는지 살펴보죠. value는 당연히 리턴 타입과 같아야 하지만, key를 무엇으로 쓸 것인지는 깊이 생각해봐야 합니다. 역시 HashMap을 사용하고 있으므로, key로 사용할 클래스에는 hasCode()와 equals()가 잘 구현되어있어야 합니다.

PersonFactory에 getPerson() 메소드는 sysnchronized로 처리가 되어 있습니다. HashMap이 아니라 Hashtable를 쓰면, 알아서 sysnchronized가 걸리지만, 그건 Hashtable의 메소드 안에서만 걸린다는 뜻이다. 예제에서 if블럭이 하나의 sysnchronized 블럭에 들어가 있어야 하기 때문에 메소드에 sysnchronized가 걸려 있어야 합니다. Hashtable로 해결해서는 안됩니다. 다시 정리하면, if블럭 안에서 하는 일은 두 단계로 되어 있습니다. 이미 있는 놈인지 체크를 하고 없으면 새로 만듭니다. 이 두단계가 sysnchronized안에 들어가야 한다는 것입니다.

#### 3. Flyweight 추가 사항

Flyweight클래스는 가능하면 생성자를 외부로 공개하지 않는 것이 좋습니다. 몇 가지 방법이 있습니다.<br />
첫째는 위에서 사용한 것처럼 Flyweight Factory에서 내부 클래스로 가지고 있으면서 생성자를 외부로 공개하지 않는 방법입니다.
두번째는 Flyweight의 클래스 선언은 public으로 생성자는 default라고도 합니다.접근자로 선언하고 , Flyweight Factory클래스를 같은 패키지 안에 넣는 방법입니다.