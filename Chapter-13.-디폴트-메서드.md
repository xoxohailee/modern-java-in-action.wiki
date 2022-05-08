## TL;DR
* 자바8부터 인터페이스 내에서 구현한 메서드인 디폴트 메서드를 사용할 수 있다.
* 디폴트 메서드를 사용하면 인터페이스의 수정이 용이해시고, 코드의 재사용성이 높아지며 인터페이스 내 메소드의 의미가 명확해진다.
* 여러 인터페이스를 상속하면서 각 인터페이스에서 동일한 메소드 시그니처를 가지는 디폴트 메서드를 사용할 경우, 세가지 해결 규칙에 따라 어떤 메소드가 호출될지 정해진다.
 
## 1. 디폴트 메서드 소개

* 디폴트 메서드
  * 인터페이스에 선언되어있는 추상메서드가 아닌 메서드

```java
public interface Sized{
  int size();
  default boolean isEmpty(){
    return size()==0;
  }
}
```

* 장점 : 인터페이스에 새로운 메서드를 추가하기가 쉽다
  * 기존 : abstract method - 인터페이스가 수정되면 그 인터페이스를 상속받는 클래스들이 모두 수정되어야했음

* 디폴트 메서드를 인터페이스에 추가함으로써 소스 호환성을 유지할 수 있다.



## 2. 디폴트 메서드 활용 패턴

### 1. 선택형 메서드

* 인터페이스 상속을 위해 기능이 없는 빈 메서드를 구현(=Override)하지 않아도 된다.
* ex) Iterator 인터페이스 - remove 메서드

### 2. 동작 다중 상속

* 동작 다중 상속 : 하나의 클래스가 여러 인터페이스에서 기능 상속 가능
  * 자바에서 클래스는 한 개의 다른 클래스만 상속할 수 있지만 인터페이스는 여러개 구현할 수 있다.
* 코드의 재사용이 용이해짐

* 자바8에서는 인터페이스가 디폴트 메소드 구현을 포함할 수 있으므로 클래스는 여러 인터페이스에서 동작을 상속받을 수 있다.

* 여러 인터페이스 상속 시에 구현이 필요한 메서드와 필요하지 않은 메서드를 구분할 수 있다.

* 인터페이스 조합

  * 하나의 클래스가 여러 인터페이스를 구현하면서 인터페이스로부터 상속받은 다양한 디폴트 메서드를 직접 호출 할 수 있다.
  * 클래스에서 원하는 기능의 인터페이스들을 선택하여 별도의 수정 없이 인터페이스들의 디폴트 메서드를 사용할 수 있다.

  ```java
  public interface Moveable{
    int getX();
    void setX(int x);
    
    default void move(int distance){
      set(getX() + distance);
    }
  }
  
  public interface Resizable{
    int getWidth();
    int setWidth();
    
    default void setRelativeSize(int x){
      .....
    }
  }
  
  public class Monster implements Moveable, Resizeable{
  }
  
  public void static main(String args[]){
    Monster m = new Monster();
    m.move(180);
    m.setRelativeSize(10);
  }
  ```

  

#### 주의 사항

* 필요한 하나의 메서드를 재사용하려고 거대한 클래스를 상속받는것은 옳지 않음
* 델리게이션 : 멤버 변수를이용해서 클래스에서 필요한 메서드를 직접 호출하는 메서드를 작성하는 것이 좋다
  * ex. final로 선언된 클래스
  * 다른 클래스가 이 클래스를 상속받지 못하게 함으로써 원래 동작이 바뀌질 않길 원하기 때문이다
* 인터페이스도 필요한 기능만 포함하도록 최소한으로 유지해야한다.



## 3. 해석 규칙

* 같은 디폴트 메서드 시그니처를 가지는 여러개의 인터페이스를 상속받았을 때 우선 순위 규칙

```java
public interface A{
  default void hello(){...};
}

public interface B extends A{
  default void hello(){...};
}

public class C implements B,A{
  public static void main(String... args){
    new C().hello();
  }
}
```



### 1. 세가지 해결 규칙

1. 클래스가 항상 우선된다. 클래스나 슈퍼클래스에서 정의한 메서드가 디폴트 메서드보다 우선권을 갖는다.
2. 1번을 제외한 상황에서는 상속 관계를 갖는 두 인터페이스 중에서 서브 인터페이스가 우선. -> B
3. 여전히 디폴트 메서드의 우선순위가 결정되지 않았다면, 여러 인터페이스를 상속받는 클래스가 명시적으로 디폴트 메서드를 오버라이드하고 호출해야한다.
   * 개발자가 직접 클래스에서 사용하려는 인터페이스의 디폴트 메서드를 명시적으로 선택해야한다.
   * X.super.m(...)
     * X는 호출하려는 메서드 m의 슈퍼인터페이스

```java
public interface A{
  default void hello(){...};
}

public interface B extends A{
  default void hello(){...};
}
public interface C extends A{
  default void hello(){...};
}
public class D implements B,C {
  public static void main(Stirng... args){
    new D().hello(); //컴파일 에러
    //B.super.hello(); // B의 hello() 호출
    //C.super.hello(); // C의 hello() 호출
  }
}

```



### 2. 다이아몬드 문제

* 세가지 해결 규칙을 적용하면 해결 가능하다