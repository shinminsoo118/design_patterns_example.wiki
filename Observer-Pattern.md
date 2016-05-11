##### 옵저버 패턴의 정의

옵저버 패턴에서는 한 객체의 상태가 바뀌면 그 객체에 의존하는 다른 객체들한테 연락이 자동으로 갱신되는 방식으로 일대다(one to many)
의존성을 정의한다.

한 객체의 상태가 바귀면 그 객체에 의존하는 다른 캑체들에게 연락이 간다.

##### 옵저버 패턴의 조건

1)옵저버 패텐에서 상태를 저장하고 있는 것은 주제 객체다.옵저버는 이 상태를 사용은 하지만 반드시 가지고 있어야 하는것은 아니다. 되도록이면 서로간에 결합도는 떨어뜨리고 상태를 통하여 옵저버가 주제에 의존적인 성질을 가지게 한다.

2)첫째도 느슨한 결합 둘째도 느슨한 결합 아주 일반적인 상식이다.
객체간의 결합도가 높아질수록 수정 유지보수는 아주 힘든 작업이 된다.(스트레티지 패턴에서 상속 보다는 위임을 쓰면서 메소드만 가진 객체를 분리 하였듯이(인터페이스) 그래서 MVC패턴도 그렇지만 일단 객체간의 결합도는 낮추는게 일반론이다.

```java
public interface Subject{
    public void registerObserver(Observer o);
    public void removeObserver(Observer o);
    public void nogiflyObservers();
}

public interface Observer{
    public void update(float temp,float humidity,float pressure);
}

public interface DisplayElement{
    public void display();
}

```
```java
import java.util.*;

public class Weatherdata implements Subject{
    private ArrayList observers;

    public WeatherData(){
        observers = new ArrayList();
    }

    
}



```