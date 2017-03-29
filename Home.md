Welcome to the java-8-api wiki!

## [Lambda expression](https://en.wikipedia.org/wiki/Lambda_expression)

 - 함수형 인터페이스 : 추상메서드가 하나 뿐인 모든 인터페이스
 - 익명 클래스 + 변수 포획(Captured Variable) = 자바식 클로저
 - 람다식 = 익명 메서드 (기존 익명 클래스)
 - 대상타입, 대상메소드 추론
 - 람다식 : (인자 목록) -> {구문 블럭} OR (인자 목록) -> 식

## Stream API

### 반복의 내재화

#### Collection

`````````````````````
/* 외부반복 */
for(int n: numbers) {
	...
}
`````````````````````

#### Stream

`````````````````````
/* 내부반복 */
numbers.forEach(n -> ...)
`````````````````````

### 스트림의 유형
 - Stream
 - Optional

### 스트림 연산자

#### 중개연산자 - 파이프 필터, 맵
 - 무상태 연산자
 - 내부 상태 유지 연산자

#### 종단 연산자
* 결과 생성 (Reduce)

### 지연 연산과 병렬처리
* 지연 연산을 통한 반복 작업 최소화
* 순차 연산과 병렬 연산 선택 가능
* Thread-Safe 하지 않은 Collection에 대해서도 병렬처리 수행

## Default Method
* interface에 기본(Default Method) 구현체를 포함해서 interface의 하위 호환성 보장
* 공개된 API는 불가능(interface 작성불가)
* Default Method는 함수형 인터페이스 조건에서 제외