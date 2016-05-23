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