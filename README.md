# 🌙 포근 타로 상담실 — GitHub 배포 안내서

깃허브(GitHub Pages)에 올리기만 하면 바로 작동하는 파스텔풍 타로 상담 웹앱 패키지입니다.

## 📁 폴더 구성
```
tarot-pastel-app/
├── index.html          # 버전 B: HTML 단독 작동 타로 웹앱 (78장 내장 풀이 + 검수 도감 + AI 복사 버튼)
├── tarot_ai_guide.md   # 버전 A: AI 채팅에 읽혀서 쓰는 타로 상담 가이드 & 78장 사전
├── README.md           # 지금 보고 계신 배포 안내서
└── images/             # 구글 드라이브의 카드 이미지 78장(.jpg) + 카드 뒷면.png 넣는 곳
```

## 🚀 3분 만에 깃허브 Pages로 배포하기
1. **이미지 넣기:** 구글 드라이브 `앱관련/타로프로젝트` 폴더에 있는 **78장 `.jpg` 파일과 `카드 뒷면.png`**를 모두 `images/` 폴더 안에 넣어주세요.
2. **GitHub 저장소 만들기:** GitHub에서 새 Public 저장소(예: `pastel-tarot`)를 만듭니다.
3. **파일 올리기:** `index.html`, `tarot_ai_guide.md`, `README.md`, 그리고 이미지가 들어있는 `images` 폴더를 통째로 업로드(Commit)합니다.
4. **GitHub Pages 켜기:**
   - 저장소 상단 **Settings** → 왼쪽 메뉴 **Pages** 클릭
   - Source를 **Deploy from a branch**, Branch를 **main / (root)**로 선택 후 **Save**
   - 1~2분 뒤 상단에 뜨는 주소(`https://<아이디>.github.io/<저장소이름>/`)로 접속하면 완료!

## 🔍 78장 그림과 파일명 일치 검수 방법
- 웹앱을 열고 오른쪽 상단의 **[🃏 78장 검수]** 버튼을 누르면 78장 카드와 파일명이 격자로 한눈에 뜹니다.
- 배포 전 내 컴퓨터/폰에서 먼저 확인하고 싶다면, 검수 창 안의 **[📁 내 이미지 폴더 불러오기]** 버튼으로 폴더를 선택해 바로 확인할 수 있습니다.

## ✨ AI 연동 버전 (`tarot_ai_guide.md`) 활용법
1. GitHub Pages 배포가 끝나면 `tarot_ai_guide.md` 상단의 `IMAGE_BASE_URL`을 실제 배포 주소로 수정해 두세요.
2. Gemini 등 AI 채팅에 `tarot_ai_guide.md`를 첨부하고 **"타로 상담 시작해줘"**라고 하면 AI가 직접 상담을 진행합니다.
3. 또는 `index.html`에서 카드를 뽑은 뒤 결과 화면의 **[✨ AI 선생님에게 더 깊은 풀이 맡기기]** 버튼을 눌러 복사한 내용을 AI 채팅에 붙여넣어도 됩니다.
