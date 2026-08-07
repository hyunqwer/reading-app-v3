# Reading App

Hot Air Balloon Festival을 주제로 한 영어 리딩 학습 앱입니다. 제목부터 읽기 준비, 영상, 지문 학습, 음성 녹음, 독해, 어휘, 문법, 스토리맵, 요약까지 11단계로 진행됩니다.

## 실행

브라우저 보안 정책상 마이크와 미디어 기능을 안정적으로 사용하려면 로컬 웹 서버로 실행하세요.

```bash
python -m http.server 8000
```

브라우저에서 `http://localhost:8000`을 열면 됩니다.

## 검수용 버전

`review.html`을 열면 완료 조건과 관계없이 상단 메뉴 또는 이전·다음 버튼으로 11개 코너를 자유롭게 이동할 수 있습니다.

- 학습자용: `/index.html`
- 검수용: `/review.html`
- 특정 코너 바로 열기: `/review.html?corner=6`

## 배포

- 진입 파일: `index.html`
- 정적 파일만 사용하므로 GitHub Pages 또는 Firebase Hosting에 배포할 수 있습니다.
- 음성 녹음 기능은 HTTPS 또는 localhost 환경과 사용자의 마이크 권한이 필요합니다.

## 구성

- `index.html`: 전체 학습 흐름과 진행률을 관리하는 단일 진입점
- `review.html`: 완료 조건 없이 코너를 이동하는 검수용 진입점
- `01_Title.html` ~ `11_End.html`: 각 학습 단계
- MP3, MP4, JPG/JPEG: 학습용 미디어
- `firebase.json`: Firebase Hosting 설정
