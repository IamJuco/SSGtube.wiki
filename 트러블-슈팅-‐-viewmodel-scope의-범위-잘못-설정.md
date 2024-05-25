### 문제 발생

```kotlin
lateinit property requestResponse has not been initialized
```

### 원인

뷰모델에서 viewModelScope의 범위를 잘못 설정했었습니다.

### 해결방법 및 코드

requestResponse가 기존에는 비동기적으로 실행되게 만들어서, items 에서는 값을 받아오지 못해 초기화가 되지 않았습니다. 그래서 스코프를 전체를 묶어주는 방식으로 해결했습니다.