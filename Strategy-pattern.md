```java
public class Main {
	public static void main(String[] args) {
		
		GameCharacter character = new GameCharacter();
		
		character.attack();
		character.setWeapon(new Sword());
		character.attack();
		character.setWeapon(new Knife());
		character.attack();
		character.setWeapon(new Axe());
		character.attack();
	}
}
```

```java
public class GameCharacter {
	
	private Weapon weapon;
	
	public void setWeapon(Weapon weapon){
		this.weapon = weapon;
	}
	
	public void attack() {
		if(weapon == null){
			System.out.println("맨손 공격");
		}else{
			weapon.attack();
		}
	}
}
```

```java

public interface Weapon {
	
	public void attack();
}
```

```java

public class Knife implements Weapon{

	@Override
	public void attack() {
		// TODO Auto-generated method stub
		System.out.println("칼 공격");
	}

}

```
```java
public class Sword implements Weapon{

	@Override
	public void attack() {
		// TODO Auto-generated method stub
		System.out.println("검 공격");
	}

}
```
```java
public class Knife implements Weapon{

	@Override
	public void attack() {
		// TODO Auto-generated method stub
		System.out.println("칼 공격");
	}

}
```
```java
public class Axe implements Weapon {

	@Override
	public void attack() {
		System.out.println("도끼 공격");
	}

}
```