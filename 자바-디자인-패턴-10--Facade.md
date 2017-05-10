## 자바 디자인 패턴 10 - Facade


#### 1. Facade 패턴은...

여러가지 복잡한 것들을 하나로 간주해서 편하게 다루는 방법입니다.<br />
예를 들어, 우리가 흔히 자동차라고 하는 물건은 바퀴,엔진,오디오,사이드 미러 등등으로 이루어져있지만 우리는 그냥 다 자동차라고 생각하는게 편합니다. 차안에서 음악을 듣고 싶으면, 그냥 오디오를 켜면 됩니다. 차량에 내장된 오리오라는 것을 굳이 명확히 하기는 귀찮죠.

#### 2. 예제

```java

public class TV {

	private boolean turnedOn = false;

	public void turnOn() {
		turnedOn = true;
		System.out.println("티비 켬");
	}

	public void turnOff() {
		turnedOn = false;
		System.out.println("티비 끔");
	}

	public boolean isTurnedOn() {
		return turnedOn;
	}

}

public class Audio {
	
	private boolean playing = false;

	public void play() {
		playing = true;
		System.out.println("음악을 연주.");
	}

	public void stop() {
		playing = false;
		System.out.println("음악을 멈춤");
	}

	public boolean isPlaying() {
		return playing;
	}
}

public class Light {
	
	private int lightness = 0;

	public int getLightness() {
		return lightness;
	}

	public void setLightness(int lightness) {
		System.out.println("밝기를 " + lightness + "로 변경.");
		this.lightness = lightness;
	}
}

public class Home {

	private Audio audio;
	private Light light;
	private TV tv;

	public Home(Audio audio, Light light, TV tv) {
		this.audio = audio;
		this.light = light;
		this.tv = tv;
	}

	public void enjoyTv() {
		System.out.println("==불을 밝게하고 TV보기");
		light.setLightness(2);
		tv.turnOn();
	}

	public void enjoyMusic() {
		System.out.println("==불을 약간 어둡게하고 음악듣기");
		light.setLightness(1);
		audio.play();
	}

	public void goOut() {
		System.out.println("==TV끄고, 음악도 끄고, 불도 끄고 외출하기.");
		if (tv.isTurnedOn()) {
			tv.turnOff();
		}
		if (audio.isPlaying()) {
			audio.stop();
		}
		light.setLightness(0);
	}

}

public class Test {
	public static void main(String[] args) {
		
		TV tv = new TV();
		Audio audio = new Audio();
		Light light = new Light();
		
		Home home = new Home(audio, light, tv);
		
		home.enjoyTv();
		home.enjoyMusic();
		home.goOut();
	}
}

```

Test클래스에서는 TV, Audio, Light 등의 클래스의 인스턴스를 가지고 있긴하지만,Home을 생성하는 용도 외에는 사용하지 않습니다.<br />
TV나 Audio 등이 저차원 클래스라면, Home은 저차원 클래스를 감싸고 있는 고차원 클래스입니다.실질적인 저차원 클래스들의 조합은 바로 고차원 클래스인 Home클래스가 담당합니다.클라이언트인 Test클래스는 고차원 클래스만 신경씁니다.

#### 3. Facade의 특징

예제에서 굳이 TV, Light, Audio라는 클래스를 만들지 않고, Home 클래스 안에다가 기능을 다 넣을 수도 있었습니다.
그런데, TV가 꼭 Home에 종속되어야 할까요? 요즘은 핸드폰으로도 TV보는 세상인데요.<br />
Facade 패턴을 사용하면 최소 단위로 클래스를 설계할 수 있습니다.물론, 지나치게 잘게 쪼개는 것도 그다지 바람직하진 않습니다. 코드를 다른데에 복사해서 사용하지 않는 선 정도에서 클래스를 분리시키면 될 것 같습니다.
