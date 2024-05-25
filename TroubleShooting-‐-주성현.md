
# 트러블 슈팅 2일차 init 코드 작성 중

- **문제**

네비게이션 뷰 title을 없애고 싶음

- **해결방법**

```jsx
app:labelVisibilityMode="unlabeled"
```

저 코드를 사용해 라벨 제거

- **알게된 점**

안되는 것은 없다

***
# `bottomNavigation` Bar가 길게 보이던 버그

## 문제 사항

bottomNabigation을 설정 하고보니 밑에 Bar가 길게 보이는 현상이 발생 하였습니다.

![탭바가 긴 버그발생.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/1a0b9b6f-b1ab-4e17-beb3-600c204608b5/%ED%83%AD%EB%B0%94%EA%B0%80_%EA%B8%B4_%EB%B2%84%EA%B7%B8%EB%B0%9C%EC%83%9D.png)

[사진설명: 아이콘이 Bar 높이보다 조금 위에 있는 모습]

왜 그런지 이유를 살펴보기위해 제가 설정한 bottomNabigation에다가 색을 줘봤습니다. 

![색을 적용해봤음.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/324b6833-6c3a-46ec-94ba-69a325bccd4c/%EC%83%89%EC%9D%84_%EC%A0%81%EC%9A%A9%ED%95%B4%EB%B4%A4%EC%9D%8C.png)

[사진설명: 설정한bottomNabigation에다가만 색을 모습]

사진을 보면 제가 설정한 bottomNabigation에다가 색을 줬는데 그 곳만 색이 입혀졌고 그 밑에 또다른 색깔로 표시 되어있는 현상을 발견하였습니다.

![미리보기.PNG](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/70b54e2e-6be9-47be-a14a-1d2d0da31105/%EB%AF%B8%EB%A6%AC%EB%B3%B4%EA%B8%B0.png)

[사진설명: 실행화면과 다르게 xml 미리보기 화면은 밑에 빈공간이 없다]

추가로 xml 미리보기로 확인을 해보면 정상적으로 잘 색이 그려져 있는 모습입니다.

마지막으로 theme값에도 컬러를 입혀보았습니다.

![미리보기theme.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/db682108-5244-4d59-8e8c-674f98f55570/%EB%AF%B8%EB%A6%AC%EB%B3%B4%EA%B8%B0theme.png)

[사진설명: 마지막으로 theme값에 black 컬러 값을 준 모습]

아니나 다를까 밑에 어떠한 공간이 있고 그곳만 색상이 변경되지 않는 모습을 확인할 수 있었습니다.

여러가지 테스트를 해본 후 마지막으로 의심이 갈만한곳은 MainActivity.kt 밖에 없었습니다. 즉, 뭔가 코드상의 문제가 있다는것입니다.

현재 안드로이드 Iguana버전을 쓰고있는데 Iguana버전으로 최근에 넘어오면서 Activity생성 시 자동으로 생성되는 코드가 눈에 보였습니다.

```kotlin
        ViewCompat.setOnApplyWindowInsetsListener(findViewById(R.id.main)) { v, insets ->
            val systemBars = insets.getInsets(WindowInsetsCompat.Type.systemBars())
            v.setPadding(systemBars.left, systemBars.top, systemBars.right, systemBars.bottom)
            insets
        }
```

이 코드는 Iguana 버전부터 생겨났으며 윈도우 Inset을 처리하기 위해 사용이됩니다.

즉, 스크린 경계 부분에 있는 시스팀 UI 요소들 ( Status Bar, Navigation Bar등 )로 부터의 여백처리를 하기위한 코드입니다.

여기서 눈 여겨 볼것은 setPadding 부분입니다.

제가 bottomNavigaion Bar를 맨밑에다가 나뒀기 때문에 Padding의 여백처리에 의해 맨밑에 여백공간이 생겨 버린 것입니다!

## 해결 방법

setPadding에서 systemBar.bottom을 0으로 설정하면서 Padding되어있던 설정을 0으로 만들어 주어 해결하였습니다!

- 해결코드

```kotlin
        ViewCompat.setOnApplyWindowInsetsListener(findViewById(R.id.main)) { v, insets ->
            val systemBars = insets.getInsets(WindowInsetsCompat.Type.systemBars())
            v.setPadding(systemBars.left, systemBars.top, systemBars.right, 0)
            insets
        }
```

## 만약 저 코드를 주석 처리한다면?

![오류.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/cc146b78-c47c-491d-a7c0-f7f6f52645c7/%EC%98%A4%EB%A5%98.png)

위 와같이 상태바와 Textview의 테스트가 겹쳐진 모습입니다.

***
# BottomNavigationBar 근본적인 해결이 안된 버그

BottomNavigationView가 길게 보이던 버그가 발생하여 해결을 하였다고 생각하였습니다.

초기 문제 발생 링크: [`bottomNavigation` Bar가 길게 보이던 버그](https://www.notion.so/bottomNavigation-Bar-92a40f9f15c04f5eb53876fe5d5c5cf2?pvs=21) 

( 추가로 BottomNavigationBar 라고했지만 알고보니 BottomNavigationView 였단 사실 ㅎ.. )

오늘 전체적인 디자인을 수정하던 와중 결국 근본적인 문제가 풀리지 않았던 것이였습니다.

문제 사항은 이렇습니다.

초기에 버그가 발생하여 해결했던 코드는 이러합니다.

```kotlin
        ViewCompat.setOnApplyWindowInsetsListener(findViewById(R.id.main)) { v, insets ->
            val systemBars = insets.getInsets(WindowInsetsCompat.Type.systemBars())
            v.setPadding(systemBars.left, systemBars.top, systemBars.right, 0)
            insets
        }
```

그저 WindowInsetsCompat의 값의 setPadding을 systemBars.bottom(기본값) 에서 0으로 만들어주면서 navigationBar의 padding값을 0으로 만들어 주었었습니다.

다만, 이렇게 해버리니 기본적으로 설정되어있는 padding의 값은 그대로 유지가 되어있던 것이였습니다.

![navigationBar에 의해 bottomnavigationView가 가려짐.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/e2fb1f20-e7fe-41fd-8b2f-ed84aae10c59/navigationBar%EC%97%90_%EC%9D%98%ED%95%B4_bottomnavigationView%EA%B0%80_%EA%B0%80%EB%A0%A4%EC%A7%90.png)

(그림1 이해를 돕기위한 시각 자료)

위 BottomNavigationView가 NavigationBar에 의해 가려진 모습입니다.

근본적인 문제가 해결이 되지 않았기에 해결하기위해, 안드로이드 스튜디오가 이구아나 버전으로 넘어오면서 새로 생긴 
enableEdgeToEdge() 메서드와 Inset에 관한 코드를 좀 더 유심히 찾아 볼 필요가 있었습니다.

여기서 하나 알아낸것이 Android10 이상의 SystemInset에서 홈 동작용 하단 인셋과 뒤로 동작용 좌우 인셋이 새로 생겼다는 것입니다.

![e2e-system-gesture-insets-measurements.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/d8a98c5c-b2c1-4b1b-8668-9b27dbd69c53/e2e-system-gesture-insets-measurements.png)

(그림2 공식문서 자료)

위 그림과 같이 좌우로 40dp의 공간과 아래에 60dp의 시스템 동작을 위한 인셋이 생기게 된것이였습니다.

즉,  이러한 이유로 좌우의 dp값과 하단의 dp값을 제거해줘야 했습니다.

해결코드

```kotlin
        ViewCompat.setOnApplyWindowInsetsListener(binding.clMain) { view, windowInsets ->
            val insets = windowInsets.getInsets(WindowInsetsCompat.Type.systemGestures())
            view.updatePadding(0, insets.top, 0, 0)
            WindowInsetsCompat.CONSUMED
        }
```

참조: https://developer.android.com/develop/ui/views/layout/edge-to-edge?hl=ko#kotlin

위 공식문서를 통해 padding이 설정되어있는 좌우값과 하단값을 0으로 만들어주면서 해결하였습니다.

그렇다면 기존코드와 새로 적용된 코드가 무엇이 달랐던것일까?

의문이 생겼습니다.

어찌됐던 두개의 코드 모두 padding의 값을 새로 적용시켜주는건데 무엇이 달랐을까?

그것의 문제는 바로

```kotlin
        ViewCompat.setOnApplyWindowInsetsListener(findViewById(R.id.main)) { v, insets ->
            val systemBars = insets.getInsets(WindowInsetsCompat.Type.systemBars())
            v.setPadding(systemBars.left, systemBars.top, systemBars.right, 0)
            insets
        }
```

위 기존코드에서 insets을 반환하고 있던것이였습니다.

하단의 padding 자체는 값을 0을 만들어주고 있지만 시스템의 insets을 반환해주면서 시스템 동작을 위한 inset은 그대로 60dp만큼 남아있던 것이였습니다.

즉, 그림1 처럼 BottomNavigationView는 NavigationBar위에 위치해있지만 padding값을 0을 줬기에 맨 아래에 있게 된것이고,

insets 자체는 반환해주기에 BottomNavigationView위에 60dp만큼의 NavigationBar view는 남아 있던 것이였습니다.

```kotlin
       ViewCompat.setOnApplyWindowInsetsListener(binding.clMain) { view, windowInsets ->
            val insets = windowInsets.getInsets(WindowInsetsCompat.Type.systemGestures())
            view.updatePadding(0, insets.top, 0, 0)
            WindowInsetsCompat.CONSUMED
        }
```

결론은 위 코드 처럼  WindowInsetsCompat.CONSUMED을 반환하기에 반환값이던 insets은 소비가되게 되었습니다.

해결된 모습