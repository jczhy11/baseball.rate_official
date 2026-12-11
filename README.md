# 9회말 2아웃

응원하는 야구팀의 경기 결과(승·패·무)를 입력하면 승률을 자동 계산하고, 승률 이미지를 만들어 공유하는 모바일 웹앱입니다.

- 기준 화면: iPhone 16 Pro (402 × 874)
- 승률 = 승 ÷ (승 + 패), 무승부는 승률 계산에서 제외하고 따로 기록
- 구단별로 기록 저장 (브라우저 localStorage)
- 공유: 기기 공유 시트(Web Share API)로 이미지 전달, 미지원 시 문구 복사
- 글씨체: Pretendard (jsDelivr CDN)

## 실행

별도 빌드 없이 `index.html`을 브라우저로 열면 됩니다.

## GitHub Pages 배포

1. 저장소 → Settings → Pages
2. Branch를 `main`, 폴더를 `/ (root)`로 선택 후 Save
3. 안내되는 주소로 접속

## 수정 가이드

모든 코드가 `index.html` 한 파일에 있습니다.

| 바꾸려는 것 | 찾을 이름 |
| --- | --- |
| 메인 색 | `--navy` |
| 구단 목록 | `const TEAMS` |
| 로고 위 문구 | `경기 승률 입력하고 승요 확인하기` |
| 카드 위치 | `.mid{` 의 padding |
| 버튼 크기 | `.btn{` 의 min-height |
| 배경·카드·로고 이미지 | `BGI=`, `CARD=`, `LOGO=` (base64) |

이미지는 base64로 파일 안에 들어 있어 용량이 큽니다. `BGI="images/bg.jpg"`처럼 경로로 바꾸면 가벼워집니다.
