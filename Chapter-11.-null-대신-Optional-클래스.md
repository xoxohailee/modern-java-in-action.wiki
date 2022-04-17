# TL;DR

* 기존 null의 한계점을 개선하기 위해 자바 8에서는 java.util.Optional<T> 클래스를 이용하여 값이 있거나 없음을 표현할 수 있다.
* Optional로 값이 없는 상황을 적절하게 처리하도록 강제할 수 있다.
* Optional에 스트림과 비슷한 연산을 수행하는 map, flatMap, filter 등의 메서드를 사용할 수 있다.
* Optional을 이용하면 사용자는 메서드의 시그니처만 보고도 Optional값이 사용되거나 반환되는지 예측할 수 있다.

----



# 1. 기존에 사용하던 null

## 1. null 때문에 발생하는 문제

* 에러의 근원
* 코드를 어지럽힌다 : 중첩된 if문 등
* 아무 의미가 없다
* 자바 철학에 위배된다 : 자바에서 안쓰는 Null포인터를 남긴다
* 형식 시스템에 구멍을 만든다 : 모든 참조 형식에 null을 할당할 수 있다. 시스템의 다른 부분으로 null 퍼졌을때, 애초에 null이 어떤 의미로 사용되었는지 알 수 없다.



## 2. 기존의 Null 처리로 인해 발생할 수 있는 문제

### 1. 변수마다 not null check를 하면 발생할 수 있는 문제

* 변수 접근 시 마다 if not null check가 추가되면서 코드 들여쓰기 수준이 증가한다.
  * 코드의 구조가 엉망이 되고 가독성도 떨어진다

### 2. 변수마다 if null ~ return 블록을 넣으면 발생할 수 있는 문제

* 중첩 if 블록을 없애 코드 들여쓰기 수준은 감소한다
* 메서드 하나에 여러개의 return문이 생기므로 유지보수하기 어렵다
* 오타등의 실수에 취약하다

-> 결론 : null로 값이 없다는 사실을 표현하는 것은 좋은 방법이 아니다



## 3. 다른 언어에서는 무엇을 사용하나

* Groovy : safe navigation operator
* Haskel : Maybe
* Scala : Option[T]



# 2. Optional 클래스 소개

## 1. Optional 클래스 소개

* 자바8 : java.util.Optional<T>

  * 선택형값을 캡슐화하는 클래스
  * 값이 있음 : 값을 감싼다
  * 값이 없음 : Optional.empty 메서드로 Optionaldmf 반환
  * Optional.empty() : Optional의 특별한 싱글턴 인스턴스를 반환 -> NPE 발생 안함

* 값이 없을 수 있음을 명시적으로 보여줌

* Optional이 아닌 경우 = 값이 없으면 안됨

* **값이 없으면 안되는 경우에만 NPE 발생**

  * 데이터에 문제가 있는것인지 알고리즘의 버그인지 명확하게 구분 가능

* 모든 null 참조를 Optional로 대치하는 것은 바람직하지 않다.

* Optional의 역할 : 더 이해하기 쉬운 API를 설계하도록 돕는 것

  

## 2. Optional 적용 패턴

* Optional을 실제로 어떻게 활용할 수 있을까?



### 1. Optional 객체 만들기

#### 방법 1. 빈 Optional

* Optional.empty() 사용

  ``Optional<Car> optCar = Optional.empty();``

#### 방법 2. null이 아닌 값으로 Optional 만들기

* Optional.of 사용

  ``Optional<Car> optCar = Optional.of(car);``

* car가 null이라면 즉시 NPE 발생

#### 방법 3. null값으로 Optional 만들기

* Optional.ofNullable 사용

  ``Optional<Car> optCar = Optional.ofNullable(car);``

* car가 null이면 빈 Optional 객체가 반환된다.



### 2. map으로 Optional의 값을 추출하고 변환하기

#### if not null check

* Optional은 map 메서드를 지원

* Optional이 값을 포함하면 map의 인수로 제공된 함수가 값을 ㅏㅂ꾼다

* Optional이 값을 포함하지 않으면 아무일도 일어나지 않는다

  ```java
  Optional<Insurance> optInsurance = Optional.ofNullable(insurance);
  Optional<String> name = optInsurance.map(Insurance::getName);
  ```

  

### 3. flatMap으로 Optional 객체 연결

* flatMap : 함수를 인수로 받아서 다른 스트림을 반환하는 메서드
* 함수를 적용해서 생성된 모든 스트림이 하나의 스트림으로 병합되어 평준화된다.



#### Optional을 이요한 Person/Car/Insurance 참조 체인

```java
public String getCarInsuranceName(Optional<Person> person){
  return person.flatMap(Person::getCar) //Optional<Person>, Optional<Car>를 합침. 둘중 하나라도 null이면 빈 Optional을 반환
    					 .flatMap(Car::getInsurance)
    					 .map(Insurance::getName)
    					 .orElse("Unknown"); //결과 Optional이 비어있으면 기본값 사용
}
```





### 4. Optional 스트림 조작

* 자바 9 : Optional에 stream() 메서드를 추가했음

* Optional.stream() : Optional이 비어있는지 아닌지에 따라 Optional을 0개 이상의 항목을 포함하는 스트림으로 변환

  * 한 단계의 연산으로 값을 포함하는 Optional을 언랩하고 비어있는 Optional은 건너뛸 수 있다.

  ```
  public Set<String> getCarInsuranceNames(List<Person> persons){
  	return persons.stream()
  								.map(Person::getCar)
  								.map(optCar -> optCar.flatMap(Car::getInsurance))
  								.map(optIns -> optIns.map(Insurance::getName))
  								.flatMap(Optional::stream)
  								.collect(toSet());
  }
  ```

  

### 5. 디폴트 액션과 Optional 언랩

* 언랩 : Optional 인스턴스에 포함된 값을 읽는 것
* 다양한 언랩 방법
  * get() : 값이 있으면 값 반환, 없으면 NPE. 안전하지 않음.
  * orElse(T other) : Optional이 값을 포함하지 않을 때 기본값을 제공
  * orElseGet(Supplier<? extends T> other) : Optional에 값이 없을 때만 Supplier가 실행
    * default method를 만드는데 시간이 걸리거나, Optional이 비어있을 때만 기본값을 생성하고 싶을 때 사용
  * orElseTrhow(Supplier<? extneds X> exceptionSupplier) : Optional이 비어있을 때 예외를 발생. 발생시킬 예외의 종류를 선택 가능.
  * ifPresent(Consumer<? super T> consumer) 값이 존재할 때 인수로 넘겨준 동작을 실행할 수 있다. 값이 없으면 아무일도 일어나지 않는다.
  * ifPresentOrElse(Consumer<? super T> action, Runnable emptyAction) : Optional이 비었을 때 실행할 수 있는 Runnable을 인수로 받는다.



### 6.  두 Optional 합치기

* map과 flatMap을 사용하면 Optional 언랩하지 않고 두 Optional을 합칠 수 있다

  ```java
  public Optional<Insurance> nullSafeFindCheapestInsurance(
  	Optional<Person> person, Optional<Car> car){
    return person.flatMap(p -> car.map(c -> frindCheapestInsurance(p, c)));
  }
  ```



### 7. 필터로 특정값 거르기

* 메서드를 호출해서 어떤 프로퍼티를 확인해야할 경우 사용
* filter 메서드는 프리디케이트를 인수로 받는다.
  * Optional이 비어있음 : 아무 동작도 하지 않음.
  * Optional에 값이 있음 : 그 값에 predicate를 적용
    * predicate 적용 결과가 true : Optional에 아무 변화도 일어나지 않음. 값을 그대로 반환.
    * predicate 적용 결과가 false : 값이 사라지고 Optional은 빈 상태가 됨.

```java
public Set<String> getCarInsuranceNames(Optional<Person> person, int minAge){
// 인수 minAge 이상의 나이를 먹은 사람만 선택하도록 Optional에서 person을 필터링
	return person.filter(p -> p.getAge() >= minAge)
								.flatMap(Person::getCar)
								.flatMap(Car::getInsurance)
								.map(Insurance::getName)
								.orElse("Unknown");
}
```



# 3. Optional을 사용한 실용 예제

### 1. 잠재적으로 null이 될 수 있는 대상을 Optional로 감싸기

* Optional.ofNullable() : null일 수 있는 값을 Optional로 안전하게 변환

  ```java
  Optional<Object> value = Optional.ofNullable(map.get("key"));
  ```

  

### 2. 예외와 Optional 클래스

* 기존 java API에서 던지던 예외를 Optional로 감쌀 수 있음

* 거추장스러운 try/catch 로직을 사용할 필요가 없다

  ```java
  public static Optional<Integer> stringToInt(String s){
  	try{
  		return Optional.of(Integer.parseInt(s));
  	}catch (NumberFormatException e){
  		return Optional.empty(); //예외 발생 대신 빈 Optional 리턴
  	}
  }
  ```

  

### 3. 기본형 Optional을 사용하지 말아야 하는 이유

* 기본형 Optional
  * OptionalInt
  * OptionalLong
  * OptionalDouble
  * etc.
* 기본형 Optional을 사용하지 말아야 하는 이유
  * 기본형 Optional로 성능을 개선할 수 없음
  * 기본형 Optional로 생성한 결과는 일반 Optional과 혼용할 수 없다

### 4. 응용

* 예시 : 프로퍼티에서 지속시간을 읽는 코드

* 나쁜 예

  ```java
  public int readDuration(Properties props, String name){
    String value = props.getProperty(name);
    if(value != null){
      try{
        int i = Integer.parseInt(value);
        if(i > 0){
          return i;
        }
      }catch (NumberFormatException nfe){ }
    }
    return 0;
  }
  ```

* Optional을 사용한 좋은 예

  ```java
  public int readDuration(Properties pros, String name){
    return Optional.ofNullable(props.getProperty(name))
      							.flatMap(OptionalUtility::stringToInt)
      							.filter(i -> i > 0)
      							.orElse(0);
  }
  ```

  

