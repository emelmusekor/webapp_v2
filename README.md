# 우리 반 교류 활동 준비

해외 친구와 하는 교류 활동을 AI 도구로 준비해 보는 수행형 검사 웹앱입니다. Google 번역, Canva, Adobe Express, YouTube Shorts, Instagram 화면을 본뜬 다섯 단계로 되어 있고, 단계마다 성취수행 예시를 하나씩 측정합니다. 제출하면 그 단계에서 다시 생각할 질문이나 좋은 선택이었던 까닭이 나옵니다.

- 주소: https://emelmusekor.github.io/webapp_v2/

## 파일

| 파일 | 내용 |
|---|---|
| `index.html` | 화면 틀. 아래 네 파일을 차례로 불러옵니다 |
| `module1_brand_core_v3.js` | 단계 목록, 단계 이동, 저장, 화면 모양 |
| `module1_art.js` | 교실 사진, 짧은 영상, 게시물 그림(SVG) |
| `module1_brand_q123_v3.js` | 1~3단계(번역, 그림 만들기, 사진 고치기) |
| `module1_brand_q45_v3.js` | 4~5단계(동영상, 공유 전 점검) |

## 고치기

파일을 나누어 불러오는 페이지라서 로컬 서버로 엽니다. 폴더에서 `python -m http.server 8000`을 실행하고 `http://localhost:8000`으로 들어갑니다. main 브랜치에 올리면 위 주소에 반영됩니다.
