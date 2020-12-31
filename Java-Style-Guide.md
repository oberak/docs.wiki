

## 0. Table of Contents
1. [개요](#1-개요)
2. [소스 파일 기본 사항](#2-소스-파일-기본-사항)
3. [소스 파일 구조](#3-소스-파일-구조)
4. [Formatting](#4-Formatting)

## 1. 개요
> 📌 이 문서는 [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html)를 기본으로 했고, 개인 의견(📌)과 기타 사항을 추가하였다.

이 문서는 Java ™ 언어의 소스 코드에 대한 Google 코딩 표준의 완전한 정의로 사용다.  Java 소스 파일은 여기에 있는 규칙을 준수하는 경우에만 Google 스타일로 칭할 수 있다.

다른 프로그래밍 스타일 가이드와 마찬가지로, 다루는 주제는 Formatting 같은 미적 문제뿐 아니라, 다른 유형의 규칙이나 코딩 표준에도 적용된다. 그러나, 이 문서는 주로 우리가 보편적으로 따르는 엄격한 규칙에 초점을 맞추고 있으며, 명확하게 시행 할 수없는 조언(인간 또는 도구에 의한)을 제공하지는 않는다.

### 1.1. 용어 참고
이 문서에서 달리 명시되지 않는 한 :

1. 용어 `class`는 "ordinary" class, enum class, interfacec 또는 주석 유형 (@interface)을 의미하기 위해 포괄적으로 사용된다. 
2. (클래스의) `member`라는 용어는 중첩 된 클래스, 필드, 메서드 또는 생성자를 의미하기 위해 포괄적으로 사용된다. 즉, initializer와 comments를 제외한 클래스의 모든 최상위 내용들에 대해 포괄적으로 쓰인다.
3. `comment`라는 용어는 항상 `구현` 주석을 의미한다. "documentation comments"이라는 문구를 사용하지 않고 "Javadoc"이라는 일반적인 용어를 사용한다.

### 1.2. 가이드 노트
이 문서의 예제 코드는 표준이 아니다. 즉, 예제는 Google 스타일이지만 코드를 표현하는 유일한 세련된 방법을 설명하지 못할 수 있다. 예제에서 선택한 선택적 형식 지정은 규칙으로 적용되지 않아야 한다.

## 2. 소스 파일 기본 사항

### 2.1. File name
* 소스파일이름은 최상위 클래스 명을 사용한다. 확장자는 .java
* Pascal Case(각 단어의 첫문자는 모두 대문자)를 사용한다.
  - `e.g.` HelloWorld.java

### 2.2. File encoding: UTF-8
파일 인코딩은 UTF-8을 사용한다.

### 2.3. Special characters
* 공백 문자(Whitespace characters)
  - 공백 문자는 `Space character(ASCII 0x20)`만 사용한다.
  - 들여쓰기를 위해 `Tab`을 사용하지 않는다.
* 특수문자는 백슬래시(\\)를 사용한다.
  - `e.g.` \b, \t, \n, \f, \r, \\", \\' and \\\\
  - 8진수 표기(`e.g.` \012)나 유니코드 표기(`e.g.` \u000a)는 피한다.
* Non-ASCII characters
  - 나머지 비 ASCII 문자의 경우 실제 유니 코드 문자 (`e.g.` : ∞) 또는 동등한 유니 코드(`e.g.` \u221e)가 사용된다.

> 💡 Tip: 실제 유니 코드 문자가 사용되는 경우, 주석이 매우 유용 할 수 있다.

> Examples:

| Examples | Discussion |
| :- | :- |
|``` String unitAbbrev = "μs"; ```| `Best`, 주석이 없어도 깔끔하다.|
|``` String unitAbbrev = "\u03bcs"; // "μs" ```| `Allowed`, 그러나 이렇게 할 이유가 없다.|
|``` String unitAbbrev = "\u03bcs"; // Greek letter mu, "s" ```| `Allowed`, 그러나 어색하고 실수하기 쉽다.|
|``` String unitAbbrev = "\u03bcs"; ```| `Poor`, 이해할 수가 없다.|
|``` return '\ufeff' + content; // byte order mark ```| `Good`, 출력할 수 없는 특수문자(e.g. STX: "\u0002")는 유니코드를 사용하되 주석을 추가한다.|

> 💡 Tip: 일부 프로그램이 비 ASCII 문자를 제대로 처리하지 못할 수 있다는 두려움 때문에 코드의 가독성을 낮추지 마라. 이런 일이 발생하면 해당 프로그램이 손상되었고, 수정되어야 한다.

## 3. 소스 파일 구조

#### 소스 파일은 아래의 순서로 구성한다.
* 라이센스 또는 저작권 정보(있을 경우)
* Package 문
* Import 문
* 하나의 최상위 클래스

### 3.1. License or copyright information
라이센스 또는 저작권 정보가 있을 경우 가장 상단에 표시한다.

### 3.2. Package statement
한 줄([줄변경](#45-line-wrapping) 없음)로 써야 한다. 열 길이 제한(한 줄에 100문자)을 적용하지 않는다.

### 3.3. Import statements
* 와일드카드(*) import는 사용하지 않는다. 
  > 📌 Compile시 속도가 느려지고, 이름이 동일한 다수의 클래스 존재 시, 의도하지 않은 Class 충돌이 발생할 수 있다. Eclipse 자동 import를 사용하면서 이런 코드를 볼일이 없다.

* 한 줄([줄변경](#45-line-wrapping) 없음)로 써야 한다. 열 길이 제한(한 줄에 100문자)을 적용하지 않는다.
* Import 순서 및 공백
  - Import 순서는 다음과 같다.
    + 모든 static imports 하나의 block
    + 모든 non-static imports 하나의 block
  - block 사이에는 빈 줄을 추가한다.
  - 동일한 block내에서는 ASCII 순서로 정렬한다.

### 3.4 Class declaration
* 정확히 하나의 최상위 클래스만 선언한다.
* 클래스 맴버의 순서에 정해진 답은 없다. 다만 이들의 순서는 논리적이어야 한다. 가령, 새로운 매소드를 추가했다고 해서 클래스의 가장 마지막에 구현되는 것은 논리적이지 않다.
* Method Overloads는 분리하지 마라.
  - 동일한 이름을 가진 Method(constructors, overloaded methods)는 분리하지 말고 한 곳에 모아둬야 한다.

> Examples: `HelloWorld.java`
```java 
/*
* License or copyright information
*/
package com.example.hello; // Package statement

import static java.lang.Math.PI; // Static import block
import static java.lang.System.out;

import com.example.Comm; // Non-static import block
import com.example.Util;

public class HelloWorld { // one top-level class(same as source file name)
  String message;

  public HelloWorld(){ // constructor
  }

  public HelloWorld(String message){ // constructor overloading
    this.message = message;
  }
}
```

## 4. Formatting

### 4.1. 중괄호(Braces)
* 본문이 비어 있거나, 단 한 줄인 경우에도 `if`, `else`, `for`, `do`, `while`과 함께 중괄호를 사용한다.
	> 📌 생략해도 실행은 되나, 가독성이 떨어지고, 추후 수정 시 오류가 발생할 소지가 있다.

> Examples:
```java
return () -> {
  while (condition()) { // Good
    method();
  }
  if(condition())
    run();
    call(); // Bad!! 📌 의도치 않은 결과가 발생할 수 있다.
};
```

* Non-empty block은 K&R style을 따른다
  - 여는 중괄호 전에는 줄바꿈(Line break)이 없다.
  - 여는 중괄호 뒤에는 줄을 바꾼다.
  - 닫는 중괄호 전에는 줄을 바꾼다.
  - 줄에 닫는 중괄호만 있는 경우는 메소드, 생성자, 클래스가 종료될 때이다. 
    + 예를 들어, 닫는 중괄호 뒤에 else 또는 쉼표가 오면 줄바꿈이 없습니다.
    + Enum classes의 경우 몇 가지 예외가 있다.

	> 📌 한글에서는 구분 없이 `줄바꿈`이라 표기하나 Line-braking과 Line-wrapping은 다른 의미로 쓰인다. Line-braking은 문법적으로 다른 줄이고, Line-wrapping은 문법적으로 한 줄이나 가독성을 위해 여러줄로 나눈 것을 말한다. 본 문서에서는 줄바꿈(Line-braking)과 줄변경(Line-wrapping)으로 구분하여 표기한다.

> Examples:
```java
return new MyClass() { // 여는 중괄호 전에는 줄바꿈이 없다.
  @Override public void method() { // 여는 중괄호 뒤에는 줄을 바꾼다.
    if (condition()) {
      try {
        something(); 
      } catch (ProblemException e) { // 닫는 중괄호 전에는 줄을 바꾼다.
        recover();
      } // 줄에 닫는 중괄호만 있는 경우는 제어문, 메소드, 생성자, 클래스가 종료될 때이다.
    } 
  }
};
```

* Empty block: 선택 사항
  - 빈 block인 경우 K&R Style을 따르거나, 즉시 닫을 수 있다.
  - 다만, 다중 block 문장의 경우는 빈 block을 허용하지 않는다.

```java
  void doNothing() {} // This is acceptable. 📌 더 간결해 보인다.

  void doNothingElse() { // This is equally acceptable
  }
  
  try { 
    doSomething();
  } catch (Exception e) {} // This is not acceptable. 📌 오류가 나면 찾을 길이 없다.
  
  if(condition()){
    doSomthing();
  } else {} // This is not acceptable. 📌 불필요한 코드
```

### 4.2. 들여쓰기: +2 spaces
새로운 Block(또는 유사한 구조)가 시작될 때 마다 들여쓰기 2칸을 합니다. Block이 끝나면 이전 들여쓰기 수준으로 돌아갑니다. 전체 코드와 주석에 모두 적용한다.

  > 📌 들여쓰기를 +2로할지 +4로 할지는 의견이 분분하다. 넓은 화면을 사용한다면 +4로 하는게 가독성이 좋아 보인다.

### 4.3. 한 줄에 하나의 구문
각 구문에는 줄바꿈(Line break)이 있다.

### 4.4. 열 제한: 100
Java code의 열 제한은 100 문자이다. "문자"란 유니코드를 의미한다. 아래 언급된 제외하고는 이 제한을 초과하는 경우 줄변경(Section [4.5 Line-wrapping](#45-line-wrapping) 참조)을 해야 한다.
> 💡 Tip: 각 유니 코드는 표시 너비가 더 크거나 작아도 하나의 문자로 계산된다. 예를 들어, fullwidth characters(한글, 한자 등)를 사용 하는 경우, 이 규칙보다 먼저 줄을 나누도록(line-wrapping)할 수 있다.

#### Exceptions:
  * 열 제한을 따를 수 없는 경우(`e.g.` Javadoc의 긴 URL 또는 긴 JSNI 메소드 참조)
  * package 및 import 문 (Section 3.2. [Package statements](#32-package-statement), Section 3.3. [Import statements](#33-import-statements) 참조)
  * Shell에 복사 및 붙여넣기 되는 주석의 명령 줄

### 4.5. Line-wrapping
> 📝 Note: Line-wrapping(줄변경)이란 문법적으로 한 줄로 써야 하는 코드를 여러 줄로 나누어 표기하는 것을 말한다.

줄변경에 대해, 모든 상황에 대응하는 공식은 없다. 동일한 코드를 줄변경하는 몇 가지 유효한 방법이 있는 경우가 많다.

> 📝 Note: 줄변경의 일반적인 이유는 열 제한을 초과하지 않도록하는 것이나, 열 제한에 맞는 코드도 작성자의 재량에 따라 줄을 나눌 수도 있다.

> 💡 Tip: 메서드 또는 지역 변수를 분리(Refactoring)하면 줄변경 없이 문제를 해결할 수도 있다.

#### 4.5.1. Line-wrapping 위치
줄변경(Line-wrapping)의 원칙은 높은 문법 레벨에서 줄을 바꾸는 것이다. 

1. Non-assignment 연산자에서 줄변경이 필요할 경우, 연산자 이전에 위치한다.
	* 이것은 "operator-like" 기호에도 적용된다.
	  - the dot separator (`.`)
	  - the two colons of a method reference (`::`)
	  - an ampersand(&) in a type bound (<T extends Foo `&` Bar>)
	  - a pipe(|) in a catch block (catch (FooException `|` BarException e)).
2. Assignment(대입) 연산자에서 줄변경이 필요한 경우 연산자 다음에 위치한다. 다만, 다른 방법도 허용한다.
	* 이것은 개선된 for문(foreach, `e.g.` ```for(int val: array)```)의 "assignment-operator-like" 콜론에도 적용된다.
3. 함수나 생성자의 이름에 여는 괄호가 있을 때, 괄호 다음에 위치한다.
4. 콤마 앞에 오는 토큰에 연결되어 있을 때, 콤마 다음에 위치한다.
5. 줄은 람다식의 인접한 화살표에서는 줄을 바꾸지 않는다. 하지만 람다의 몸체가 한 줄로 되어 있다면 바꿔도 된다. 
> Examples:
```java
MyLambda<String, Long, Object> lambda =              
    (String label, Long value, Object obj) -> { // 람다식의 인접한 화살표
        ...
    };

Predicate<String> predicate = str ->
    longExpressionInvolving(str); // 람다식 몸체가 한 줄일 경우
```

> 🚩 assignment operator(=, +=, -=, *=, %=, /=, >>=, <<= 등), non-assignment operator(+, -, &&, >>, != 등 대입 연산자를 제외한 모두)

> 🚩 줄변경을 적용해야할 대상이 아래 기술된 것 중 여러개를 만족할 경우 우선순위가 높은 것을 적용한다. 예를 들어, 아래 대상 코드의 경우 2번, 3번, 4번 원칙 모두 적용가능하나 2번 원칙을 적용하는 것이 좋다. 다만, 상위 원칙으로 할 경우 3줄 이상이 된다면 2줄로 처리 가능한 하위 원칙을 적용해도 좋다.

> Examples:
```java
// Line-wrapping 대상 코드
final Collection<FrameworkMethod> firstHalf = runner.subset(sortableMethods, firstHalfAnnotation);

// 2번 원칙: assignment 연산자 다음에
final Collection<FrameworkMethod> firstHalf =
    runner.subset(sortableMethods, firstHalfAnnotation);

// 3번 원칙: 함수나 생성자의 이름에 여는 괄호가 있을 때
final Collection<FrameworkMethod> firstHalf = runner.subset(
    sortableMethods, firstHalfAnnotation);

// 4번 원칙: 콤마 앞에 오는 토큰에 연결되어 있을 때
final Collection<FrameworkMethod> firstHalf = runner.subset(sortableMethods, 
    firstHalfAnnotation);
```

> 📝 Note: 줄변경의 목적은 명확한 코드를 만드는 것에 있지, 줄 수를 줄이는 데 있지 않다.

#### 4.5.2.  연속된 줄에는 최소 +4 공백
줄변경(Line-wrapping)되는 줄은 원래 줄에서 적어도 +4만큼 들여쓰기를 한다.

연속된 줄이 여럿인 경우 들여 쓰기를 +4 이상으로 변경할 수 있다.
일반적으로 두 개의 연속 줄은 문법상 병렬 요소로 시작하는 경우에만 동일한 들여 쓰기 수준을 사용한다.

[가로맞춤](#463-가로맞춤)에 관한 Section 4.6.3에서, 특정 토큰을 이전 행과 정렬하기 위해 공백을 사용하는 권장되지 않는 관행을 다룬다.

> 🚩 기본적인 [들여쓰기](#42-들여쓰기-2-spaces)를 +4로 한 경우 가독성을 위해 줄변경 들여쓰기를 적어도 +8로 하는것이 좋다.

### 4.6 공백
#### 4.6.1 수직 공백(빈 줄)
하나의 빈 줄은 항상 이럴 때 나타난다:

1. 연속적인 멤버나 클래스의 초기화 사이: 필드, 생성자, 메소드, 중첩 클래스, 정적 초기화 그리고 인스턴스 초기화
	* 예외: 두 개의 연속된 필드 사이의 빈 줄은 선택적이다(둘 사이에 아무 코드도 없는 경우). 그러한 빈 줄은 필드의 논리적 그룹을 형성하는 용도로 사용된다.
	* 예외: enum 상수의 빈 줄은 3.8.1 절에서 다룬다.

2. 이 문서의 다른 Section에서 요구되는 경우(Section 3. [소스 파일 구조](#3-소스-파일-구조)나 Section 3.3. [Import statements](#33-import-statements) 같은)

하나의 빈 줄은 가독성을 높이기 위해 어디에서나 사용할 수 있다. 예를들어, 코드를 논리적 영역들로 나눌때 영역 사이에 사용한다. 
첫 번째 멤버 나 초기화 앞의 빈 줄, 클래스의 마지막 멤버 나 초기화 뒤에 오는 빈 줄은 권장하지 않는다.

연속된 `다수의` 빈 줄은 허용되나, 필수(또는 권장) 사항은 아니다

#### 4.6.2 수평 공백(띄어쓰기)
Language 또는 기타 스타일 규칙에서 요구하는 경우 외에, literal, comments및 Javadoc을 제외하고, 단일 ASCII 공간(띄어쓰기)은 다음 위치에만(`only`) 나타난다.

1. `if`, `for`, `catch` 같은 예약어를, 같은 행의 뒤에 오는 여는 괄호(`(`)에서 분리
2. `else`, `catch` 같은 예약어를, 같은 행에서 앞에 오는 닫는 중괄호(`}`)에서 분리
3. 여는 중괄호(`{`) 앞에, 다음 두 가지 예외를 뺀 모든 경우 사용
* ```@SomeAnnotation({a, b})``` (공백 미사용)
* ```String[][] x = {{"foo"}};``` ( 아래 8번 항목, `{{` 사이 공백 미사용)
On both sides of any binary or ternary operator. This also applies to the following "operator-like" symbols:
4. 임의의 이항 또는 삼항 연산자의 앞뒤에 사용. 이것은 "operator-like" 기호에도 적용된다.
* 인접한 타입 바운딩의 ampersand(`&`) 연산자에서: ```<T extends Foo & Bar>```
* catch 구분에서 다수의 Exception을 처리하는 파이프(`|`) 연산자에서: ```catch (FooException | BarException e)```
* 개선된 for(foreach) 문의 콜론(`:`) 연산자 에서
* 람다표현식의 화살표에서: ```(String str) -> str.length()```

하지만, 다음 두가지는 제외된다.

* 두 개의 `::` 콜론에서, ```Object::toString```
* dot(`.`) 연산자에서. ```object.toString()```
5. , : ; 혹은 캐스팅 할때 닫는 괄호 뒤에서 사용
// 더블 슬래시에서 양쪽에 사용. 여러 수의 공백이 허용되지만 필수사항은 아니다.
변수의 선언문 사이에서 List list
배열 선언문 사이에서 공백 선택
new int[] {5, 6}andnew int[] { 5, 6 } 둘 다 가능
타입 애너테이션이나 대괄호에서 사용
이 규칙은 라인의 시작이나 끝에서 추가 공간을 요구하거나 금지하는 것은 아니다. 그것은 내부 공간만을 다룬다.
## References
- [Google Java Style Guide](https://google.github.io/styleguide/javaguide.html)
- [Code Conventions for the Java by Sun](https://www.oracle.com/java/technologies/javase/codeconventions-introduction.html)