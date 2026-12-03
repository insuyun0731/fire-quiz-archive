# 🗄️ 소방기술사 미디어 아카이브 (fire-quiz-archive)

소방기술사 AI 스터디 사이트([fire-quiz](https://insuyun0731.github.io/fire-quiz/))에서 오래된 라디오 MP3와 웹툰 이미지를 옮겨 두는 **무료 공개 보관소**입니다.

- 사이트: <https://insuyun0731.github.io/fire-quiz-archive/>
- 저장소: <https://github.com/insuyun0731/fire-quiz-archive>
- GitHub Pages: `main` 브랜치 / 루트(`/`)에서 서빙

## 보관 규칙

| 종류 | 경로 | 비고 |
| --- | --- | --- |
| 라디오 | `audio/YYYY-MM-DD.mp3` | 파일명 날짜가 기준 |
| 웹툰 | `images/webtoon/YYYY-MM-DD/` | `panel/cover.jpg`, `panel/cNN.jpg` |
| 목록 | `manifest.json` | `archive_media.sh`가 자동 갱신, `index.html`이 읽어 표시 |

원본 사이트는 최근 자료만 남기고, 지난 자료의 링크를 이 저장소 주소(`https://insuyun0731.github.io/fire-quiz-archive/…`)로 바꿉니다.

## 옮기는 방법

```bash
# 미리보기(기본 dry-run, 아무것도 바꾸지 않음)
work/archive-tools/archive_media.sh

# 실제 실행
work/archive-tools/archive_media.sh --apply
```

기본값은 **30일 지난 자료**이며 `--days N`으로 바꿀 수 있습니다. 자세한 옵션은 `work/archive-tools/archive_media.sh --help`.

## 라이선스

학습용 개인 자료입니다. 웹툰 이미지는 생성형 AI로 만든 그림입니다.
