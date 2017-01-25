## 자바 디자인 패턴 1 - Iterator


#### 1. iterator패턴은...

프로그래밍을 하다보면, array나 List,Set,Map과 같은 애들을 많이 씁니다. 특징은 어떤 데이터들의 집합체라는 겁니다.<br />
원래 집합체란 게 속에 뭐가 들었나? 중요하죠.그래서 집합체들을 다룰 때는 애들이 가지고 있는 개별 원소에 대해서 이런 저런 작업들을 할 일이 많습니다. <br />
iterator를 쓰게 되면, 집합체와 개별 원소들간에 분리시켜 생각할 수가 있습니다. 심지어는 그 집합체가 어떤 클래스의 인스턴스인지조차 신경쓰지 않아도 됩니다.

#### 2. 예제
```java
public class MagicianList implements Iterable<String> {
	private List<String> list = new ArrayList<String>();

	public void add(String name) {
		list.add(name);
	}

	public Iterator<String> iterator() {
		return new Iterator<String>() {
			int seq = 0;

			public boolean hasNext() {
				return seq < list.size();
			}

			public String next() {
				return list.get(seq++);
			}

			public void remove() {
				throw new UnsupportedOperationException();
			}
		};
	}

	public static void main(String[] arg) {
		MagicianList magicians = new MagicianList();
		magicians.add("이은결");
		magicians.add("Kevin parker");
		magicians.add("David Blaine");

		Iterator<String> iterator = magicians.iterator();
		while (iterator.hasNext()) {
			String element = iterator.next();
			System.out.println(element);
		}
	}
}
```

먼저, main함수의 magicians의 원소를 뽑아내는데, magicians라는 변수를 전혀 쓰지 않습니다.<br />
물론, 내부적으로 iterator라는 변수가 magicians와 관계를 유지해주고 있긴합니다. 일단 iterator를 가지고 온 후에는 데이터 집합체가 뭐냐에 신경을 쓸 필요가 없어진 거죠. iterator만 가져오면, 걍 hasNext(),next()만 가지고 반복하면서 원소들에 대해서 처리를 하면 됩니다.<br />

#### 3. Iterator관련 interface

java.util.Iterable 이란 넘을 구현하고 있습니다. 고놈한테는 Iterator<E> iterator()라는 메소드 한개만 있습니다. 이 클래스는 무슨무슨 집합체 데이터를 가지고 있으니, iterator로 원소들을 쓸 수 있도록 제공하겠다는 거죠.

java.util.Iterator 클래스의 hasNext() 다음 구성 요소가 있냐고 물어봅니다. next()는 그 요소를 뽑아옵니다. remove() 요소를 제거 합니다. 요기서 한가지 짚고 넘어가야 할 것은 시퀀스는 hasNext()가 아니라 next()에서 증가시켜야 한다는 것입니다. 좀 비상식적인 얘기긴 합니다만,hasNext()를 호출하고 또 호출하는 일이 발생할 수도 있기 때문이죠.