```java
package com.observer.pattern;

public interface AlarmListener {
	public void alarm(SensorSystem sensorSystem);
}


```
```java
package com.observer.pattern;

import java.util.Enumeration;
import java.util.Vector;

public class SensorSystem {
	private String alarmSource;
	private int level = 0;
	@SuppressWarnings("rawtypes")
	private Vector listeners = new Vector();

	@SuppressWarnings("unchecked")
	public void register(AlarmListener al) {
		listeners.addElement(al);
	}

	public void giveThealarm(String alarmSource, int level) {
		this.alarmSource = alarmSource;
		this.level = level;
		notifyObservers();
	}

	@SuppressWarnings("rawtypes")
	public void notifyObservers() {
		for (Enumeration e = listeners.elements(); e.hasMoreElements();)
			((AlarmListener) e.nextElement()).alarm(this);
	}

	public int getLevel() {
		return level;
	}

	public String getAlarmSourceName() {
		return alarmSource;
	}
}

```
```java
package com.observer.pattern;

public class Lighting implements AlarmListener{

	@Override
	public void alarm(SensorSystem sensorSystem) {
		System.out.println(sensorSystem.getLevel() + "만큼 불들을 켠다.");
		System.out.println(sensorSystem.getAlarmSourceName() + "쪽의 불들을 반드시 킨다.");
	}
	
}

```
```java
package com.observer.pattern;

public class Buzzer implements AlarmListener{

	@Override
	public void alarm(SensorSystem sensorSystem) {
		System.out.println(sensorSystem.getLevel() + "만큼 경보음을 발생한다.");
		System.out.println(sensorSystem.getAlarmSourceName() + "쪽의 경보장치 볼륨을 최대한 높인다.");
	}

}

```
```java
package com.observer.pattern;

public class CapCall implements AlarmListener{

	@Override
	public void alarm(SensorSystem sensorSystem) {
		System.out.println(sensorSystem.getLevel() + "만큼 경보발생 경찰에 알린다.");
		System.out.println(sensorSystem.getAlarmSourceName() + "쪽의 경보장치 볼륨을 최대한 높인다.");
	}

}

```

```java
package com.observer.pattern;

import java.util.Vector;
import java.util.Enumeration;

public class ObserverDemoAfter {
	public static void main(String[] args) {
		SensorSystem so = new SensorSystem();
		
		so.register(new Buzzer());
		so.register(new Lighting());
		so.register(new CapCall());
		
		so.giveThealarm("대문", 4);
	}
}

```