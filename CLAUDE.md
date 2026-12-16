# gymlog (짐로그 공개판)

%1RM 프로그램의 목표 무게를 계산해 주는 운동 기록장의 GitHub Pages 공개판이다. 주소는 https://deanehess.github.io/gymlog/ 이다.

## 가장 중요한 규칙: 이 저장소는 빌드 결과물이다

`index.html`, `sw.js`, `manifest.webmanifest`는 `DeanEHess/Private-training-coach` 저장소의 `앱/gymlog.tpl.html`을 `도구/짐로그_공개판_빌드.py`로 변환해서 만든 파일이다. **여기서 `index.html`을 직접 고치면 다음 빌드 때 사라지고, 개인 앱과 공유판에도 반영되지 않는다.**

- 앱을 고칠 때는 Private-training-coach에서 원본을 고치고 다시 빌드한 결과를 이 저장소에 올린다.
- 이 저장소에서 직접 고쳐도 되는 것은 `README.md`, 이 `CLAUDE.md`, README 그림 폴더 `docs/`뿐이다. `docs/`의 화면 사진은 공개판 빌드를 모의 데이터로 열어 찍은 것이다(2026-12-16).
- 급한 버그를 여기서 먼저 고쳤다면, 같은 수정을 원본에도 반영하도록 사용자에게 알린다.

## 게시 전 확인 (Private-training-coach의 `앱_동기화.md` 요약)

게시 절차 전체는 Private-training-coach의 `gym-publish` 스킬에 있다.

- 주소는 바꾸지 않는다. 새 주소로 게시하면 저장소(localStorage)가 주소에 묶여 있어서 사용자에게 빈 앱이 열린다.
- 저장 이름표(`gl:` 키)와 데이터 형식을 바꾸지 않는다. 새 필드는 덧붙이기만 한다.
- 게시 전에 `도구/짐로그_업데이트_테스트.js`를 통과시킨다. 옛 배포본으로 만든 기록이 새 빌드에서 하나도 빠지지 않아야 한다.
- 화면에 보이는 변경은 `sw.js`의 캐시 이름(`gymlog-webN`)과 `index.html`의 `APPV`를 함께 올린다. 현재 값은 Private-training-coach에서 `python3 -I .claude/skills/gym-publish/release_check.py versions`로 확인한다(문서에 숫자를 적어 두면 게시할 때마다 고쳐야 한다).
- 아이콘 PNG는 빌드 스크립트가 만들지 않으므로 기존 파일을 유지한다.
- 사용자에게 보이는 버전은 원본의 `DISPV`(1.0부터)이고, 앱의 설정 → 저장 상태와 README 맨 위 버전 줄, 맨 아래 "업데이트 기록"에 같은 번호가 보인다. 공개 기능이 바뀔 때만 1.1, 1.2로 올리고 세 곳을 함께 고친다. `APPV`(webN)는 빌드마다 올리는 내부 번호다.

## 공통 작업 규칙

- **main에 합치는 데까지 마무리한다.** 사용자의 폰은 `main` 브랜치만 받는다. 작업 브랜치에 커밋했다면 세션이 끝나기 전에 PR을 만들고 `main`에 머지하는 데까지 직접 챙긴다. 사용자가 물어볼 때까지 기다리지 않는다.
- **비밀 값은 커밋하지 않는다.** API 키, 토큰, 계좌번호, 비밀번호는 코드, 문서, 커밋 메시지에 넣지 않는다. 커밋 직전 검사는 훅이 한다(`.claude/hooks/secret_guard.py`).
- **한국어 문장을 완결해서 쓴다.** 명사구나 연결어미로 문장을 끝내지 않고 서술어와 종결어미로 맺는다. 조사와 어미를 필요 이상 생략하지 않는다. 엠대시와 맨 `~`(범위는 `\~`)는 훅이 검사한다(`.claude/hooks/ko_lint.py`).
- **원본은 한 곳에만 둔다.** 무엇의 원본이 어디인지는 `Learning/productivity/원본_지도.md`에 있다. 끝난 일, 큰 파일, 파일 옮기기는 `Learning/productivity/공통규칙.md`의 "자료 수명"을 따른다.
