# Channel Response오류

## 문제점

**FATAL EXCEPTION: main
Process: com.example.ssg_tube, PID: 5305
com.google.gson.JsonSyntaxException: java.lang.IllegalStateException: Expected a string but was BEGIN_OBJECT at line 18 column 24 path $.items[0].snippet.thumbnails 오류가 떴음**

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/73252b1f-4980-4a46-8167-5f1ed99ad6dd/Untitled.png)

## **원인**

**문자열(`Expected a string`)을 예상했지만 객체(`BEGIN_OBJECT`)가 발견되었다는 것**

그런데 스트링으로 해놨는데 왜 객체가 발견 되지?
`@SerializedName("thumbnails") val thumbnails: String`

함정은 channel의 json구조에서 thumnail은 object였다

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/97311770-5a10-479c-8615-1ed380982bac/Untitled.png)

## 해결

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/cd5cf709-6bd6-44a4-aab7-ab3ae8e422ea/Untitled.png)

썸네일 안에 url값을 스트링으로 받는거, high medum default값을 지정해주는 것 따로 바꿔서 해


***
# Search API에서 Channel ID Response부분 JsonSyntax에러

- 문제

SearchResponse에서 Channel ID를 가져와야하는데

**`Process: com.example.ssg_tube, PID: 5305
com.google.gson.JsonSyntaxException: java.lang.IllegalStateException: Expected a string but was BEGIN_OBJECT at line 18 column 24 path $.items[0].snippet.thumbnails`** 오류가 떴음

- 원인

```kotlin
data class SearchItem(
    @SerializedName("id") val id: SearchVideoId,
    @SerializedName("snippet") val snippet: VideoSearchSnippet
)

data class SearchVideoId(
    @SerializedName("kind") val kind: String,
    @SerializedName("videoId") val videoId: String,
    // **@SerializedName("channelId") val channelId : String << 수정전**
)

data class VideoSearchSnippet(
    @SerializedName("publishedAt") val date : Date,
    @SerializedName("title") val title:String, // 검색 결과의 제목입니다.
    @SerializedName("thumbnails") val thumbnails: Map<String,Thumbnail>,
    @SerializedName("description") val description : String,
    **@SerializedName("channelId") val channelId : String << 수정 후**

)

data class Thumbnail(
    @SerializedName("url") val url: String
)
```

갈색 부분으로 표시된 부분이 아이디 객체 밑에 있었다

- 해결방법

수정 후 방법처럼 스니펫  객체 안에 넣어서 구해왔다. → API를 잘 살펴보자