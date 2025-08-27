# 꼬띠샵(Cotie Shop) 클론코딩 퍼블리싱 프로젝트

## 프로젝트 개요
- 반려동물 전문 쇼핑몰 **Cotie Shop** 웹사이트를 클론코딩한 퍼블리싱 프로젝트입니다.
- **HTML5 + CSS3 + JavaScript(jQuery 포함)** 기반으로 제작되었으며,  
  애니메이션, 슬라이드, 반응형 레이아웃 등 시각적 인터랙션과 접근성을 고려하였습니다.
- 상업적 목적이 아닌 **퍼블리싱 학습용** 클론코딩 프로젝트입니다.

---

## 주요 기능 및 특징

### 🎨 퍼블리싱 & 마크업
- 시멘틱 태그(`header`, `nav`, `section`, `article`, `footer`) 활용으로 구조화된 마크업.
- 웹 접근성:
  - 모든 주요 이미지에 `alt` 속성 적용.
  - 키보드 접근성을 고려한 포커스 가능한 메뉴 및 버튼.
  - 대비도 준수 및 텍스트 가독성 고려.
- Reset CSS를 적용하여 브라우저별 스타일 차이 최소화.

### ✨ 애니메이션 효과
- **AOS 라이브러리**를 사용하여 스크롤 시 섹션별 Fade-Up, Fade-In 효과 적용.
- 브랜드 섹션 Hover 시 배경 오버레이와 아이콘 등장 애니메이션.
- Footer 영역에 Wave 애니메이션(`@keyframes footer-up`) 적용.
- Hover 시 이미지 전환(기본 이미지 → 대체 이미지, Scale-Up 효과).
- 텍스트 마키 애니메이션(`@keyframes marquee`)으로 텍스트가 좌측으로 무한 반복 이동.

### 🖱️ 호버 효과
- GNB(Global Navigation Bar) 메뉴 Hover 시 드롭다운 서브 메뉴 등장.
- "buy shop" 버튼 Hover 시 **언더라인 SVG 애니메이션** 출력.
- 브랜드 영상 영역 Hover 시 **Play 아이콘**과 배경 오버레이 노출.
- 인스타그램 썸네일 Hover 시 **흑백(Grayscale) 효과** 적용.

### 📜 스크롤 효과
- 특정 스크롤 위치에 도달 시 장난감 아이콘(`.toy`)에 **회전 애니메이션(`toy_rote`)** 부여.
- 모바일 해상도에서 슬라이드 요소에 `fade-up` 애니메이션 자동 적용.

### 📱 반응형 레이아웃
- **media.css**를 활용해 860px, 540px 이하에서 레이아웃 최적화.
- 860px 이하:
  - 데스크탑 메뉴(GNB) 숨기고 모바일 토글 메뉴(`.m_gnb`) 활성화.
  - Header 내 일부 버튼 크기 축소 및 단순화.
- 540px 이하:
  - 슬라이드 2열 그리드화, 인스타 피드 2x2 구조로 재배치.
  - 버튼 크기 확대 및 텍스트 크기 축소.
- Flexbox를 적극 활용하여 가변적인 레이아웃 제공.

---

## 기술 스택
- **HTML5 / CSS3 / JavaScript(ES6)**
- **jQuery**: GNB Hover 이벤트, 슬라이드 제어.
- **AOS(Animate On Scroll)**: 스크롤 애니메이션.
- **Custom Font (jt-font)** + Google Fonts (Libre Baskerville, Noto Sans KR).

---

## 폴더 구조
```
project-root
├── index.html        # 메인 HTML
├── css/
│   ├── reset.css     # Reset 스타일
│   ├── main.css      # 주요 스타일
│   ├── media.css     # 반응형 스타일
├── js/
│   └── main.js       # 인터랙션 및 이벤트 처리
├── img/              # 이미지 에셋 (로고, 배경, 아이콘 등)
└── font/             # 커스텀 폰트
```

---

## 실행 방법
1. 저장소 클론
   ```bash
   git clone [repo-url]
   cd project-root
   ```
2. 로컬에서 실행  
   - Live Server(또는 브라우저 직접 실행)으로 `index.html` 열기.

---

## 배운 점
- **시멘틱 마크업**과 **웹접근성 고려**의 중요성.
- 다양한 **CSS 애니메이션 & Hover 효과 구현** 방법 학습.
- **반응형 퍼블리싱**: Desktop-Tablet-Mobile 단계별 대응 전략.
- **AOS 활용**: 최소한의 코드로 매끄러운 스크롤 애니메이션 구현.
- **jQuery 슬라이드 제어**: 간단한 로직으로 이미지 캐러셀 구성.

---

## 참고 자료
- 원본 사이트: [https://cotieshop.co.kr](https://cotieshop.co.kr)
- [AOS Documentation](https://michalsnik.github.io/aos/)
