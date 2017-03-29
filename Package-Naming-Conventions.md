## Java Package Naming Conventions
* 소문자를 사용합니다.
* 도메인을 소유한 회사의 경우 반전된 도메인 명을 사용합니다.
* 자바 예약어는 사용 할 수 없습니다.
* 특수문자 등은 사용 할 수 없습니다.
* 숫자로 시작되는 이름은 사용 할 수 없습니다.

underscore등 을 사용하여 해결 하기를 제안합니다.
* Legalizing Package Names

Domain Name|Package Name Prefix
-|-
hyphenated-name.example.org|org.example.hyphenated_name
example.int|int_.example
123name.example.com|com.example._123name

## 참고
https://docs.oracle.com/javase/tutorial/java/package/namingpkgs.html