## 자바 디자인 패턴 4 - Template

#### 1. Template Method 패턴은..

전체적인 로직에는 큰 차이가 없지만 일부분만 바뀌는 비스무례한 몇 가지 클래스가 있다고 칩시다. <br />
일 부분을 위해서 전체를 새로 작성할 필요는 없지요.Template Method에서는 전반적인 구현은 상위클래스에서 담당하고 부분적인 곳의 구체적인
구현은 하위클래스가 담당합니다.

#### 2. 예제

```java

public abstract class Worker {
	protected abstract void doit();
	
	public final void work(){
		System.out.println("출근");
		doit();
		System.out.println("퇴근");
	}
	
	public static void main(String[] args) {
		Worker designer = new Designer();
		designer.work();
		Worker gamer = new Gamer();
		gamer.work();
	}
}

public class Designer extends Worker{

	@Override
	protected void doit() {
		System.out.println("디자이너 일");
	}

}

public class Gamer extends Worker{

	@Override
	protected void doit() {
		System.out.println("게임중");
	}

}


```

#### 3. Template Method사용시 고려사항

Template Method는 위험성을 어느 정도 내포하고 있습니다. 바로 전체적인 프로세스가 바뀌는 것입니다.<br />
상위 클래스에서 변동이 일어날 경우 하위 클래스가 안전하리라는 보장 할 수 없습니다. 상위 클래스에 abstract method가 하나만 추가되어도 모든 하위 클래스는 변경이 불가피합니다. 나중에 발생하는 작은 변경이 큰 재난을 일으킬 수 잇습니다. 이것은 상속이 가지는 위험성입니다.<br />
그래서 Template Method패턴을 사용할 때는 상위클래스에 대한 심사숙고가 반드시 필요합니다. 일반적으로는 전체적인 프로세스를 담당하는 로직을 final 메소드로 정의하기도 하지만, 프로세스 자체의 변경을 고려해 상속의 여지를 남겨두기 위해 final 메소드로 정의하지 않기도 합니다.<br />
또 한가지는 하위 클래스의 메소드들은 외부에서 직접 호출되지 않고 상위 클래스의 Template Method에서 호출됩니다. 그래서 주로 protected로 선언됩니다. 그런 이유로 외부의 호출과 구체적인 구현체의 메소드가 실행되기까지의 과정을 쉽게 파악하기가 어렵습니다.
문제가 생겼을 때 추적이 어려울 수도 있다는 것이죠.


