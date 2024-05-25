# viewmodel scope의 범위 잘못 설정

### 

### 문제 발생

```kotlin
lateinit property requestResponse has not been initialized
```

### 원인

뷰모델에서 viewModelScope의 범위를 잘못 설정했었습니다.

### 해결방법 및 코드

requestResponse가 기존에는 비동기적으로 실행되게 만들어서, items 에서는 값을 받아오지 못해 초기화가 되지 않았습니다. 그래서 스코프를 전체를 묶어주는 방식으로 해결했습니다.


***

# suspend fun, viewmodel scope.launch

### 로그캣 오류 코드

```sql
java.lang.IllegalArgumentException: Unable to create call adapter for class com.example.ssg_tube.data.model.SearchResponse for method YouTubeAPI.videoSearch
```

### 문제사항 및 코드

videoSearch 의 요청 값으로 response data를 불러오지 못한다.

```kotlin
@GET("search")
    suspend fun videoSearch(
// 필수 매개변수@Query("part") part: String,// part 매개변수는 API 응답이 포함하는 search 리소스 속성 하나 이상의 쉼표로 구분된 목록을 지정합니다. 매개변수 값을 snippet로 설정합니다.// 선택 매개변수@Query("q") query: String,// 검색어
        ...
    ): SearchResponse

fun videoResults(query: String) {// videoSearch 를 불러오기 위해선 suspend 를 사용해야 한다.
        resItems.clear()
        viewModelScope.launch {// 코루틴을 사용하여 비동기적으로 실행// videModelScope는 fragment 가 파괴 될 때 중단되어 메모리 누수가 방지됨val requestResponse = apiService.videoSearch(// 비동기적으로 실행되기 때
                part = "snippet",
                query = query,
                maxResults = 5,
                order = "relevance",
                type = "video",
                videoType = "any"
            )

            val items = requestResponse.items
            for (item in items) {
                val thumbnail = item.snippet.thumbnails["default"]!!.url
                val title = item.snippet.title
                resItems.add(SearchItemModel(title = title, url = thumbnail))
            }
            searchResult()
        }
    }
```

### 해결 과정

기존에 코드가 fun videoSearch 로 되어있었는데 suspend fun 으로 바꿔주고 뷰모델에서 데이터를 불러오기위해 viewModelScope.launch 를 사용해주었다.

### 정리

suspend 를 쓰고나서는 뷰모델의 값을 가져오는 쪽에서 쓰레드로 비동기적인 실행이 가능하도록 해야한다.


***
# infinite scroll view

infinite scroll view 는 다른 말로 endless scroll, ultimate scroll 이라고도 불린다.

### 트러블 슈팅

infinite  scroll view 를 추가하면서 생긴 여러가지 문제 상황 정리

- 문제상황1

```
binding.rvSearch.addOnScrollListener(onScrollListener)

private var onScrollListener: RecyclerView.OnScrollListener =
        object : RecyclerView.OnScrollListener() {
            override fun onScrolled(recyclerView: RecyclerView, dx: Int, dy: Int) {
                if(!recyclerView.canScrollVertically(1)) {
                    viewModel.getNextPage(lastQuery)
                }
            }
        }
```

리사이클러뷰에 스크롤 위치를 감지할 수 있도록 addOnScrollListener를 연결시키고, onScrollListener을 정의했는데,

getNextPage가 불릴때 order을 전달할 수가 없다. (기본순, 최신순, 인기순 에 대해서 각각 설정하기가 이때 어렵게 느껴졌다.)

해결1

1. 뷰모델 안에다가 변수를 하나 설정한다.

```
var currentOrder = ""
```

2. 서치 프래그먼트에서 버튼 클릭시 뷰모델의 해당 변수값을 설정해준다.

```
binding.btnPopular.setOnClickListener {
            viewModel.currentOrder = "viewCount"
            ...
        }
```

이렇게 하면 따로 OnScrollListener에 order을 넣어주지 않아도 뷰모델 안에서 쓸 수 있다.

---

문제 상황2

- SearchResponse 에 있는 nextPageToken 을 뷰모델에 가져와서 써야하는데 가져오는 과정이 어렵게 느껴졌다.

```
data class SearchResponse(
    @SerializedName("nextPageToken") val nextPageToken: String?,
    @SerializedName("items") val items: List<SearchItem>
)
```

기존 레포지토리 구현체 코드

```
override suspend fun getSearch(
        query: String,
        order: String,
        pageToken: String
    ): List<VideoModel> {
        val response = apiService.videoSearch(
            part = "snippet",
            query = query,
            maxResults = 20,
            order = order,
            type = "video",
            videoType = "any",
            pageToken = pageToken
        )
        return response.items.map { it.toVideoModel() }
```

기존 코드에서는 response의 items에 직접 접근해서 얻은 List<SearchItem> 을 매퍼를 통해서 VideoModel로 바꿔주는 방식으로 했었다. 하지만, 이러면 nextPageToken 값을 가져오지 못한다.

수정 및 해결방안

1. data class 생성

토큰 값과 VideoModel 값을 전부 가져오기 위해 데이터 클래스를 새로 생성한다.

```
data class SearchToken(
    val items: List<VideoModel>,
    val nextToken: String?
)
```

2. 레포지토리 구현체 수정

```
override suspend fun getSearch(
        query: String,
        order: String,
        pageToken: String
    ): SearchToken {
        val response = apiService.videoSearch(
            part = "snippet",
            query = query,
            maxResults = 20,
            order = order,
            type = "video",
            videoType = "any",
            pageToken = pageToken
        )

        val nextPageToken = response.nextPageToken
        val videoModels = response.items.map { it.toVideoModel() }
        return SearchToken(items = videoModels, nextToken = nextPageToken)
    }
```

리턴값을 기존 List<VideoModel> 에서 토큰값과 List<VideoModel> 을 전부 가지고 있는 SearchToken 데이터 클래스로 바꿔준다. 그리고, response에서 nextPageToken값을 가져와서 해당 데이터 클래스에 값을 넣어준다.

---

문제상황3: 실제 토큰 값을 뷰모델에서 어떻게 적용해야 할지 잘 모르겠다.

해결방법3

1. 일단 버튼을 눌렀을 때와 스크롤를 최하단으로 내려서 더이상 스크롤을 할 수 없을때로 나누어서 프래그먼트에서 뷰모델의 메서드를 호출한다.

```
// 버튼 클릭 시
binding.btnPopular.setOnClickListener {
            mAdapter.clearItem()
            viewModel.currentOrder = "viewCount"
            viewModel.getSearch(lastQuery, "viewCount")
        }

// 스크롤 최하단 내려갔을 때private var onScrollListener: RecyclerView.OnScrollListener =
        object : RecyclerView.OnScrollListener() {
            override fun onScrolled(recyclerView: RecyclerView, dx: Int, dy: Int) {
                if(!recyclerView.canScrollVertically(1)) {
                    viewModel.getNextPage(lastQuery)
                }
            }
        }
```

2. 뷰모델에서 각각의 메서드에 대해서 정의한다.

```
var nextPageToken: String? = null

fun getSearch(query: String, order: String) {
        viewModelScope.launch {
            val search = repository.getSearch(query, order, "")
            nextPageToken = search.nextToken
            _searchResults.value = search.items
        }
    }
```

getSearch의 경우, 검색을 했을 때만 실행된다. 검색할때는 처음에 pageToken 값을 공백으로 넣어줘야한다.

그러면 응답값으로 nextToken 값과 List<VideoModel> 을 받게 된다. 받은 토큰 값은 나중에 스크롤을 내릴때 써야하기 때문에 다른 변수에 저장하고, List<VideoModel>은 라이브데이터로 설정한다.

```
 fun getNextPage(query: String) {
        viewModelScope.launch {
            nextPageToken?.let { token ->
                val nextSearch = repository.getSearch(query, currentOrder, token)
                nextPageToken = nextSearch.nextToken// nextPageToken 값은 계속 업데이트 합니다.val currentItem = _searchResults.value ?: emptyList()
                _searchResults.value = currentItem + nextSearch.items
            }
        }
    }
```

getNextPage는 스크롤를 하단으로 내려갔을 때 실행되는데, 저장된 nextPageToken 값을 꺼내와서, 다시 그 값을 통해 요청값을 보낸다. 그러면 그에 맞는 다음 nextPageToken 값과 List<VideoModel> 이 불러와진다.

그러면, 기존 live data 값과 새로 불러온 리스트를 더해서 라이브 데이터에 새로 설정해준다.

이후에는 프래그먼트에서 옵져브를 통해서 어댑터에 값을 갱신해준다!