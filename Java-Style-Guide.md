## 1. 소스 파일 기본 사항
* File name
  - 소스파일이름은 최상위 클래스 명을 사용한다. 확장자는 .java
  - Pascal Case(각 단어의 첫문자는 모두 대문자, e.g. HelloWorld)를 사용한다.
  - e.g. HelloWorld.java
* File encoding: UTF-8
* Special characters
  - 공백 문자(Whitespace characters)
    + 공백 문자는 `Space character(ASCII 0x20)`만 사용한다.
    + 들여쓰기를 위해 `Tab`을 사용하지 않는다.
  - 특수문자는 백슬래시(\\)를 사용한다.
    + e.g. \b, \t, \n, \f, \r, \", \' and \\
    + 8진수 표기(e.g. \012)나 유니코드 표기(e.g. \u000a)는 사용은 피한다.
    + 실제 유니코드가 필요한 경우, 주석 설명을 추가한다.

| Examples | Discussion |
| :- | :- |
|``` String unitAbbrev = "μs"; ```| `Best`, 주석이 없어도 깔끔하다.|
|``` String unitAbbrev = "\u03bcs"; // "μs" ```| `Allowed`, 그러나 이렇게 할 이유가 없다.|
|``` String unitAbbrev = "\u03bcs"; // Greek letter mu, "s" ```| `Allowed`, 그러나 어색하고 실수하기 쉽다.|
|``` String unitAbbrev = "\u03bcs"; ```| `Poor`: 이해할 수가 없다.|
|``` return '\ufeff' + content; // byte order mark ```| `Good`, 출력할 수 없는 특수문자(e.g. STX: "\u0002")는 유니코드를 사용하되 주석을 추가한다.|

## 2. 소스 파일 구조
소스 파일은 아래의 순서로 구성한다.
1. 라이센스 또는 저작권 정보가 있을 경우 표시
2. Package 문
3. Import 문
4. 하나의 최상위 클래스

> HelloWorld.java
```java 
/*
* Copyright (c) 2020, 라이센스, 저작권
*/
package com.example.hello; // Package statement

import com.example.Util; // Import statements

public class HelloWorld { // 최상위 클래스(파일명과 동일)
}
```

* Package statement: 아무리 길어도 한 줄(`줄 바꿈` 미 허용)로 써야 한다. 열 길이 제한(한 줄에 80 또는 100문자)을 적용하지 않는다.

Package 문의 경우 아무리 길어도 한 문장으로 써야 한다.

import 문에는 *을 쓰지 않는다. Package 문과 동일하게 한 문장에 작성한다.

import 문은 그룹핑을 해서 순서에 맞춰 작성한다. 다른 그룹간에는 공백라인을 한 줄 추가한다.(예제 참조) 그룹 이름 및 순서는 다음과 같다. (static import → google 내부 package → google 외부 package → java → javax)

한 java 파일에는 하나의 class 만 존재해야 한다. (nested 클래스가 아니다)

클래스 멤버의 순서는 절대적인 것이 없다. 다만 이들의 순서가 논리적이여야 한다. 가령 새로운 메소드가 추가되었다고 해서 클래스의 가장 마지막에 구현되는 것은 논리적이지 않다.

멤버 순서에 대해서 하나의 제약 사항이 있는데 동일한 메소드명 (생성자들, 오버라이딩된 메소드들) 은 한 곳에 모아두어야 한다는 것.



출처: https://kkangeva.tistory.com/39 [kkangeva의 IT]
## References
- [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html)