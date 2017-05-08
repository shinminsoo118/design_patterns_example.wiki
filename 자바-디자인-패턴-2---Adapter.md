## 자바 디자인 패턴 2 - Adapter


#### 1. Adapter 패턴은...

이미 구현되어 있는 코드가 있는데, 둘이 연결 좀 시켜주고 싶을때가 있죠.어떤 좋은 메소드가 있는데, 인자로 A라는 형식을 받습니다.<br />
근데, 이미 구현되어 있는 코드에는 B라는 형식으로 구현되어 있습니다. 이럴 대, B를 A의 형식으로 바꿔주면 좋은 메소드를 써먹을 수 있습니다. Adapter패턴은 어떤 오브젝트를 캐스팅이 불가능한 다른 클래스의 형태로 변환시켜주는 것입니다.

#### 2. 예제

```java
---------------Adapter Class --------------------
package ch02_adapter;

import java.util.Enumeration;
import java.util.Iterator;

public class IteratorToEnumeration implements Enumeration<String>{
    private Iterator<String> iter;
    public IteratorToEnumeration(Iterator<String> iter) {
        this.iter = iter;
    }
    public boolean hasMoreElements() {
        return iter.hasNext();
    }
    public String nextElement() {
        return iter.next();
    }
}

---------------뭔가 훌륭한 method를 가지고 있는 클래스 ------------
package ch02_adapter;

import java.util.ArrayList;
import java.util.Enumeration;
import java.util.List;

public class Test {
    public static void goodMethod(Enumeration<String> enu){
        while (enu.hasMoreElements()) {
            System.out.println(enu.nextElement());
        }
    }
 
    public static void main(String[] args) {
        List<String> list = new ArrayList<String>();
        list.add("이은결");
        list.add("Kevin parker");
        list.add("David Blaine");
        Enumeration<String> ite = new IteratorToEnumeration(list.iterator());
        Test.goodMethod(ite);
   }
}

```

우리가 최종적으로 쓰고자하는 것은 goodMethod입니다. 인자로 Enumeration을 받고 있지요. 그러나 우리가 가지고 있는 것은 iterator입니다.IteratorToEnumeration 클래스는 Iterator를 받아서 Enumeration으로 변경시켜 줍니다.<br />
A 와 B의 형태로 가지는 Adapter는 A를 멤버변수로 가지오 B를 구현합니다.

#### 3. Adapter를 구현하는 방법

위에서 소개된 방법은 구성을 통한 방법 또는 위임을 통한 방법입니다. Adapter 자체는 하는 일이 별로 없습니다. 내부적으로 멤버한테다가 일을 다 떠넘깁니다. 외관상 다른 형태로 변환가능하기 위한 것이지 어떤 일을 직접할려는 것은 아닙니다.

두번째 방법은 상속을 이용하는 방법입니다. A to B로 할 경우 A 와 B를 둘다 구현하는 방법입니다. A 와 B가 둘 다 인터페이거나,하나만 인터페이스일 때는 가능하지만, 둘 다 클래스일 경우에는 불가능하죠. <br />
상속을 쓰는 것은 바람직하지 않습니다. 상속보다는 구성을 이용하라는 원칙에 어긋납니다.

세번째 방법은 Adapter클래스를 만들지 않고 method로 만드는 방법입니다. 다음과 같은 코드는 위에서 구현한 것과 같은 효과를 보여주죠.
```java
   public static Enumeration<String> iteratorToEnumeration(final Iterator<String> iter) {
        return new Enumeration<String>() {
            public boolean hasMoreElements() {
                return iter.hasNext();
            }

            public String nextElement() {
                return iter.next();
            }
        };
    }
```

메소드 안에어 Enumeration의 구현체가 인자로 받은 것을 사용하는데, 이런 경우에는 인자가 final로 정의되어야 하며, 그렇지 않을 경우 컴파일시 문제가 됩니다.<br />
final로 정의한다는 것은 read-only라는 뜻입니다. 주의할 것은 read-only라는게 다른 변수로 할당을 못한다는 것 뿐 내부의 메소드를 호출하지 못한다는 것은 아닙니다.즉 메소드 내부에서 iter = 값을 할당을 못합니다.