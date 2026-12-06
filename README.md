# TDD

> Trying to make Message-maker-module in TDD way.

**목차**

- [들어가며](#들어가며)
- [이 글의 핵심: TDD의 호흡](#이-글의-핵심-tdd의-호흡)
- [뭐가 좋은 거지?](#뭐가-좋은-거지)
- [어떻게?](#어떻게)
- [결과물 비교](#결과물-비교)
- [준비물](#준비물)
- [바로 따라 해보기](#바로-따라-해보기)
- [실습: GradeManager 만들기](#실습-grademanager-만들기)
- [테스트 1: 메시지1 출력](#테스트-1-메시지1-출력)
- [테스트 2: 메시지2 출력](#테스트-2-메시지2-출력)
- [테스트 3: 메시지3 출력](#테스트-3-메시지3-출력)
- [리팩토링 타임: 이제 패턴이 보인다](#리팩토링-타임-이제-패턴이-보인다)
- [리팩토링 1: 숫자를 배열로](#리팩토링-1-숫자를-배열로)
- [리팩토링 2: isBetween 만들기](#리팩토링-2-isbetween-만들기)
- [리팩토링 3: 규칙이 보이게 0 넣기](#리팩토링-3-규칙이-보이게-0-넣기)
- [리팩토링 4: if-else 없애기](#리팩토링-4-if-else-없애기)
- [리팩토링 5: 반복 구문을 루프로](#리팩토링-5-반복-구문을-루프로)
- [돌아보며: 호흡 기록표](#돌아보며-호흡-기록표)
- [다음 라운드는 다음 시간에](#다음-라운드는-다음-시간에)

---

## 들어가며

- TDD... 많이 들어봤을 것이다. 절판된 채수원 아저씨 책도 사보고 유튜브도 봤는데, 바쁜 업무를 핑계로 적용해 보기가 쉽지 않았다.
  > ps) 오늘 확인해 보니 채수원 아저씨께서 책을 무료로 모두 공개해 놓으신 걸 발견했다. 정말 감사하다. https://repo.yona.io/doortts/blog/issue/1
- 또한 교육용 예제들은 디테일한 절차까지 차근차근 보여주다 보니, 오히려 보는 사람에게 "너무 too much한 방식", "귀찮은 절차가 많은 방식"이라는 느낌을 줄 수도 있을 것 같았다. 특히 책으로 보면 속도감이 느껴지지 않아 더 그럴 수도.
- 나도 그 전에는 TDD하면 뭐가 좋은지 감이 오지 않다가, 최근에 작은 개발 단위부터 적용해 보는 연습을 해 보니, 이걸 하면 뭐가 좋은지 몸으로 느끼고 있다. 이제 내 개발 습관으로 굳어질 듯하다.
- 업무를 하다가 TDD의 묘미를 느낄 수 있는 심플한 모듈 개발이 있어서, 각색해서 기록해 보려고 한다. (원래는 텍스트 파일 파싱하는 모듈로 예제를 잡았는데, 이게 더 단순하면서 효과적인 것 같아서 바꿨다.)
- 기초적인 예제이지만, 나처럼 "TDD를 왜 하는지" 궁금했던 사람들에게 조금이나마 도움이 되면 좋겠다.

## 이 글의 핵심: TDD의 호흡

책으로 보면 잘 이해가 안 가는 게 있는데, 바로 **반복되는 호흡**이다. 이 글에서 전달하고 싶은 건 사실 이거 하나다.

```
👀 반복 패턴 포착  →  ✍️ 효율화 코드를 (일단) 써 본다  →  🔴 에러 발생 확인  →  🛠️ 에러 고치기(테스트도 늘리기)  →  🟢 초록불  →  (다시 👀)
```

1. 👀 **포착**: 코드를 보다 보면 반복되는 패턴이 눈에 들어온다. (테스트를 막 늘리는 중이라면 "이번엔 이 케이스!")
2. ✍️ **시도**: 더 나은 코드를 **일단 써 본다.** 완벽하지 않아도 된다. 틀리면 테스트가 알려주니까.
3. 🔴 **에러 확인**: 테스트를 돌려서 에러가 나는지 본다. 에러는 실패가 아니라 **테스트가 해 주는 말**이다.
4. 🛠️ **고침**: 에러 메시지가 알려주는 곳만 고친다. 필요하면 테스트 케이스를 늘린다.
5. 🟢 **초록불**: 통과하면 다음 패턴으로.

이 글의 모든 단계는 이 틀로 쓰여 있다. 읽을 때는 **박스 색깔만 따라가도 된다.**

> [!CAUTION]
> 🔴 **빨간불**: 이런 빨간 박스가 나오면 "테스트가 에러를 잡았다"는 뜻이다.

> [!TIP]
> 🟢 **초록불**: 이런 초록 박스가 나오면 "통과, 다음으로 가자"는 뜻이다.

이 글에서 빨간불은 총 6번 나온다. 매번 "에러 났네…"가 아니라 "테스트가 알려줬네, 오케이" 하고 읽어 보자. 그 감각이 TDD의 전부다.

## 뭐가 좋은 거지?

- 리팩토링을 빨리, 많이 할 수 있다.
- (테스트 → 리팩토링) 사이클을 반복하다 보면 어느새 야무진 코드가 완성되어 있을 것이다.

## 어떻게?

- 테스트 코드를 먼저 작성해 놓고 시작하기 때문에, 리팩토링 전후의 테스트 결과가 동일하다면 내가 한 리팩토링이 유효하다고 판단할 수 있기 때문이지.

## 결과물 비교

### 이랬던 로직이

```java
if( 0 <= point && point < 500){
    grade = 1;
}else if ( 500 <= point && point < 1000){
    grade = 2;
}else if ( 1000 <= point && point < 1500){
    grade = 3;
    if(!prize.equals(""))
        grade = 4;
} .....
.
.
 else if ( 3500 <= point && point < 4000){
    grade = 13;
    if(!prize.equals(""))
        grade = 14;
}else if ( 4000 <= point){
    grade = 15;
    if(!prize.equals(""))
        grade = 16;

}
.
.
생략
.
.
switch (grade) {
    case 1:
    case 9:
        message = "메시지1";
        break;
    case 2:
    case 10:
        message = "메시지2";
        break;
    .
    .
    생략
    .
    .
    default:
        break;
}
```

### 요렇게 컴팩트해지더라

```java
public static Object getGradeMessage(String position, double point, String prize) {
    String resultMessage = messages[0];
    double[] points = getPointsArrayByPosition(position);
    for (int i = 0; i < points.length - 1; i++) {
        if (isBetween(point, points[i], points[i + 1]))
            resultMessage = messages[i];
    }
    return resultMessage;
}
```

> 위 코드는 이 글에서 만들어 갈 `GradeManager`의 최종 모습이다. (이번 글에서는 메시지1~3 구간까지 만든다. prize 처리 같은 나머지는 다음 라운드에서 이어진다.)

### 장점

1. 반복되는 리팩토링에만 집중했을 뿐인데, 끝나고 보면 밀도 높은 코드가 완성되어 있다. 나조차도 이런 코드를 짜리라고는 예상하지 못했는데, 어느새 완성되어 있었다.
2. 작은 단위의 문제 해결을 빠르게 반복하다 보니, 일단 재미있고 몰입이 된다. 리듬을 타는 느낌이 들었다.
3. 테스트 케이스와 객체 설계가 자동으로 같이 만들어진다.
4. 내가 미처 생각하지 못했던 로직상의 구멍을 발견하고 보완할 기회가 많이 포착된다.

### 단점

1. 단점이 있을까 했는데, 나의 경우는 리팩토링에 몰두하다 보니 초면에 바로 해석되지 않는, 현학적인 코드가 완성되는 경우가 많은 것 같다.
   자기만족으로는 좋지만, 다른 유지보수 개발자가 코드를 처음 보고 해석하는 데 시간을 들여야 한다면, 오히려 과도한 리팩토링이 유지보수성을 떨어뜨릴 수 있겠다는 생각이 들었다. 읽기 좋은 코드를 염두에 두고, 상식적인 선에서 리팩토링해야 할 듯하다.

## 준비물

- 객체지향
- junit, mockito 써 보기 (이번 글에서는 JUnit만 쓴다)
- 이클립스 (명령줄로도 돌릴 수 있다. 바로 아래 참고)

## 바로 따라 해보기

이 레포를 받아서 테스트가 돌아가는 것부터 확인해 보자. 아래 명령은 레포 루트에서 실행한다. (JDK 설치 필요)

```bash
git clone https://github.com/MinSikMoon/tdd.git
cd tdd

# Linux / Mac
mkdir -p target/classes
javac -encoding utf-8 -cp "lib/*" -d target/classes src/main/module/*.java src/test/module/*.java
java -cp "lib/*:target/classes" org.junit.runner.JUnitCore test.module.GradeManagerTest
```

- Windows에서는 `-cp "lib/*:target/classes"`의 `:`를 `;`로 바꿔 준다. (`mkdir`도 `mkdir target\classes`로)
- 맨 마지막에 `OK (3 tests)`가 나오면 성공이다. 이게 이 글이 도달하는 최종 상태다.
- **이 글의 🔴를 직접 보고 싶다면:** 아래 `diff`의 `-` / `+`대로 `GradeManager.java`를 고치기 **전과 후에** 위 명령을 돌려 보자. 에러 메시지 문구는 JDK 버전이나 OS 언어에 따라 조금 다를 수 있다.
- 이클립스라면 테스트 파일에서 `Run As → JUnit Test`. 이 글의 원래 스크린샷은 이클립스 기본인 JUnit 5였는데, 레포의 코드는 JUnit 4(`lib/junit.jar`)로 맞춰 놓았다. 그래서 테스트 코드가 `import org.junit.Test` + `public void` 모양이다.

## 실습: GradeManager 만들기

### 요구사항

> 직무가 사원일 때

| Prize | Point | Message |
| :---: | --- | --- |
| X | 0 이상 500 미만 | 메시지1 |
| X | 500 이상 1000 미만 | 메시지2 |
| X | 1000 이상 1500 미만 | 메시지3 |
| O | 1000 이상 1500 미만 | 메시지4 |
| X | 1500 이상 2000 미만 | 메시지5 |
| O | 1500 이상 2000 미만 | 메시지6 |
| X | 2000 이상 | 메시지7 |
| O | 2000 이상 | 메시지8 |

> 직무가 관리자일 때

| Prize | Point | Message |
| :---: | --- | --- |
| X | 2000 이상 2500 미만 | 메시지1 |
| X | 2500 이상 3000 미만 | 메시지2 |
| X | 3000 이상 3500 미만 | 메시지3 |
| O | 3000 이상 3500 미만 | 메시지4 |
| X | 3500 이상 4000 미만 | 메시지5 |
| O | 3500 이상 4000 미만 | 메시지6 |
| X | 4000 이상 | 메시지7 |
| O | 4000 이상 | 메시지8 |

- 업무 중에 어떤 사람의 영업실적 point에 따라서 각각 다른 메시지를 만들어 줘야 하는 로직이 있었다. (원래 인자가 몇 개 더 있는데, 예제의 간결성을 위해 간단하게 각색했다.)
- 표에서 보듯 prize(수상 여부)가 메시지를 바꾸는 건 메시지4부터다.
- 기존 레거시는 위 "이랬던 로직이"처럼 짜여 있었다.

### 위와 같이 짰을 때 장점은?

- 그냥 봐도 코드가 요구사항 표와 1대1로 매칭되면서, 이게 무슨 일을 하는 로직인지 이해할 수 있다.
- 그래서 다음 유지보수 개발자가 빠르게 팔로우업 할 수 있다.

### 단점은?

- 일단 코드 길이가 길고, 코드 패턴이 반복되면서 중복이 많다.
- 그래서 grade 측정 기준이 바뀌어 수정해야 할 때 여러 부분을 반복적으로 고쳐야 한다.

### 내가 원하는 리팩토링 후의 모습

```java
message1 = gradeManager.getGradeMessage("사원", 1555, "");
message2 = gradeManager.getGradeMessage("사원", 1555, "bronze"); //bronze는 prize의 이름
message3 = gradeManager.getGradeMessage("관리자", 3055, "bronze");
```

- 요런 식으로 gradeManager라는 객체의 `getGradeMessage(직무, point, prize)` 함수를 쓰면, 필요한 message를 간편히 받아볼 수 있게끔 만들고 싶다.

### 프로젝트 생성

```
TDD-EXAM-1
├─ src
│  ├─ main
│  │  └─ module
│  │     └─ GradeManager.java      ← 아직 없다고 치자
│  └─ test
│     └─ module
│        └─ GradeManagerTest.java
├─ .classpath
└─ .project
```

- 요렇게 프로젝트 하나 생성해 준다. 여기서부터 만들어 나갈 것이다.
- (원래 글에서는 `GradeManager`를 먼저 만들어 놓고 시작했는데, 이번에는 정석대로 **없는 상태에서** 간다. 그래야 첫 번째 🔴가 보인다.)

---

## 테스트 1: 메시지1 출력

➕ **시작**: 먼저 테스트부터 쓴다. 직무가 사원일 때 point가 0~499이면, prize 유무에 상관없이 "메시지1"을 받을 수 있어야 한다.

```java
package test.module;

import static org.junit.Assert.assertEquals;

import org.junit.Test;

import main.module.GradeManager;

public class GradeManagerTest {

    @Test
    public void 메시지1_테스트() {
        assertEquals(GradeManager.MESSAGE_1, GradeManager.getGradeMessage("사원", 0, ""));
        assertEquals(GradeManager.MESSAGE_1, GradeManager.getGradeMessage("사원", 0, null));
        assertEquals(GradeManager.MESSAGE_1, GradeManager.getGradeMessage("사원", 0, "some prize"));
        assertEquals(GradeManager.MESSAGE_1, GradeManager.getGradeMessage("사원", 499, ""));
        assertEquals(GradeManager.MESSAGE_1, GradeManager.getGradeMessage("사원", 499, null));
        assertEquals(GradeManager.MESSAGE_1, GradeManager.getGradeMessage("사원", 499, "some prize"));
    }
}
```

테스트 케이스를 작성만 했는데도, 설계가 몇 개 나왔다.

1. `GradeManager`에 메시지들을 `MESSAGE_1`, `MESSAGE_2`.. 와 같은 상수로 관리한다. (enum으로 가도 되지만, 이번 예제에서는 `static final` 상수로 간다.)
2. 함수가 static이다.
3. prize가 null로 들어가는 경우도 생각해야 한다.
4. prize의 유무는 빈 문자("")를 넣어 주는지, 아닌지로 판별한다.

### 🔴 빨간불 ① 아직 GradeManager가 없다

> [!CAUTION]
> 🔴 **빨간불**: 컴파일 에러 (이클립스에서는 빨간 줄)
>
> ```
> src/test/module/GradeManagerTest.java:7: error: package main.module does not exist
> import main.module.GradeManager;
>                   ^
> src/test/module/GradeManagerTest.java:13: error: cannot find symbol
>         assertEquals(GradeManager.MESSAGE_1, GradeManager.getGradeMessage("사원", 0, ""));
>                      ^
>   symbol:   variable GradeManager
>   location: class GradeManagerTest
> ... (이하 생략)
> 25 errors
> ```

- 이 빨간불이 하는 말은 "`GradeManager`랑 `MESSAGE_1`이랑 `getGradeMessage()`가 필요해!" 이다. 이게 곧 설계다.

### 🛠️ 고침: 빈 껍데기부터

- 이클립스에서 <kbd>ctrl</kbd> + <kbd>1</kbd>을 누르거나 빨간 부분을 클릭해서 만들러 간다. (`Create constant 'MESSAGE_1' in type 'GradeManager'`)
- 단, 이클립스가 만들어 주는 `MESSAGE_1`은 `Object MESSAGE_1 = null`이다. 함수도 `null`을 돌려주면 `null == null`이라 **아무것도 안 했는데 우연히 통과**해 버린다. 그래서 상수에는 값을 넣고, 함수는 일부러 빈 껍데기(`null`)로 둔다.

```java
package main.module;

public class GradeManager {

    public static final String MESSAGE_1 = "메시지1";

    public static Object getGradeMessage(String position, double point, String prize) {
        return null;
    }
}
```

### 🔴 빨간불 ② 빈 껍데기는 통과하지 못한다

> [!CAUTION]
> 🔴 **빨간불**
>
> ```
> 1) 메시지1_테스트(test.module.GradeManagerTest)
> java.lang.AssertionError: expected:<메시지1> but was:<null>
>
> FAILURES!!!
> Tests run: 1,  Failures: 1
> ```

- 컴파일은 되는데 테스트는 실패한다. "메시지1을 기대했는데 null이 왔어!" 정확하다.

### 🛠️ 고침: 가짜 구현

- 이제 이 빨간불을 초록불로 바꿔 주는 것에만 집중하자. 제일 쉬운 방법은 그냥 `MESSAGE_1`을 돌려주는 것이다. 하드코딩, 말 그대로 **가짜 구현**이다. (데이터 타입은 나중에 수정해 주어야 한다.)

```diff
     public static Object getGradeMessage(String position, double point, String prize) {
-        return null;
+        return MESSAGE_1;
     }
```

### 🟢 초록불

> [!TIP]
> 🟢 **초록불**: `OK (1 test)`

- 해당 모듈이 위 6개 케이스에 대해 "메시지1"이라는 문자열을 뱉어 주는 게 요구사항의 끝이라면, `GradeManager`는 완성되었다고 보면 된다.
- 하지만 우리의 요구사항은 저것보다는 좀 더 많은 케이스를 충족시켜 줘야 하지. 케이스를 하나씩 추가해 보면 이제 테스트 실패가 뜰 것이다. 그러면 초록불로 만들어 주기 위해 또 수정하고, 리팩토링을 해 나가는 거다.

### 관리자도 넣어 보자: 이번엔 🟢 바로 통과

```java
        //관리자
        assertEquals(GradeManager.MESSAGE_1, GradeManager.getGradeMessage("관리자", 2000, ""));
        assertEquals(GradeManager.MESSAGE_1, GradeManager.getGradeMessage("관리자", 2000, null));
        assertEquals(GradeManager.MESSAGE_1, GradeManager.getGradeMessage("관리자", 2000, "some prize"));
        assertEquals(GradeManager.MESSAGE_1, GradeManager.getGradeMessage("관리자", 2499, ""));
        assertEquals(GradeManager.MESSAGE_1, GradeManager.getGradeMessage("관리자", 2499, null));
        assertEquals(GradeManager.MESSAGE_1, GradeManager.getGradeMessage("관리자", 2499, "some prize"));
```

> [!TIP]
> 🟢 **초록불**: 로직 수정 없이 테스트가 통과했다.

- 빨간불 없이 바로 통과했다는 건 "새로 짤 코드가 없었다"는 신호다. 이로써 `GradeManager`가 `MESSAGE_1`을 뽑아 주는 것에 대해서는 검증 끝.

## 테스트 2: 메시지2 출력

➕ **시작**: `메시지2_테스트`를 만들어 보자. `메시지1_테스트`를 복붙해서 이름과 값만 고치면 된다.

```java
    @Test
    public void 메시지2_테스트() {
        //사원
        assertEquals(GradeManager.MESSAGE_2, GradeManager.getGradeMessage("사원", 500, ""));
        assertEquals(GradeManager.MESSAGE_2, GradeManager.getGradeMessage("사원", 500, "some prize"));
        assertEquals(GradeManager.MESSAGE_2, GradeManager.getGradeMessage("사원", 999, ""));
        assertEquals(GradeManager.MESSAGE_2, GradeManager.getGradeMessage("사원", 999, "some prize"));

        //관리자
        assertEquals(GradeManager.MESSAGE_2, GradeManager.getGradeMessage("관리자", 2500, ""));
        assertEquals(GradeManager.MESSAGE_2, GradeManager.getGradeMessage("관리자", 2500, "some prize"));
        assertEquals(GradeManager.MESSAGE_2, GradeManager.getGradeMessage("관리자", 2999, ""));
        assertEquals(GradeManager.MESSAGE_2, GradeManager.getGradeMessage("관리자", 2999, "some prize"));
    }
```

`MESSAGE_2`가 없으니 빨간 줄이 뜬다. 상수만 만들어 주고 돌려 보면...

```diff
     public static final String MESSAGE_1 = "메시지1";
+    public static final String MESSAGE_2 = "메시지2";
```

### 🔴 빨간불

> [!CAUTION]
> 🔴 **빨간불**
>
> ```
> 1) 메시지2_테스트(test.module.GradeManagerTest)
> org.junit.ComparisonFailure: expected:<메시지[2]> but was:<메시지[1]>
>
> FAILURES!!!
> Tests run: 2,  Failures: 1
> ```

- 당연히 fail이 떠 주신다... 메시지2가 아니라 메시지1이 리턴돼서 fail이 났다고 한다.
- 💡 에러 메시지 읽는 법: `expected:<메시지[2]> but was:<메시지[1]>`에서 대괄호 `[ ]` 안이 **서로 다른 부분**이다.

### 🛠️ 고침

- 이제 이 빨간불을 초록불로 바꿔 주는 것에만 집중해서 로직을 수정하러 가 보자.

```diff
     public static Object getGradeMessage(String position, double point, String prize) {
+        if (position.equals("사원")) {
+            if (500 <= point && point < 1000)
+                return MESSAGE_2;
+        } else if (position.equals("관리자")) {
+            if (2500 <= point && point < 3000)
+                return MESSAGE_2;
+        }
         return MESSAGE_1;
     }
```

### 🟢 초록불

> [!TIP]
> 🟢 **초록불**: `OK (2 tests)`

- 오케이, 두 번째 테스트 케이스도 통과했다.
- 슬슬 뭔가 코드의 중복이 보이고 패턴 같은 게 보인다. 몸이 근질거리지만 좀만 참고 테스트 3을 만들러 가자. (👀는 조금 있다가)

## 테스트 3: 메시지3 출력

➕ **시작**: 테스트 2랑 똑같다. 메시지3 테스트를 만들어 주고, 테스트가 통과되도록 만들어 보자.

```java
    @Test
    public void 메시지3_테스트() {
        //사원
        assertEquals(GradeManager.MESSAGE_3, GradeManager.getGradeMessage("사원", 1000, ""));
        assertEquals(GradeManager.MESSAGE_3, GradeManager.getGradeMessage("사원", 1000, "some prize"));
        assertEquals(GradeManager.MESSAGE_3, GradeManager.getGradeMessage("사원", 1499, ""));
        assertEquals(GradeManager.MESSAGE_3, GradeManager.getGradeMessage("사원", 1499, "some prize"));

        //관리자
        assertEquals(GradeManager.MESSAGE_3, GradeManager.getGradeMessage("관리자", 3000, ""));
        assertEquals(GradeManager.MESSAGE_3, GradeManager.getGradeMessage("관리자", 3000, "some prize"));
        assertEquals(GradeManager.MESSAGE_3, GradeManager.getGradeMessage("관리자", 3499, ""));
        assertEquals(GradeManager.MESSAGE_3, GradeManager.getGradeMessage("관리자", 3499, "some prize"));
    }
```

`MESSAGE_3` 상수를 만들어 주고 돌려 보면...

```diff
     public static final String MESSAGE_2 = "메시지2";
+    public static final String MESSAGE_3 = "메시지3";
```

### 🔴 빨간불

> [!CAUTION]
> 🔴 **빨간불**
>
> ```
> 1) 메시지3_테스트(test.module.GradeManagerTest)
> org.junit.ComparisonFailure: expected:<메시지[3]> but was:<메시지[1]>
>
> FAILURES!!!
> Tests run: 3,  Failures: 1
> ```

### 🛠️ 고침

```diff
         if (position.equals("사원")) {
             if (500 <= point && point < 1000)
                 return MESSAGE_2;
+            if (1000 <= point && point < 1500)
+                return MESSAGE_3;
         } else if (position.equals("관리자")) {
             if (2500 <= point && point < 3000)
                 return MESSAGE_2;
+            if (3000 <= point && point < 3500)
+                return MESSAGE_3;
         }
         return MESSAGE_1;
```

### 🟢 초록불

> [!TIP]
> 🟢 **초록불**: `OK (3 tests)`

> 💡 참고: 위 요구사항 표대로라면 1000~1499(관리자는 3000~3499)에 prize가 **있는** 경우는 메시지3이 아니라 메시지4다. 테스트 3의 `"some prize"` 케이스는 아직 prize 처리를 하지 않은 상태의 임시 기대값이고, 이 부분은 다음 라운드에서 만나게 된다.

---

## 리팩토링 타임: 이제 패턴이 보인다

메시지3 출력 기능까지 작동하고 테스트도 통과한 `GradeManager`다. (이걸 리팩토링 전 **AS-WAS**로 하자.)

```java
package main.module;

public class GradeManager {

    public static final String MESSAGE_1 = "메시지1";
    public static final String MESSAGE_2 = "메시지2";
    public static final String MESSAGE_3 = "메시지3";

    public static Object getGradeMessage(String position, double point, String prize) {
        if (position.equals("사원")) {
            if (500 <= point && point < 1000)
                return MESSAGE_2;
            if (1000 <= point && point < 1500)
                return MESSAGE_3;
        } else if (position.equals("관리자")) {
            if (2500 <= point && point < 3000)
                return MESSAGE_2;
            if (3000 <= point && point < 3500)
                return MESSAGE_3;
        }
        return MESSAGE_1;
    }
}
```

- 이대로 두어도 문제는 없지만, 리팩토링을 해서 동일 로직의 반복을 줄여 보자.
- 여기서부터는 **👀로 시작하는 라운드**다. 테스트 3개가 든든하게 받쳐 주니까, 마음 편하게 **일단 시도**해 보자. 틀리면 🔴가 알려줄 거다.

## 리팩토링 1: 숫자를 배열로

👀 **포착**: position을 체크하고 point 범위를 분기해 주는 게 반복된다. 범위 숫자들부터 배열로 빼 보자.

✍️ **시도**: `employeePoints`, `managerPoints` 배열을 만들어서 숫자를 갈아 끼운다. (배열이 아직 없으면 빨간 줄이 뜨니, 만들어 준다.)

```diff
     public static final String MESSAGE_3 = "메시지3";
+    private static double[] employeePoints = { 500, 1000, 1500 };
+    private static double[] managerPoints = { 2500, 3000, 3500 };
 
     public static Object getGradeMessage(String position, double point, String prize) {
         if (position.equals("사원")) {
-            if (500 <= point && point < 1000)
+            if (employeePoints[0] <= point && point < employeePoints[1])
                 return MESSAGE_2;
-            if (1000 <= point && point < 1500)
+            if (employeePoints[1] <= point && point < employeePoints[2])
                 return MESSAGE_3;
         } else if (position.equals("관리자")) {
-            if (2500 <= point && point < 3000)
+            if (managerPoints[0] <= point && point < managerPoints[1])
                 return MESSAGE_2;
-            if (3000 <= point && point < 3500)
+            if (managerPoints[1] <= point && point < managerPoints[2])
                 return MESSAGE_3;
         }
         return MESSAGE_1;
```

> [!TIP]
> 🟢 **초록불**: `OK (3 tests)`. 빨간불 없이 바로 통과.

#### 위 케이스를 통해서 TDD 장점을 하나 더 알 수 있다.

#### 그게 뭐냐면, 리팩토링을 안심하고 할 수 있다는 점이다.

- 예를 들어 메소드의 동작은 그대로인데 코드만 다른 모양으로 수정했다고 할 때, 과연 코드를 고치기 전과 고친 후의 메소드가 똑같이 동작하고 있다는 걸 어떻게 보장할 수 있을까?
- 위의 예제에서는 이를 보장할 수 있다. 왜냐하면 테스트 코드를 만들어 놓았기 때문이다. 리팩토링 전후 모두 테스트를 통과했기에, 우리는 `GradeManager`의 `getGradeMessage()` 메소드가 리팩토링 전과 똑같이 작동하고 있다고 말할 수 있다.
- **테스트 코드를 만들어 놓았기에, 우리는 안심하고 코드를 리팩토링 할 수 있다.**

## 리팩토링 2: isBetween 만들기

👀 **포착**: point가 기준이 되는 숫자들 사이에 있는지 체크하는 구문이 길다.

✍️ **시도**: "특정 수 이상, 특정 수 미만"인지를 boolean으로 알려 주는 함수를 만들어서 간결하게 만들어 보자. 쓰는 쪽부터 고치면 `isBetween`이 없으니 빨간 줄이 뜬다. 만들러 가자.

```java
boolean isBetween(double point, double sameAndUpperThan, double belowThan)
```

```diff
         if (position.equals("사원")) {
-            if (employeePoints[0] <= point && point < employeePoints[1])
+            if (isBetween(point, employeePoints[0], employeePoints[1]))
                 return MESSAGE_2;
-            if (employeePoints[1] <= point && point < employeePoints[2])
+            if (isBetween(point, employeePoints[1], employeePoints[2]))
                 return MESSAGE_3;
         } else if (position.equals("관리자")) {
-            if (managerPoints[0] <= point && point < managerPoints[1])
+            if (isBetween(point, managerPoints[0], managerPoints[1]))
                 return MESSAGE_2;
-            if (managerPoints[1] <= point && point < managerPoints[2])
+            if (isBetween(point, managerPoints[1], managerPoints[2]))
                 return MESSAGE_3;
         }
         return MESSAGE_1;
     }
+
+    private static boolean isBetween(double point, double sameAndUpperThan, double belowThan) {
+        return (sameAndUpperThan <= point && point < belowThan) ? true : false;
+    }
 }
```

> [!TIP]
> 🟢 **초록불**: `OK (3 tests)`. 요렇게 만들어 보고 테스트를 돌리면 통과한다. 나머지들도 다 `isBetween`으로 교체 ㄱㄱ !!

## 리팩토링 3: 규칙이 보이게 0 넣기

👀 **포착**: 메시지들도 그냥 배열의 요소로 만들면 되겠다는 생각이 든다. 그런데 그러려면 "0 이상"에 대한 로직도 명시적으로 있어야 규칙이 보일 것 같다.

✍️ **시도**: `employeePoints`와 `managerPoints`의 첫 요소에 0을 추가해 보자. (**일단 이것만** 고치고 돌려 본다.)

```diff
-    private static double[] employeePoints = { 500, 1000, 1500 };
-    private static double[] managerPoints = { 2500, 3000, 3500 };
+    private static double[] employeePoints = { 0, 500, 1000, 1500 };
+    private static double[] managerPoints = { 0, 2500, 3000, 3500 };
```

### 🔴 빨간불

> [!CAUTION]
> 🔴 **빨간불**: 3개 전부 실패
>
> ```
> 1) 메시지1_테스트(test.module.GradeManagerTest)
> org.junit.ComparisonFailure: expected:<메시지[1]> but was:<메시지[2]>
> 2) 메시지2_테스트(test.module.GradeManagerTest)
> org.junit.ComparisonFailure: expected:<메시지[2]> but was:<메시지[3]>
> 3) 메시지3_테스트(test.module.GradeManagerTest)
> org.junit.ComparisonFailure: expected:<메시지[3]> but was:<메시지[1]>
>
> FAILURES!!!
> Tests run: 3,  Failures: 3
> ```

- 숫자 하나 넣었을 뿐인데 다 깨졌다. 이제 points 배열의 0번 인덱스에 위치한 수가 0이 되었기 때문이다. (모든 인덱스가 한 칸씩 밀렸다.)
- 테스트가 없었다면 이런 실수는 한참 뒤에야 발견했을 거다.

### 🛠️ 고침

- 메소드 로직을 수정해서 다시 초록색으로 맞춰 주겠다. 인덱스를 한 칸씩 밀고, 0 이상 구간이 메시지1이 되도록 한다.

```diff
     public static Object getGradeMessage(String position, double point, String prize) {
+        String resultMessage = MESSAGE_1;
         if (position.equals("사원")) {
             if (isBetween(point, employeePoints[0], employeePoints[1]))
-                return MESSAGE_2;
+                return MESSAGE_1;
             if (isBetween(point, employeePoints[1], employeePoints[2]))
+                return MESSAGE_2;
+            if (isBetween(point, employeePoints[2], employeePoints[3]))
                 return MESSAGE_3;
         } else if (position.equals("관리자")) {
             if (isBetween(point, managerPoints[0], managerPoints[1]))
-                return MESSAGE_2;
+                return MESSAGE_1;
             if (isBetween(point, managerPoints[1], managerPoints[2]))
+                return MESSAGE_2;
+            if (isBetween(point, managerPoints[2], managerPoints[3]))
                 return MESSAGE_3;
         }
-        return MESSAGE_1;
+        return resultMessage;
     }
```

> [!TIP]
> 🟢 **초록불**: `OK (3 tests)`

- 그리고 뭔가 숫자끼리 규칙성이 보이는 것 같다. (`[0],[1]` → 메시지1, `[1],[2]` → 메시지2, `[2],[3]` → 메시지3)

## 리팩토링 4: if-else 없애기

👀 **포착**: 직무를 체크해서 분기시켜 주는 if-else 안의 구문이 똑같이 반복되는 게 찝찝하다. 뭐 때문에 분기시켜 주는 걸까? 잘 보면 로직을 타는 배열이 `employeePoints`냐 `managerPoints`냐의 차이밖에 없다.

✍️ **시도 ①**: 배열을 만들어 주는 메소드 `getPointsArrayByPosition`을 만들어서, 두 분기를 똑같은 모양으로 맞춰 보자.

```diff
     public static Object getGradeMessage(String position, double point, String prize) {
         String resultMessage = MESSAGE_1;
+        double[] points = getPointsArrayByPosition(position);
         if (position.equals("사원")) {
-            if (isBetween(point, employeePoints[0], employeePoints[1]))
+            if (isBetween(point, points[0], points[1]))
                 return MESSAGE_1;
-            if (isBetween(point, employeePoints[1], employeePoints[2]))
+            if (isBetween(point, points[1], points[2]))
                 return MESSAGE_2;
-            if (isBetween(point, employeePoints[2], employeePoints[3]))
+            if (isBetween(point, points[2], points[3]))
                 return MESSAGE_3;
         } else if (position.equals("관리자")) {
-            if (isBetween(point, managerPoints[0], managerPoints[1]))
+            if (isBetween(point, points[0], points[1]))
                 return MESSAGE_1;
-            if (isBetween(point, managerPoints[1], managerPoints[2]))
+            if (isBetween(point, points[1], points[2]))
                 return MESSAGE_2;
-            if (isBetween(point, managerPoints[2], managerPoints[3]))
+            if (isBetween(point, points[2], points[3]))
                 return MESSAGE_3;
         }
         return resultMessage;
     }
 
+    private static double[] getPointsArrayByPosition(String position) {
+        return position.equals("사원") ? employeePoints : managerPoints;
+    }
+
     private static boolean isBetween(double point, double sameAndUpperThan, double belowThan) {
```

> [!TIP]
> 🟢 **초록불**: `OK (3 tests)`

✍️ **시도 ②**: 이제는 두 분기의 로직이 완벽하게 동일하므로 if-else를 없앨 수 있겠지.

```diff
         double[] points = getPointsArrayByPosition(position);
-        if (position.equals("사원")) {
-            if (isBetween(point, points[0], points[1]))
-                return MESSAGE_1;
-            if (isBetween(point, points[1], points[2]))
-                return MESSAGE_2;
-            if (isBetween(point, points[2], points[3]))
-                return MESSAGE_3;
-        } else if (position.equals("관리자")) {
-            if (isBetween(point, points[0], points[1]))
-                return MESSAGE_1;
-            if (isBetween(point, points[1], points[2]))
-                return MESSAGE_2;
-            if (isBetween(point, points[2], points[3]))
-                return MESSAGE_3;
-        }
+        if (isBetween(point, points[0], points[1]))
+            resultMessage = MESSAGE_1;
+        if (isBetween(point, points[1], points[2]))
+            resultMessage = MESSAGE_2;
+        if (isBetween(point, points[2], points[3]))
+            resultMessage = MESSAGE_3;
         return resultMessage;
```

> [!TIP]
> 🟢 **초록불**: `OK (3 tests)`. 확 짧아졌다.

## 리팩토링 5: 반복 구문을 루프로

👀 **포착**: 이제 `isBetween` 구문이 3번 반복된다. 안의 인자랑 메시지만 바뀐다. 뭔가 루프를 쓰면 될 것 같은 느낌이 든다.

✍️ **시도 ①**: 먼저 메시지들을 배열에 넣어서 규칙성을 발견하기 쉽게 만들어 주자.

```diff
     private static double[] managerPoints = { 0, 2500, 3000, 3500 };
+    private static String[] messages = { MESSAGE_1, MESSAGE_2, MESSAGE_3 };
 
     public static Object getGradeMessage(String position, double point, String prize) {
-        String resultMessage = MESSAGE_1;
+        String resultMessage = messages[0];
         double[] points = getPointsArrayByPosition(position);
         if (isBetween(point, points[0], points[1]))
-            resultMessage = MESSAGE_1;
+            resultMessage = messages[0];
         if (isBetween(point, points[1], points[2]))
-            resultMessage = MESSAGE_2;
+            resultMessage = messages[1];
         if (isBetween(point, points[2], points[3]))
-            resultMessage = MESSAGE_3;
+            resultMessage = messages[2];
         return resultMessage;
     }
```

> [!TIP]
> 🟢 **초록불**: `OK (3 tests)`. 오, 뭔가 for 루프로 바꾸기 쉬운 모양이 됐다. 자신감 뿜뿜

✍️ **시도 ②**: 이제 for 루프로 바꿔서 돌려 보자.

```diff
         double[] points = getPointsArrayByPosition(position);
-        if (isBetween(point, points[0], points[1]))
-            resultMessage = messages[0];
-        if (isBetween(point, points[1], points[2]))
-            resultMessage = messages[1];
-        if (isBetween(point, points[2], points[3]))
-            resultMessage = messages[2];
+        for (int i = 0; i < points.length; i++) {
+            if (isBetween(point, points[i], points[i + 1]))
+                resultMessage = messages[i];
+        }
         return resultMessage;
```

### 🔴 빨간불

> [!CAUTION]
> 🔴 **빨간불**: 이번엔 값이 틀린 게 아니라 **예외**가 터졌다.
>
> ```
> 1) 메시지1_테스트(test.module.GradeManagerTest)
> java.lang.ArrayIndexOutOfBoundsException: Index 4 out of bounds for length 4
> 	at main.module.GradeManager.getGradeMessage(GradeManager.java)
> 2) 메시지2_테스트(test.module.GradeManagerTest)
> java.lang.ArrayIndexOutOfBoundsException: Index 4 out of bounds for length 4
> 3) 메시지3_테스트(test.module.GradeManagerTest)
> java.lang.ArrayIndexOutOfBoundsException: Index 4 out of bounds for length 4
>
> FAILURES!!!
> Tests run: 3,  Failures: 3
> ```

- 왜? `isBetween` 비교문을 보면 `i + 1` 인덱스를 넣어 주는 게 있는데, 이게 배열의 인덱스 최대값을 넘어가니까 OutOfIndex가 되는 거다.

### 🛠️ 고침

- 그럼 for 구문 속의 최대값에 -1을 해 주면 통과될까? 시도해 보자.

```diff
-        for (int i = 0; i < points.length; i++) {
+        for (int i = 0; i < points.length - 1; i++) {
             if (isBetween(point, points[i], points[i + 1]))
                 resultMessage = messages[i];
         }
```

> [!TIP]
> 🟢 **초록불**: `OK (3 tests)`. 오오오 잘 돌아간다 ㅠㅜ

---

## 돌아보며: 호흡 기록표

지금까지 한 일을 기록표로 보면, 같은 틀이 계속 반복된 게 보인다.

| 라운드 | 👀 시작 | ✍️ 시도 | 결과 | 🛠️ 고침 |
| --- | --- | --- | --- | --- |
| 테스트 1 | 메시지1이 필요하다 | 테스트부터 작성 | 🔴 컴파일 에러 → 🔴 `null` | 빈 껍데기 → 가짜 구현 `return MESSAGE_1` |
| 테스트 2 | 메시지2가 필요하다 | 테스트 복붙 | 🔴 메시지2 기대, 메시지1 | 조건 `if` 추가 |
| 테스트 3 | 메시지3이 필요하다 | 테스트 복붙 | 🔴 메시지3 기대, 메시지1 | 조건 `if` 추가 |
| 리팩토링 1 | 숫자가 반복된다 | 배열로 빼기 | 🟢 | |
| 리팩토링 2 | 비교 구문이 길다 | `isBetween` | 🟢 | |
| 리팩토링 3 | 규칙이 안 보인다 | 배열 앞에 0 | 🔴 3건, 인덱스가 밀림 | 인덱스를 한 칸씩 밀기 |
| 리팩토링 4 | if-else 안이 똑같다 | 배열 선택 메소드, if-else 제거 | 🟢 | |
| 리팩토링 5 | `isBetween`이 반복된다 | 메시지 배열 → for 루프 | 🔴 3건, `ArrayIndexOutOfBounds` | `length - 1` |

### 리팩토링 후 : TO-BE

```java
package main.module;

public class GradeManager {

    public static final String MESSAGE_1 = "메시지1";
    public static final String MESSAGE_2 = "메시지2";
    public static final String MESSAGE_3 = "메시지3";
    private static double[] employeePoints = { 0, 500, 1000, 1500 };
    private static double[] managerPoints = { 0, 2500, 3000, 3500 };
    private static String[] messages = { MESSAGE_1, MESSAGE_2, MESSAGE_3 };

    public static Object getGradeMessage(String position, double point, String prize) {
        String resultMessage = messages[0];
        double[] points = getPointsArrayByPosition(position);
        for (int i = 0; i < points.length - 1; i++) {
            if (isBetween(point, points[i], points[i + 1]))
                resultMessage = messages[i];
        }
        return resultMessage;
    }

    private static double[] getPointsArrayByPosition(String position) {
        return position.equals("사원") ? employeePoints : managerPoints;
    }

    private static boolean isBetween(double point, double sameAndUpperThan, double belowThan) {
        return (sameAndUpperThan <= point && point < belowThan) ? true : false;
    }
}
```

### getGradeMessage만 놓고 보면

요랬던 게.

```java
    public static Object getGradeMessage(String position, double point, String prize) {
        if (position.equals("사원")) {
            if (500 <= point && point < 1000)
                return MESSAGE_2;
            if (1000 <= point && point < 1500)
                return MESSAGE_3;
        } else if (position.equals("관리자")) {
            if (2500 <= point && point < 3000)
                return MESSAGE_2;
            if (3000 <= point && point < 3500)
                return MESSAGE_3;
        }
        return MESSAGE_1;
    }
```

요렇게 다듬어졌다.

```java
    public static Object getGradeMessage(String position, double point, String prize) {
        String resultMessage = messages[0];
        double[] points = getPointsArrayByPosition(position);
        for (int i = 0; i < points.length - 1; i++) {
            if (isBetween(point, points[i], points[i + 1]))
                resultMessage = messages[i];
        }
        return resultMessage;
    }
```

## 작은 걸 고치는 데 집중하다 보니 어느새 코드가 다듬어져 있더라

- TO-BE 코드의 모습을 갖추기까지, 우리는 그저 AS-WAS 코드의 매우 작은 부분을 고쳐 보고, 테스트를 돌려 보고, 다시 고쳐 보기를 반복했을 뿐이다.
- TO-BE 코드의 모습을 미리 설계하지 않았다. 그저 눈앞에 닥친 작은 리팩토링만을 반복했을 뿐이다. 그런데 어느새 컴팩트하게 다듬어진 로직이 만들어져 있다.
- 중간에 🔴가 두 번 나왔지만(리팩토링 3, 5), 테스트가 바로 알려 줘서 한 번에 한 가지씩만 고치면 됐다. **에러가 무서운 게 아니라, 에러가 안 나는 게 무서운 거다.**
- 요게 기존에 로직을 만들던 방식과 TDD의 차이점이라고 느껴졌다.
- 다시 한번 더, 우리가 리팩토링을 자신감 있게 할 수 있었던 이유는? = **테스트 코드가 갖춰져 있었기 때문에.**
- 사실 요기까지만 해도 TDD가 뭔지, 왜 하는 건지, 이걸로 얻는 결과가 뭔지 거의 다 느낌이 왔을 거라 본다. 앞으로는 지금까지 했던 행위들의 반복이다.

## 다음 라운드는 다음 시간에

- 테스트 4 만드는 것은 다음 시간에 써야겠다.
- 힌트 하나: 지금 테스트 3개가 **한 번도 건드리지 않은 구간**이 있다. (사원 1500 이상은 어떤 메시지가 나올까?) 직접 돌려 보면 다음 🔴가 보일 것이다.
