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
강조색은 연구실 홈페이지, CV와 같은 `#c8102e`다. 화면 글은 영문이고, 왼쪽 위에는 연구실 로고 대신
이름을 둔다.

Research의 네 분야는 연구실 홈페이지 `research.html`의 분야와 이름과 순서가 같고, 제목은 해당
분야로 연결한다. 연구실 쪽 분야명이나 `id`가 바뀌면 이 페이지도 함께 고친다. 소개 문단은 운영체제
커널을 포함한 저수준 소프트웨어 보호를 중심으로 쓴다. 공개되지 않은 연구나 시스템의 이름은 쓰지 않는다.

## 구성 순서

Research → Openings → Publications → Teaching.

Publications는 최근 3개 출판 연도와 그 이후 연도를 펼쳐 보이고, 이전 연도는 페이지의 스크립트가
접는다. 연도가 바뀌어도 손댈 것이 없다.

### 논문 목록

**논문은 이 저장소에서 직접 고치지 않는다.** `BEGIN GENERATED PERSONAL PUBLICATIONS`와
`END GENERATED PERSONAL PUBLICATIONS` 주석 사이는 `CV_dhkwon` 저장소의 `data/publications.json`으로
생성하며, 직접 고친 내용은 다음 생성 때 지워진다. 그 저장소에서 데이터를 고치고
`tools/render_publications.py`를 실행하면 이 페이지, 연구실 홈페이지, CV의 논문이 함께 바뀐다.
디자인을 바꾸려고 이 구역의 마크업을 고칠 때는 생성 도구도 함께 고친다.

- 약칭과 두 자리 연도(`ATC '26`) → 제목 → 저자 → 학회·저널명 순으로 표시한다. 등급과 권·호·쪽은
  표시하지 않는다.
- 출판 전 논문은 학회명 뒤에 `· to appear`, 정식 권호 전 온라인 공개는 `· online`을 붙인다.
- 링크는 `Paper`와 `Code`만 표시한다. 공식 논문 페이지가 없으면 PDF를 `Paper`로 연결한다.
- 프리프린트는 싣지 않는다.
- 논문 제목과 저자 이름은 출판사 원문을 확인한 경우에만 변경한다.

### 그 밖의 표기

- Teaching의 `S`는 Spring, `F`는 Fall이다. 두 자리 연도를 쓰며 페이지에 범례를 유지한다.
- 내용을 변경할 때 footer의 `Last updated` 날짜도 함께 갱신한다.

## 내용 출처

- **Publications**: `CV_dhkwon`의 `data/publications.json`에서 생성한다.
- **Teaching**: `CV_dhkwon`의 `cv/teaching.tex`와 과목·학기가 같아야 한다. 자동으로 맞춰지지 않으므로
  양쪽을 함께 고친다. 과목 순서는 서로 다르다.
- **Research**: 분야 이름과 순서는 연구실 홈페이지를 따른다. CV에는 Research Interests를 넣지 않는다.
- **`assets/kwon-cv.pdf`**: CV 저장소에서 빌드한 결과물을 복사한다. 연구실 홈페이지의
  `assets/cv/kwon-cv.pdf`와 항상 같은 파일이어야 한다.

연구실 홈페이지는 별도 저장소인 [`cslab-pnu/cslab-pnu.github.io`](https://github.com/cslab-pnu/cslab-pnu.github.io)에
있다.

## 이메일 표기

크롤러가 주소를 그대로 긁지 못하도록, 마크업에는 아이디와 도메인을 나눠 두고
(`data-u` / `data-d`) 페이지 로드 시 스크립트가 합쳐 `mailto:` 링크를 만든다. 연구실 홈페이지와
같은 방식이다.
