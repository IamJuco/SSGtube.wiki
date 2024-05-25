# Code Convention

- **함수/메소드명:** 카멜 케이스 (eatDinner)
- **클래스명:** 파스칼 케이스 (MainActivity)

`Button - btn`<br>
`EditText - et`<br>
`TextView - tv`<br>
`ProgressBar - pb`<br>
`Checkbox - chk`<br>
`RadioButton - rb`<br>
`ToggleButton - tb`<br>
`Spinner - spn`<br>
`Menu - mnu`<br>
`ListView - lv`<br>
`GalleryView - gv`<br>
`LinearLayout -ll`<br>
`RelativeLayout - rl`<br>
`FrameLayout - fl`<br>

<html>
<body>
<!--StartFragment--><h1>Github Rules</h1>
<h3><strong>깃허브 규칙</strong></h3>
<ul>
<li>PR</li>
</ul>
<ol>
<li>최종 merge를 위해서 검토를 하는것이 아닌, 코드에대한 고민 또는 의견 받고싶은 부분이있을때도 PR을 할것</li>
<li>reviewer는 2명이상 승인이 떨어지면 merge가능 ( reviewer는 2명 설정 할것 )</li>
</ol>
<h2>Branch</h2>
<ul>
<li>브랜치는 배포용 브랜치인 main 브랜치와 개발용 브랜치인 develop 브랜치로 나누어서 관리할것</li>
<li>기능 단위로 feature branch를 생성하고, 아래의 이슈 단위로 branch를 생성해서 관리할것</li>
<li>브랜치 생성 규칙은 {prefix}/#{issue number}-{feature name}</li>
</ul>
<p>예시) feature/#1-home</p>
<p>예시) fix/#7-home-permissions</p>
<h3>깃헙 커밋 규칙</h3>

작업 타입 | 작업내용
-- | --
feat | 새로운 기능 추가 ( 어댑터,버튼설정 등 )
fix | 버그수정
design | CSS등 사용자 UI 디자인 변경 ( xml 등 )
style | 라인정렬, 패키지분리, strings에 메시지작성등 코드 수정이 없는 경우
add | 이미지추가, vector등 추가
remove | 이미지제거, vector 또는 파일을 삭제할때
rename | 파일혹은 폴더명을 수정할때
comment | 필요한 주석 추가및 변경
build | 라이브러리 추가 등
enhancement | 코드개선, 리뷰 반영등
test | 더미데이터등 테스팅 관련
chore | commit 태그중 무엇도 해당하지 않을경우


<h2>commit 메시지 규칙</h2>
<ul>
<li>제목은 간결하게, 내용은 자세하게</li>
</ul>
<pre><code class="language-jsx">commit태그: commit 제목

commit 내용
</code></pre>
<p>예시 1)</p>
<pre><code class="language-jsx">feat: recyclerview adapter 설정

인기 동영상 리스트를위한 recyclerview adapter 설정
</code></pre>
<p>예시 2)</p>
<pre><code class="language-jsx">design: HomePage 디자인 변경

인기동영상 컨테이너와 카테고리 간격이 너무 좁아서 간격을 margin 5 정도 넓혔음
</code></pre>
<h2>Issue 규칙</h2>
<pre><code class="language-jsx">---
tag: feat
about: HomeFragment 제작
---
💎 문제 사항
&lt;!-- 어떤 문제가 발생했는지 말씀해주세요. --&gt;

📖 참고 사항 (Optional)
&lt;!-- 참조한 문서, 스크린샷 등을 넣어주세요. --&gt;
</code></pre>
## Pull Request

```jsx
---
Issue number: #1
---
설명

---
고민거리 (Optional)

---
구현사진 (Optional)
```