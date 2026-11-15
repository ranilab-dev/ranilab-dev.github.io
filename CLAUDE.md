# CLAUDE.md: Rani 포트폴리오 사이트

이 저장소는 GitHub Pages로 배포되는 정적 사이트야. main에 push하면 1~2분 뒤 https://ranilab-dev.github.io 에 반영돼.
프로필은 https://ranilab-dev.github.io/profile/ 이고, 맨 위 주소(/)로 오면 프로필로 자동으로 넘어가.

## 핸드오프 (claude-mem 대신)

- 이 저장소에서는 claude-mem을 꺼 뒀어 (`.claude/settings.json`, 주인 결정 "1. A").
- 세션을 시작하면 이 폴더의 `CLAUDE.local.md`부터 읽어. 그 기기 전용 메모라 GitHub엔 안 올라가고, 주고받기 문서 위치와 진짜 마우스·키보드 시험 약속이 거기 적혀 있어.
- 작업 하나가 끝날 때마다 그 주고받기 문서의 "지금 상태"를 고치고 push해.

## 작업 규칙

- 주인 화면에 나오는 건 도구 실행 설명까지 전부 한국어로 써. 영어는 코드·명령·파일 이름·고유명사만.

## 사용자

- 활동명은 Rani, GitHub 아이디는 ranilab-dev. 기본은 Rani·noreply 메일로 활동해 (완전 익명까지는 아니야).

## 구조

- profile/index.html 하나에 HTML, CSS, 로고 SVG가 다 들어 있어. 캐릭터만 profile/rani.png 그림 한 장이야. 빌드 도구, 프레임워크, npm 없음. 이 구조를 유지해.
- 맨 위 index.html은 프로필로 넘겨주기만 하는 짧은 파일이야. 내용은 profile/index.html에 써.
- 외부 리소스는 Pretendard 폰트 CSS(jsDelivr) 하나만 써.
- rani-avatar.png(캐릭터, 배경 투명, 줄이지 않은 크기)와 rani-logo.svg(로고)는 원본 그림이고, 프로필 안의 캐릭터·로고와 같은 그림이야. 캐릭터를 바꾸면 원본을 고친 뒤 480px로 줄여서 profile/rani.png에 덮어써.
- profile/apple-touch-icon.png (180px)는 아이폰 홈 화면 아이콘이야. 원본 rani-avatar.png 캐릭터를 파비콘 R 배지와 같은 민트→연두 배경(#A6ECD2 → #C8EC88) 위에 올린 꽉 찬 정사각형이고, 모서리는 아이폰이 알아서 깎아 (투명 배경이면 아이폰이 검게 채우는 걸로 알려져 있어, 직접 확인은 안 됨). 캐릭터를 바꾸면 이것도 다시 만들어. profile/index.html 머리말의 `<link rel="apple-touch-icon">`이 가리켜.
- 앱 사이트(/peekat, /synkat, /ringkat)는 이 저장소에 없어. 각 앱 저장소에서 만들고, 출시 때 그 앱의 공개 저장소 docs/ 폴더로 같은 주소에 떠. 이 저장소에 peekat/ 같은 폴더를 만들면 주소가 겹치니까 만들지 마.
  - 각 앱 사이트 원본(비공개 저장소)과 미리 보기 주소는 `맥-상태.md`의 "세 앱 미리 보기 사이트"에 있어.
- 미리 보기 프로필: 비공개 저장소가 이 저장소 profile/ 을 그대로 가져와서 앱 카드 링크만 미리 보기 주소로 바꿔 올려. 매일 새벽 3시(한국 시간)에 저절로 돌아. 사본이 없으니 내용은 여기 profile/ 만 고치면 돼. 저장소 이름과 주소는 `맥-상태.md`에.

## 디자인 규칙

- 애플 제품 페이지 같은 넓은 여백, 큰 제목, 차분한 색.
- 브랜드 색은 연두·민트 포인트. 이름 그라데이션: #4E9F1F, #24A05A, #0E9A82 (다크 모드는 #CBEF8A, #A9EDB0, #8EEACB).
- 바탕·글자·선은 회색 그대로 두고, 초록은 포인트(로고, 이름, 버튼, 링크, 알약)에만 써.
- 버튼 바탕은 --accent(파스텔 민트), 글자로 쓰는 초록은 --accent-ink. 라이트 모드에서 파스텔 초록을 글자색으로 쓰지 마 (흰 바탕에서 안 보여).
- 상단 로고와 파비콘은 같은 R 배지야 (민트→연두 둥근 네모 + 진한 초록 R). 22px에서도 또렷해야 해서 그 이상 복잡하게 그리지 마.
- 색은 :root의 CSS 변수로만 쓰고, 다크 모드 값도 같이 맞춰.
- 핑크나 하트 같은 여리여리한 장식은 쓰지 않아. 단, 캐릭터 그림(rani.png) 안의 분홍 볼·하트는 괜찮아.

## 작업 추가하기

- 작업 칸(#work)의 `.lo-tile` 한 덩어리가 작업 하나야. "참여한 프로젝트"와 "만들고 있는 것" 두 묶음이고, 타일은 12칸 격자 `.lo-bento` 안에 들어 있어. 칸 폭은 `lo-s4`·`lo-s5`·`lo-s7`·`lo-s8` 중 하나(12칸 중 몇 칸), 색은 `lo-k-team`(초록, 팀 프로젝트)·`lo-k-idea`(노랑·앰버, 구상 중)·`lo-k-prep`(파랑·보라, 준비 중)로 정해. `lo-k-alt`를 더하면 같은 색 계열의 다른 농도가 돼.
- 상태 칩 클래스: chip idea(구상 중), chip prep(준비 중), 팀 프로젝트는 chip team.
- 링크가 있으면 `<a class="lo-tile …">`(오른쪽 위로 가는 화살표 `.lo-go`가 붙어), 없으면 `<div class="lo-tile …">`(화살표 없음).
- 글은 한국어·영어 쌍으로 써: `<span lang="ko">한국어</span><span lang="en">English</span>`를 둘 다 넣어. 한쪽만 쓰면 다른 언어에서 그 자리가 비어. 처음 언어는 주소의 `?lang=` → 저장한 선택(`localStorage`의 `profile-lang`) → 브라우저 언어(한국어가 아니면 영어) 순서고, JS가 꺼져 있으면 한국어만 나와.

## 앱 카드 (#apps)

- 자기소개 바로 아래 "만들고 있는 앱"의 a class="app" 한 덩어리가 앱 하나야. 순서는 링캣, 피캣, 싱캣.
- 카드는 앱 사이트 최종 주소(../ringkat/, ../peekat/, ../synkat/)로 가. 앱이 출시되기 전엔 눌러도 404야.
- 카드 링크(href)를 바꾸면 미리 보기 프로필 저장소의 .github/workflows/preview.yml 의 swap 줄도 같이 고쳐. 안 고치면 미리 보기 올리기가 멈춰 (404 링크로 올라가는 걸 막으려고 일부러 그렇게 해 뒀어).
- 상태 칩: chip prep(준비 중 · 출시 준비 중), chip dev(개발 중).
- 링캣 카드의 한 줄 소개는 링캣 비공개 저장소의 website/SITE.md 1장 "한 줄 소개"에서 가져왔어. 그 파일의 내부 메모(0장 등)는 사이트에 옮기지 마.
- 아이콘 (모두 256px PNG, 앱 아이콘이 바뀌면 같은 이름으로 덮어써):
  - 피캣 profile/peekat.png: 피캣 저장소 docs/icon.png 복사본
  - 링캣 profile/ringkat.png: 링캣 비공개 저장소의 website/icon.png 를 줄인 것
  - 싱캣 profile/synkat.png: 설치된 Synkat 앱의 AppIcon.icns 를 PNG로 바꿔 줄인 것 (싱캣 아이콘은 Synkat 코드 src/icon.rs 가 그려요)

## 지켜야 할 것

- 본명, 학교, 사는 지역, 개인 이메일은 **가능하면** 사이트와 커밋에 넣지 마. 코드 서명·스토어 개발자 계정·결제·법적 서류처럼 신원 확인이 필요한 곳의 실명 인증은 괜찮아. 다만 실명이 공개 화면에 보이는 곳은 주인께 먼저 물어봐.
- tation은 비공개 저장소라 내용을 추가하지 마.
- 이 저장소는 공개라서 CLAUDE.md·README.md도 GitHub에서 누구나 볼 수 있어 (사이트에는 _config.yml로 안 띄워). 비공개 저장소 이름과 미리 보기 주소는 여기 쓰지 말고 `맥-상태.md`에 적어.
- 내용을 지우거나 크게 바꾸기 전에는 먼저 물어봐.
- 커밋 작성자는 항상 Rani와 noreply 메일이어야 해. 커밋 전에 확인하고, 다르면 이 저장소에만 설정해:

        git config user.name "Rani"
        git config user.email "101460577+ranilab-dev@users.noreply.github.com"

## 배포 순서

1. git pull로 웹이나 다른 곳에서 바뀐 내용을 먼저 받기
2. 수정한 뒤 브라우저로 profile/index.html을 열어서 라이트, 다크, 모바일 폭 확인
3. git add, git commit -m "무엇을 바꿨는지 한국어로", git push
4. 1~2분 뒤 사이트에서 반영됐는지 확인
5. profile/ 을 고쳤으면 미리 보기 프로필도 바로 반영 (명령은 `맥-상태.md`에 있어. 안 해도 다음 날 새벽 3시에 반영돼)
