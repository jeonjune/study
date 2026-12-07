# 공부 지도 (study-map)

과목마다 **지도 · 사전 · 현황** 세 장으로 정리하는 정적 웹사이트.

```
study-map/
├── index.html          홈: 과목 고르기
├── README.md
├── favicon.svg       탭 아이콘 (SVG)
├── favicon.ico       탭 아이콘 (구형 브라우저용 16·32·48px)
├── apple-touch-icon.png  폰 홈 화면 아이콘 (180px)
├── dev/                과목 1: 개발
│   ├── index.html      개발 업계 전체 지도
│   ├── dictionary.html 개발 지식 사전 (용어 230개, 흐름 8개)
│   └── trends.html     2027 개발 업계 현황 (2026년 12월 기준)
└── finance/            과목 2: 금융·경제
    ├── index.html      금융·경제 지도 (돈의 흐름도, 4부 12칸)
    ├── dictionary.html 금융·경제 사전 (용어 114개, 흐름 7개)
    └── trends.html     2027 경제 현황 (2026년 12월 7일 기준)
```

새 과목은 `finance/`처럼 폴더를 하나 만들고 같은 세 파일을 넣은 뒤, 홈(`index.html`)에 카드를 추가한다.

## 배포 (Cloudflare Pages)

- Framework preset: None
- Build command: 비워둠
- Build output directory: 비워둠 (저장소 맨 위)

`main` 브랜치에 push하면 자동으로 다시 배포된다. 다른 브랜치에 push하면 미리보기 배포가 생긴다.

## 참고

- 사전의 '설명 가능' 체크는 브라우저 localStorage에 저장된다. 기기·브라우저마다 따로다.
- 용어 풀이는 이해를 돕기 위한 쉬운 설명이다. 정확한 정의는 공식 문서로 확인한다.
- 금융·경제 내용은 공부 정리이며 투자 조언이 아니다.
