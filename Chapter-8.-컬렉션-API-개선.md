# 8. 컬렉션 API 개선

## TL;DR

- 기존 컬렉션 API의 한계를 보완한 새로운 컬렉션 API가 자바8, 자바9에서 추가되었다.
1. ## 컬렉션 팩토리
   - 작은 컬랙션 객체를 만드는 방법
      - 자바9 이전  : Arrays.asList, Arrays.asSet …
      - 자바9 이후 : 컬렉션 팩토리 사용
         - 단점 : 요소 업데이트 또는 추가 X → UnsupportedOperationException
         - 컬렉션 내 데이터를 변환할 필요가 없을때 사용
      - 큰 컬렉션 객체와의 비교

### 1) 리스트 팩토리

- List.of

### 2) 집합 팩토리

- Set.of
   - 요소 중복 불가

   ### 3) 맵 팩토리

- 키-값 쌍 10개 이하일 때
   - Map.of
      - 키-값 쌍 10개 초과일 때
         - Map.ofEntries

## 2. List / Set 신규 기능

### 1) removeIf (List/Set)

- Predicate의 조건을 통과한 요소를 제거한다

### 2) replaceAll (List)

- UnaryOperator 함수를 이용해 요소를 바꾼다

### 3) sort (List)

- 리스트를 정렬한다
3. ## Map 신규 기능

### 1) forEach

- BiConsumer(Key, Value)를 인수로 받는 forEach를 지원

### 2) 정렬 기준

- Entry.comparingByValue : 값을 기준으로 정렬
- Entry.comparingByKey : 키를 기준으로 정렬

### 3) getOrDefault

- 찾으려는 키가 존재하지 않을 경우 값으로 기본값을 반환
- NPE를 방지한다
- 키가 존재하더라도 값이 null인 상황에서는 null을 반환

### 4) compute

- 키의 존재 여부에 따라 조건별로 동작 실행
   - compute : 제공된 키로 새 값을 계산하고 맵에 추가
   - computeIfPresent : 키에 해당하는 값이 있으면, 키를 이용해 새 값을 계산하여 맵에 추가
      - 대신 remove를 오버라이드하여 사용하는 것이 좋다
         - computeIfAbsent : 키에 해당하는 값이 없으면(empty or null), 새 값을 맵에 추가

### 5) remove

- 키에 따라 조건부로 항목을 제거하는 메서드를 제공
   - 오버라이드로 조건 변경 가능

   ### 6) replace

- replaceAll : 각 항목의 값을 BiFunction을 적용한 결과로 교체
- reaplace : 키가 존재하면 맵의 값을 교체
   - 오버라이드로 조건 변경 가능

   ### 7) merge

- 두 개의 Map을 합침
- 합치는 방법을 BiFunction을 인수로 제공할 수 있음
   - null check & 항목 초기화 가능 → 코테에서 써먹기 좋음

## 8.4 ConcurrentHashMap 신규 기능

- 동시성이 보장되는 HashMap

### 1) reduce & search

- 함수별 기능에 따른 분류
   - forEach : 각 (키, 값) 쌍에 주엊딘 액션을 실행
   - reduce : 각 (키, 값) 쌍을 주어진 reduce 함수를 이용해 결과로 합침
   - search : null이 아닌 값을 반환할 때 까지 각 (키, 값) 상에 함수를 적용
      - 연산 대상에 따른 분류
         - (키, 값)으로 연산 : forEach, reduce, search
         - 키로 연산 : forEachKey, reduceKey, searchKeys
         - 값으로 연산 : forEachValue, reduceValues, searchValues
         - Map.Entry(K, V) 객체로 연산 : forEachEntry, reduceEntries, searchEntries

### 2) 계수

- mappingCount : 맵의 맵핑 갯수를 반환
   - size() 보다 나은 점 : 맵핑 갯수가 int 범위보다 많아도 overflow가 일어나지 않는다

   ### 3) 집합뷰

- keySet : Map의 키를 요소로하는 Set을 리턴
   - Map < - > Set 서로 요소가 변경되면 영향을 받음
      - newKeySet : Map의 변경사항에 영향을 받지 않는 Map의 키를 요소로하는 Set을 리턴

