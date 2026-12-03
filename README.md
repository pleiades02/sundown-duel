# 석양의 결투 — 배포 안내서

브라우저에서 바로 하는 1대1 서부 결투 게임. 이 폴더를 그대로 GitHub에 올리면 웹사이트가 돼요.

## 폴더 안 파일

| 파일 | 하는 일 | 업데이트 때 바뀌나 |
|---|---|---|
| `index.html` | 게임 본체 | **매번 바뀜** (이것만 갈아 끼우면 됨) |
| `firebase-config.js` | 내 Firebase 설정값 (한 번만 채움) | 안 바뀜 |
| `database.rules.json` | Firebase 보안 규칙 (콘솔에 붙여넣기용) | 가끔 |
| `firebase-seed.json` | 랭킹에 넣을 전설의 AI 8명 (처음 한 번 가져오기) | 안 바뀜 |
| `manifest.webmanifest`, `sw.js`, `icons/` | 휴대폰 홈 화면 설치(앱처럼) | `sw.js`는 버전마다 바뀜 |
| `screenshots/` | itch.io 페이지용 스크린샷 | — |

`firebase-config.js`를 비워 두면 온라인 대전·랭킹 없이 **혼자 · AI · 2인 모드만** 돼요. 먼저 이렇게 올려서 반응을 봐도 괜찮아요.

---

## 1단계 · Firebase (온라인 대전·랭킹 서버) — 약 15분

1. https://console.firebase.google.com 접속 → **프로젝트 추가** → 이름 `sundown-duel` → Google 애널리틱스는 꺼도 됨 → 만들기
2. 왼쪽 **빌드 → Authentication → 시작하기 → 로그인 방법 → 익명** → 사용 설정 → 저장
3. 왼쪽 **빌드 → Realtime Database → 데이터베이스 만들기**
   - 위치: **싱가포르(asia-southeast1)** (한국에서 가장 가까움)
   - 보안 규칙: **잠금 모드로 시작**
4. Realtime Database의 **규칙** 탭 → 안의 내용을 모두 지우고 `database.rules.json` 내용을 통째로 붙여넣기 → **게시**
5. **데이터** 탭 → 오른쪽 ⋮ → **JSON 가져오기** → `firebase-seed.json` 선택 → 가져오기
   - ⚠️ 가져오기는 데이터베이스 전체를 덮어써요. **처음 한 번, 아무도 플레이하기 전에만** 하세요.
6. 왼쪽 위 톱니바퀴 **프로젝트 설정 → 일반 → 내 앱 → 웹(`</>`) 아이콘** → 앱 닉네임 입력 → 등록
   - 화면에 나오는 `firebaseConfig = { ... }` 값을 `firebase-config.js`의 빈칸에 옮겨 적기
   - `databaseURL`이 안 보이면 Realtime Database 화면 위쪽의 주소(`https://...firebasedatabase.app`)를 넣기
   - 이 키들은 공개돼도 괜찮은 값이에요. 실제 보안은 4번의 규칙이 지켜요.

**요금:** 기본 무료 요금제(Spark)는 카드 등록이 없어서 **과금이 아예 안 돼요.** 대신 한도(동시 접속 약 100명 등)를 넘으면 그날은 온라인 기능이 멈춰요. 사람이 많아지면 그때 요금제를 바꾸고 예산 알림을 걸면 돼요.

---

## 2단계 · GitHub (원본 보관 + 웹사이트) — 약 10분

1. https://github.com 가입
2. 오른쪽 위 **+ → New repository** → 이름 `sundown-duel` → **Public** → Create repository
3. 만들어진 페이지에서 **uploading an existing file** 클릭 → 이 폴더 안의 파일·폴더를 **전부** 끌어다 놓기 → 아래 **Commit changes**
4. 저장소 **Settings → Pages** → Source: **Deploy from a branch** → Branch: `main` / `(root)` → Save
5. 1~3분 뒤 `https://내아이디.github.io/sundown-duel/` 에서 게임이 열려요 🎉

### 업데이트하는 법
1. 저한테 수정·추가를 요청 → 새 `index.html`(과 `sw.js`)을 받음
2. GitHub 저장소 → **Add file → Upload files** → 새 파일을 끌어다 놓기(같은 이름이면 덮어써짐) → Commit
3. 몇 분 뒤 사이트에 반영. 플레이어 화면엔 "새 소식" 창이 한 번 떠요.

> 저장소를 이 대화에 연결해 주면, 올리는 것까지 제가 직접 할 수 있어요.

### 되돌리는 법 (롤백)
저장소 → `index.html` 클릭 → **History** → 되돌릴 버전 선택 → 그 파일을 내려받아 다시 업로드.
모든 버전이 날짜와 함께 남아 있어서 언제든 돌아갈 수 있어요.

---

## 3단계 · itch.io (사람 모으기) — 약 15분

1. https://itch.io 가입 → 오른쪽 위 ▾ → **Upload new project**
2. Kind of project: **HTML**
3. Uploads: 이 폴더를 압축한 zip 업로드 → **This file will be played in the browser** 체크
4. Embed options: 크기 **960 × 540**, **Fullscreen button** 체크, **Mobile friendly** 체크(가로 방향)
5. 소개글·스크린샷: `ITCH_PAGE.md`와 `screenshots/` 사용
6. Visibility: **Public** → Save

업데이트 때는 같은 페이지에서 새 zip을 올리고 옛 파일을 지우면 돼요. 큰 업데이트는 **Devlog**로 알리세요.

---

## 버전 올리는 규칙
`index.html` 안의 `const VERSION='1.0.0'`과 `NEWS` 목록을 바꾸면, 플레이어에게 새 소식 창이 한 번 떠요.
- 작은 수정: 1.0.0 → 1.0.1
- 새 기능: 1.0.0 → 1.1.0
- 큰 개편: 1.x → 2.0.0
