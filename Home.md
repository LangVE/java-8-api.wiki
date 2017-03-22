Welcome to the java-8-api wiki!

## [람다식](https://en.wikipedia.org/wiki/Lambda_expression)

 - 함수형 인터페이스 : 추상메서드가 하나 뿐인 모든 인터페이스
 - 익명 클래스 + 변수 포획(Captured Variable) = 자바식 클로저
 - 람다식 = 익명 메서드 (기존 익명 클래스)
 - 대상타입, 대상메소드 추론
 - 람다식 : (인자 목록) -> {구문 블럭} OR (인자 목록) -> 식

## Stream API - 반복의 내재화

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