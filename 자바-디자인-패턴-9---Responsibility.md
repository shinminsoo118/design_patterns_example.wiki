## 자바 디자인 패턴 9 - Responsibility 


#### 1. Chain of Responsibility 패턴은...
오션스 일레븐과 같은 류의 영화를 보신 적이 있죠? 전문가들이 몇 명 있습니다. 그러나, 그 전문가들은 할 수 있는 일이 극히 제한되어 있습니다.<br />
예를 들어, 해커가 격투에 능하진 않습니다.해커는 단지 해킹에만 능합니다. 그들은 각각의 할 수 있는 일들이 제한적이지만, 모여있으면 세상만사 다 해결합니다.각각의 전문가들이 자기가 할 수 있는 일만 하면 되거든요.<br />
만약에 그들 모두가 해결할 수 없는 문제가 발생하면... 오션스 투엘브가 되고,오션스 써틴이 되고 하면 됩니다.또 영입하면 되죠.<br />
Chain of Responsibility 패턴에서는 문제 해결사들이 한줄로 쫙 서있다가 문제가 들어오면, 가지가 해결할 수 있으면 해결하고, 안되면 다음 해결사에게 문제를 넘겨버립니다.

#### 2. 예제

```java

public abstract class Expert {
	
	private Expert next;
	protected String expertName;

	public final void support(Problem p) {
		if (solve(p)) {
			System.out.println(expertName + "이(가) " + p.getProblemName() + "을(를) 해결해 버렸네.");
		} else {
			if (next != null) {
				next.support(p);
			} else {
				System.out.println(p.getProblemName() + "은(는) 해결할 넘이 없다.");
			}
		}
	}

	public Expert setNext(Expert next) {
		this.next = next;
		return next;
	}

	protected abstract boolean solve(Problem p);
}

public class Problem {
	
	private String problemName;
	
	public Problem(String name){
		this.problemName = name;
	}
	
	public String getProblemName(){
		return problemName;
	}
}

public class Fighter extends Expert{
	
	public Fighter(){
		this.expertName = "격투가";
	}

	@Override
	protected boolean solve(Problem p) {
		return p.getProblemName().contains("깡패");
	}

}

public class Hacker extends Expert{
	
	public Hacker(){
		this.expertName = "해커";
	}
	
	@Override
	protected boolean solve(Problem p) {
		return p.getProblemName().contains("컴퓨터");
	}

}

public class Casanova extends Expert{

	public Casanova(){
		this.expertName = "카사노바";
	}
	
	@Override
	protected boolean solve(Problem p) {
		return p.getProblemName().contains("여자") || p.getProblemName().contains("여성");
	}

}

public class Test {
	public static void main(String[] args) {

		Problem[] problem = new Problem[5];

		problem[0] = new Problem("덩치 큰 깡패");
		problem[1] = new Problem("컴퓨터 보안장치");
		problem[2] = new Problem("까칠한 여자");
		problem[3] = new Problem("날렵한 깡패");
		problem[4] = new Problem("폭탄");

		Expert fighter = new Fighter();
		Expert hacker = new Hacker();
		Expert casanova = new Casanova();

		fighter.setNext(hacker).setNext(casanova);
		for (Problem problems : problem) {
			fighter.support(problems);
		}
	}
}

```

등장인물들은 전부 테스트 클래스에 있습니다. 5개의 문제점들이 있고,3명의 전문가들이 있죠. 테스트 클래스에서는 어떤 전문가가 어떤 문제를 해결하는 지는 관심 없습니다. 문제는 해결만 되면 된다가 클라이언트인 테스트 클래스의 입장입니다.

Expert 클래스는 마치 Decorator 패턴처럼 Expert를 멤버 변수로 가지고 있습니다. 그러나 Decorator와는 달리 그 값이 null일 수 있습니다.<br />
다음 전문가가 없을 수도 있는 거죠. 위의 코드에서는 casanova가 마지막 전문가입니다. 즉, casanova는 next라는 변수 값이 null입니다.<br />
일반적인 setNext 메소드들은 리턴 타입이 void인데, 여기서는 리턴 타입이 Expert입니다. 예제코드처럼 전문가 그룹을 연결시키는 코드를 한줄로 만들기 위해서입니다. 만약 리턴 타입이 void였다면, 황토색 부분은 아래와 같이 두줄로 바뀔 것입니다.<br />
fighter.setNext(hacker); <br />
hacker.setNext(casanova); <br />
Expert 클래스의 support()가 하는 일은 자기가 해결할 수 있으면 하고, 못하면 다음 전문가한테 넘기고,떠넘길 다음 전문가가 없으면, 못한다고 생떼를 쓰는 겁니다.내부적으로 solve()메소드를 호출합니다.<br />
solve()는 각각의 개별 클래스별로 자기가 해결 가능한지 불가능한지를 판단하는 메소드입니다.당연히 구체적으로 기술해야 하므로 하위 객체에 떠 넘깁니다.


