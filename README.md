# ✝ 복음 암기 앱 — 설치 안내

## 📱 안드로이드에 앱으로 설치하는 방법

### 방법 1 — GitHub Pages로 배포 (무료, 추천)

1. https://github.com 에서 무료 계정을 만드세요
2. 새 Repository를 생성합니다 (이름 예: `gospel-memory`)
3. 이 폴더의 **모든 파일**을 그대로 업로드합니다
   - index.html
   - manifest.json
   - sw.js
   - icons/ 폴더 전체
4. Repository Settings → Pages → Source: `main` branch → Save
5. 몇 분 후 `https://[아이디].github.io/gospel-memory` 주소가 생성됩니다

**안드로이드 폰에서:**
6. Chrome으로 위 주소에 접속
7. 주소창 오른쪽 점 세 개 메뉴(⋮) → **"홈 화면에 추가"** 또는 **"앱 설치"**
8. 설치 완료! 앱 아이콘이 홈 화면에 생깁니다 ✓

---

### 방법 2 — 로컬 서버로 테스트 (개발자용)

```bash
# Python이 있다면
python3 -m http.server 8080

# Node.js가 있다면
npx serve .
```

Chrome에서 `http://localhost:8080` 접속 후 설치

---

## 📂 파일 구조

```
gospel-app/
├── index.html      ← 앱 본체 (모든 내용 포함)
├── manifest.json   ← PWA 앱 정보 (이름, 아이콘, 색상)
├── sw.js           ← Service Worker (오프라인 캐시)
├── icons/          ← 앱 아이콘 (각 사이즈별)
│   ├── icon-192.png
│   ├── icon-512.png
│   └── ...
└── README.md       ← 이 파일
```

## ✨ 앱 기능

- 📖 **전체보기** — 은혜·인간·하나님·예수님·믿음 전체 내용
- 🃏 **플래시카드** — 정의→성경→예화→주제전환 순서로 21장
  - 좌우 스와이프로 카드 넘기기
  - 단원별 / 유형별 필터
- ✍️ **퀴즈** — 10문제 4지선다
- 📝 **빈칸채우기** — 핵심 구절 12문장

## 📴 오프라인 지원

설치 후에는 인터넷 없이도 완전히 동작합니다.
