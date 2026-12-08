# 경남 OTC 암기노트

경남제약 일반의약품(OTC) 담당 품목을 외우기 위한 개인 학습용 웹앱입니다.

## 바로 보기

https://githanul.github.io/OTC-STUDY/

- 스마트폰 브라우저에서 열면 홈 화면에 추가해 앱처럼 쓸 수 있습니다.
- 인터넷 연결 없이도 동작합니다(모든 데이터가 `index.html` 안에 들어 있음).

## 배포 메모

이 저장소의 GitHub Pages는 **`gh-pages` 브랜치**(`/` 루트)에서 배포됩니다. `main`만 고치면 사이트에는 반영되지 않으니, 내용을 바꿀 때는 `main`과 `gh-pages` 두 브랜치에 함께 올리거나 GitHub 저장소 Settings → Pages에서 Source를 `main` / `(root)`로 바꿔 주세요.

## 파일

| 파일 | 설명 |
| --- | --- |
| `index.html` | 앱 본체. 데이터가 파일 안에 내장된 단일 파일 웹앱 |
| `drugs.json` | 같은 데이터의 JSON 원본 (다른 도구에서 쓰기 위한 사본) |
| `ankidroid-kyungnam-otc.txt` | AnkiDroid로 가져오기용 텍스트 (탭 구분: 앞/뒤) |

## AnkiDroid로 가져오기

1. `ankidroid-kyungnam-otc.txt`를 내려받습니다.
2. AnkiDroid → 카드 추가 → 파일 가져오기에서 위 파일을 선택합니다.
3. 필드 구분자를 **탭(Tab)** 으로 지정합니다.
