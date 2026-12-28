# donghyun-kwon.github.io

권동현 개인 홈페이지 소스. GitHub Pages로 <https://donghyun-kwon.github.io/> 에 배포된다.

단일 페이지(`index.html`) 구성이며, 빌드 과정이 없다. CSS와 스크립트가 파일 안에 모두 들어
있으므로 `index.html`을 고쳐 `main`에 푸시하면 1분 내에 반영된다.

```
index.html                 # 페이지 전체 (인라인 CSS + 이메일 조립 스크립트)
assets/donghyun-kwon.jpg   # 프로필 사진
assets/kwon-cv.pdf         # CV (원본: CV_dhkwon 저장소에서 빌드 후 복사)
```

## 디자인

연구실 홈페이지와 같은 스타일을 쓴다. 흑백 바탕에 빨강(`--red`) 하나로 강조하고, 글꼴은
Noto Sans KR이며, 밝은 화면만 있다. 색과 크기는 `index.html`의 `:root` 변수로 정한다.

Research의 네 분야는 연구실 홈페이지 `research.html`의 분야와 이름과 순서가 같고, 제목은 해당
분야로 연결한다. 연구실 쪽 분야명이나 `id`가 바뀌면 이 페이지도 함께 고친다.

## 구성 순서

Research → Openings → Publications → Teaching.

Publications는 최근 3개 출판 연도와 채택 논문이 있는 향후 연도를 펼쳐 보인다.
그 이전 실적은 `<details class="more">` 안에 접는다. 새 출판 연도로 넘어가면
가장 오래된 노출 연도를 접고 `<summary>` 문구의 논문 수를 함께 갱신한다.

논문 제목에는 링크를 걸지 않고 아래 뱃지를 순서대로 붙인다. 해당 링크가 없으면 생략한다.

1. `Paper` — 출판사 또는 학회의 공식 논문 페이지. 공식 페이지 링크가 없고 DOI만 확인되면
   `https://doi.org/<DOI>`를 연결하되 이름은 `Paper`로 유지한다. 공식 학회 페이지에서
   본문·영상·슬라이드 등을 제공하는 경우 해당 페이지를 우선한다.
2. `PDF` — 공개적으로 이용할 수 있으며 PDF 파일로 직접 연결되는 경우에만 표시한다.
3. `Code` — 공개 구현 저장소로 연결한다. 기존 코드 뱃지 스타일(`class="b code"`)을 유지한다.

확인된 DOI(예: `10.1145/...`)는 해당 `li`의 `data-doi`에 기록하고 별도 DOI 뱃지는
표시하지 않는다. 논문별로 같은 목적의 링크를 중복으로 달지 않는다.

### 항목 표기 규칙

- 각 `li`는 `<strong class="abbr">ATC '26</strong>`처럼 학회·저널 약칭과 두 자리 연도로 시작한다.
  연구실 홈페이지 Publications의 같은 `data-pub-id` 항목과 똑같이 적는다.
- 제목 → 저자 → 학회·저널명, 연도 → 확인된 권·호·쪽 또는 논문번호 순으로 표시한다.
- 학회는 `전체 학회명 (약칭), 연도` 형식을 쓴다. 약칭이 없는 기존 명칭은 그대로 둔다.
- 저널은 `저널명 (약칭이 있으면 병기), 연도`를 기본으로 쓴다. 보조 줄은 확인된 값만
  `Vol. 12, No. 3, pp. 10–18` 또는 `Vol. 172, Article 105174` 형식으로 표시하고,
  정식 권호 날짜를 따로 표기할 때는 `Issue: …, January 2027`처럼 적는다.
- 채택됐지만 아직 출판되지 않은 항목에는 연도 뒤에 `(Accepted)`를 붙인다. 공개 링크가 없으면
  빈 뱃지를 표시하지 않는다.
- 온라인 공개연도와 정식 권호연도가 다르면 두 날짜를 구분해 표시한다. 온라인 공개연도로 묶은 항목에는 `(Online publication)`을 명시하고 권호 정보는 별도 줄에 남긴다.
- 논문 제목과 저자 이름은 출판사 원문을 확인한 경우에만 변경한다. 대소문자나 이름 순서가 다르다는 이유만으로 일괄 치환하지 않는다.
- Teaching의 `S`는 Spring, `F`는 Fall이다. 두 자리 연도를 쓰며 페이지에 범례를 유지한다.
- 내용을 변경할 때 footer의 `Last updated` 날짜도 함께 갱신한다.

## 내용 출처

Publications · Teaching 항목은 `CV_dhkwon` 저장소의 LaTeX
소스(`cv/*.tex`)와 같은 내용이다. **CV를 고치면 이 페이지도 함께 고쳐야 한다**
(자동 동기화 없음). `assets/kwon-cv.pdf`도 CV 저장소에서 빌드한 결과물을 수동으로 복사한
것이다.

연구실 홈페이지는 별도 저장소인 [`cslab-pnu/cslab-pnu.github.io`](https://github.com/cslab-pnu/cslab-pnu.github.io)에
있다.

## 이메일 표기

크롤러가 주소를 그대로 긁지 못하도록, 마크업에는 아이디와 도메인을 나눠 두고
(`data-u` / `data-d`) 페이지 로드 시 스크립트가 합쳐 `mailto:` 링크를 만든다. 연구실 홈페이지와
같은 방식이다.
