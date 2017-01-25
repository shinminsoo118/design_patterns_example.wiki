## 자바 디자인 패턴 2 - Adapter


#### 1. Adapter 패턴은...

이미 구현되어 있는 코드가 있는데, 둘이 연결 좀 시켜주고 싶을때가 있죠.어던 쫗은 메소가 있는데, 인자로 A라는 형식을 받습니다.<br />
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

#### 3. Iterator관련 interface
