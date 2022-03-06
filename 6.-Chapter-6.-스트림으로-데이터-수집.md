## TL;DR
* collect는 스트림의 요소를 요약 결과로 누적하는 다양한 방법(=컬렉터)를 인수로 가지는 최종 연산이다.
* 컬렉터는 다수준의 그룹화, 분할, 리듀싱 연산에 적합하게 설계되어있다.
* 컬렉터는 미리 정의된 컬렉터를 사용할 수도 있고, Collector 인터페이스를 구현해서 커스텀 컬렉터를 개발할 수도 있다.

## 6.1 컬렉터란 무엇인가?

* Collector 인터페이스 구현은 스트림의 요소를 어떤 식으로 도출할지 지정한다.
* collect로 결과를 수집하는 과정을 간단하면서도 유연한 방식으로 정의할 수 있다.
* 스트림 인터페이스 메서드와의 비교
  * 장점 : 재사용성과 커스터마이징이 쉽다
  * 단점 : 코드가 복잡해짐
* 다양한 해결방법 중에 가독성과 성능이 좋은 방법을 선택해야됨.

### 6.1.1 고급 리듀싱 기능을 수행하는 컬렉터

* collect에서는 리듀싱 연산을 이용해서 스트림의 각 요소를 방문하면서 컬렉터가 작업을 처리한다

  * 리듀싱 연산 : 스트림의 각 요소를 하나의 값으로 만듬

* Collector 인터페이스의 메서드를 어떻게 구현하느냐에 따라 스트림에 어떤 리듀싱 연산을 수행할지 결정된다.

  `List<Transaction> transactions = transactionStream.collect(Collectors.toList());`

### 6.1.2 미리 정의된 컬렉터

* Collectors 에서 제공하는 메서드의 기능
  * 스트림 요소를 하나의 값으로 리듀스하고 요약
  * 요소 그룹화
  * 요소 분할

## 6.2 리듀싱과 요약

### 6.2.1 스트림값에서 최댓값과 최솟값 검색

`Comparator<Dish> dishCaloriesComparator = Comparator.comparingInt(Dish::getCalories);`

`Optional<Dish> mostCalorieDish = menu.stream().collect(maxBy(dishCaloriesComparator));`



### 6.2.2 요약 연산

Collectors.summingInt

`int totalCalories = menu.stream().collect(summingInt(Dish::getCalories));`



### 6.2.3 문자열 연결

joining : 내부적으로는 StringBuilder를 이용해서 문자열을 하나로 만든다.

`String shortMenu = menu.stream().map(Dish::getName).collect(joining());`

`String shortMenu = menu.stream().map(Dish::getName).collect(joining(", "));`



### 6.2.4 범용 리듀싱 요약 연산

같은 연산도 다양한 방식으로 수행할 수 있다.

범용 Collectors.reducing으로 구현 가능

* 3개의 인수를 받기

`int totalCalories = menu.stream().collect(reducing(0, Dish::getCalories, (Integer i, Integer j) -> i + j));`



* 1개의 인수를 받기
  * 빈 스트림이 넘겨졌을 떄 시작값이 설정되지 않음 -> Optional

`Optional<Dish> mostCalorieDish = menu.stream().collect(reducing((d1, d2) -> d1.getCalories() > d2.getCalories() ? d1 : d2);`



## 6.3 그룹화

* 간단하게 그룹화 구현가능
  * 결과를 Map 형태로 리턴 
    * Map<키, 키에 해당하는 스트림의 요소 리스트>
* 분류 함수 : 스트림 그룹화의 기준이 되는 함수
  * 메서드 참조 or  람다 표현식으로 구현

### 6.3.1 그룹화된 요소 조작

* 재그룹화 : 스트림에 해당하는 요소가 없는 그룹도 결과 키로 추가됨

  ```java
  Map<Dish.Type, List<Dish>> caloricDishesByType = menu.stream().collect(groupingBy(Dish::getType, filtering(dish -> dish.getCalories() > 500, toList())));
  ```

* 매핑함수

  ```java
  Map<Dish.Type, List<String>> dishNamesByType = menu.stream().collect(groupingBy(Dish::getType, mapping(Dish::getName, toList())));
  ```

```java
Map<Dish.Type, List<String>> dishNamesByType = menu.stream().collect(
        groupingBy(Dish::getType,
            flatMapping(dish -> dishTags.get(dish.getName()).stream(), toSet())));
```



### 6.3.2 다수준 그룹화

* 중첩된 Collectors.groupingBy로 두가지 기준으로 스트림의 항목을 그룹화할 수 있다. (2차원 그룹)

* 2차원 배열이랑 비슷

  ```java
  Map<Dish.Type, Map<CaloricLevel, List<Dish>>> dishedByTypeAndCaloricLevel = menu.stream().collect(
          groupingBy(Dish::getType,
              groupingBy((Dish dish) -> {
                if (dish.getCalories() <= 400) {
                  return CaloricLevel.DIET;
                }
                else if (dish.getCalories() <= 700) {
                  return CaloricLevel.NORMAL;
                }
                else {
                  return CaloricLevel.FAT;
                }
              })
          )
      );
  ```

  

### 6.3.3 서브그룹으로 데이터 수집

* 다양한 조합의 중첩 컬렉터를 사용할 수 있다.
* Collectors.groupingBy의 두번째 인수로 다른 컬렉터를 전달가능

```java
Map<Dish.Type, Optional<Dish>> mostCaloricDishesByType = menu.stream().collect(
        groupingBy(Dish::getType,
           maxBy(comparingInt(Dish::getCalories))));
```

* Collectors.collectingAndThen으로 컬렉터가 반환한 결과를 다른 형식으로 활용할 수 있다.
* Optional::get으로 반환된 Optional에 포함된 값을 추출한다.

```java
Map<Dish.Type, Dish> mostCaloricDishesByType = menu.stream().collect(
        groupingBy(Dish::getType, //분류함수
            collectingAndThen(
                maxBy(comparingInt(Dish::getCalories) //감싸인 컬렉터
                Optional::get))); //변환함수
```



## 6.4 분할

* 분할 : 분할 함수라 불리는 프리디케이트를 분류 함수로 사용하는 특수한 그룹화 기능
* 분할 함수는 boolean을 반환
* 참/거짓 최대 두개의 그룹으로 분류됨
* 예시

```java
Map<Boolean, List<Dish>> partitionedMenu =
    menu.stream().collect(partitioningBy(Dish::isVegetarian));
```



### 6.4.1 분할의 장점

* 분할 함수가 반환하는 참, 거짓 두 가지 요소의 스트림 리스트를 모두 유지

* true / false 그룹 모두 반환 받을 수 있다.

  ```java
  Map<Boolean, Dish> mostCaloricPartitionedByVegetarian = menu.stream().collect(
          partitioningBy(Dish::isVegetarian,
              collectingAndThen(
                  maxBy(comparingInt(Dish::getCalories)),
                  Optional::get)));
  ```

  

### 6.4.2 숫자를 소수와 비소수로 분할하기

* partitioningBy 컬렉터로 리듀스해서 숫자를 소수와 비소수로 분류할 수있다.

```java
public static boolean isPrime(int candidate) {
  return IntStream.rangeClosed(2, candidate-1)
    .limit((long) Math.floor(Math.sqrt(candidate)) - 1)
    .noneMatch(i -> candidate % i == 0);
}

public static Map<Boolean, List<Integer>> partitionPrimes(int n) {
  return IntStream.rangeClosed(2, n).boxed()
    .collect(partitioningBy(candidate -> isPrime(candidate)));
}
```



## 6.5 Collector 인터페이스

* Collector 인터페이스를 구현해서 더 효율적으로 문제를 해결하는 컬렉터를 만들 수 있다.

  

### 6.5.1 Collector 인터페이스의 메서드 살펴보기

https://docs.oracle.com/javase/8/docs/api/java/util/stream/Collector.html

> java.util.stream
>
> ## Interface Collector<T,A,R>
>
> - - **Type Parameters:**
>
>     `T` - the type of input elements to the reduction operation - 수집되는 스트림 형식
>
>     `A` - the mutable accumulation type of the reduction operation (often hidden as an implementation detail) - 수집 중간 과정 누적자
>
>     `R` - the result type of the reduction operation - 수집 연산 결과 객체의 형식 (보통 컬렉션 형식)



- - | `Supplier<A>` supplier()                           | 새로운 결과 컨테이너 만들기                                  |
    | -------------------------------------------------- | ------------------------------------------------------------ |
    | `BiConsumer<A,T>` accumulator()                    | 결과 컨테이너에 요소 추가하기                                |
    | `Function<A,R>` finisher()                         | 최종 변환값을 결과 컨테이너로 적용                           |
    | `BinaryOperator<A>` combiner()                     | 두 결과 컨테이너 병합                                        |
    | `Set<Collector.Characteristics>` characteristics() | 컬렉터의 연산을 정의하는 characteristics 형식의 불변 집합을 반환 |



### 6.5.2 응용하기

## 6.6 커스텀 컬렉터를 구현해서 성능 개선하기

### 6.6.1 소수로만 나누기

### 6.6.2 컬렉터 성능 비교

## 6.7 마치며



