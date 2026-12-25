<div align="center">

# 🎄 크리스마스 인형뽑기 · 안나 × 덕수

**안나(🐶)와 덕수(🐥)의 크리스마스 선물 교환을 위해 만든 반응형 웹 인형뽑기 게임**  
설치도, 빌드도 없이 브라우저에서 바로 즐겨요.

[![Play now](https://img.shields.io/badge/Play%20now-xmas--claw-dd795d?style=for-the-badge&logo=githubpages&logoColor=white)](https://rntakt0517.github.io/xmas-claw/)

[**▶ https://rntakt0517.github.io/xmas-claw/**](https://rntakt0517.github.io/xmas-claw/)

![Single HTML](https://img.shields.io/badge/Single%20HTML-1%20file-e34f26?style=flat-square&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-vanilla-323330?style=flat-square&logo=javascript&logoColor=f7df1e)
![dependencies](https://img.shields.io/badge/dependencies-0-5c9c78?style=flat-square)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-live-3e9ce0?style=flat-square&logo=githubpages&logoColor=white)

</div>

---

## 🎮 게임 소개

유리 상자 안에는 **비밀 선물 2개**와 크리스마스 미끼 6개가 섞여 있어요.
두 선물은 똑같이 생긴 **보라색 `?` 리본 상자**라서 뽑기 전에는 정체를 알 수 없고, 한쪽은 **쓸모있는 선물**, 다른 쪽은 **쓸모없는 선물**이에요.
매 판을 시작할 때마다(처음 시작 · `↺` 리셋 · 엔딩의 `처음부터 다시 하기`) 50/50으로 정체가 새로 섞여요.

| 구분 | 생김새 | 정체 (뽑은 순간 공개!) |
| --- | --- | --- |
| 🎁 **비밀 선물 1 · 2** | 보라색 `?` 리본 상자 2개 | 한쪽은 **쓸모있는 선물** · `10,000원 이하 ✓`<br>다른 쪽은 **쓸모없는 선물** · `5,000원 이하 ✓` |
| 🎄 **미끼 6종** | 미니 트리 · 털양말 · 눈사람 · 방울 · 진저쿠키 · 루돌프 코 | 잡아도 올라오다 미끄러져 떨어져요 (선물로 세지 않아요) |

- 상단 HUD 칩은 뽑기 전까지 `비밀 선물 1 (?)` · `뽑으면 공개!`로 숨겨져 있고, 뽑은 선물의 칩이 `쓸모있는 선물 · 10,000원 이하 ✓` 또는 `쓸모없는 선물 · 5,000원 이하 ✓`로 뒤집히며 공개돼요. 말풍선도 그 전까지는 정체를 스포일하지 않아요.
- 두 선물을 **모두** 출구로 빼내면 `메리 크리스마스! 안나 × 덕수` 그랜드 엔딩이 열려요.

## 🕹 플레이 방법

1. **◀ ▶** 로 집게를 옮겨요. (꾹 누르면 계속 이동하고, 유리 안을 터치 · 드래그해도 돼요)
2. **`뽑기!`** 를 누르면 집게가 내려가 아이템을 잡고 다시 올라와요.
3. 선물이면 집게가 출구까지 옮겨 떨어뜨리고, 그 순간 정체가 공개돼요.

- **코인**: 한 판에 1개, 시작할 때 5개. 다 쓰면 `뽑기!` 버튼이 `코인 더 넣기 🪙`로 바뀌고, 누르면 5개가 바로 충전돼요.
- **리셋 `↺`**: 언제든 코인 5개 · 아이템 제자리 · 비밀 선물 새로 섞기 상태로 되돌려요.
- **난이도 — "간단한데 쉽지 않은"**
  - 집게는 손을 떼거나 멈춰도 **진자처럼 살짝 흔들려요**. 흔들림이 가라앉는 타이밍을 노려야 해요.
  - 집게가 내려가 잡을 때, 중심에서 **±8 안**이면 꽉 잡혀요. **±8~16**이면 올라오다 흔들리며 미끄러지고, **±16~24**면 손끝에서 바로 미끄러져요. (300 × 340 좌표 기준, 집게 판정 반경 24)
  - 미끄러지면 `"조금만 더 오른쪽!"` / `"조금만 더 왼쪽!"` 하고 방향 힌트를 줘요.
  - 미끼는 잡히더라도 올라가다 떨어지고, 아이템마다 다른 멘트가 떠요. 허공을 잡으면 `"허공이잖아! 다시 노려봐~"`.

### 조작법

| 동작 | 모바일 | PC |
| --- | --- | --- |
| 집게 좌우 이동 | `◀` / `▶` 길게 누르기 · 유리 안 터치 · 드래그 | `◀` / `▶` 버튼 · 유리 안 드래그 · `←` / `→` 키 |
| 뽑기 | `뽑기!` 버튼 | `Space` / `Enter` 키 · `뽑기!` 버튼 |
| 코인 충전 | 코인이 0이 되면 `코인 더 넣기 🪙` | 동일 |
| 소리 켜기 / 끄기 | 우측 상단 🔊 / 🔇 | 동일 |
| 처음부터 | 우측 상단 `↺` · 엔딩의 `처음부터 다시 하기` | 동일 |

## ✨ 구현된 특징

- 🐶🐥 **캐릭터 리액션** — 안나(강아지 🐶 · 하늘색 배지)와 덕수(병아리 🐥 · 버터옐로우 배지)가 상황에 따라 `idle` · `worried` · `sad` · `excited` · `happy` 표정(흔들림 · 점프 · 기울어짐)으로 반응해요. 말풍선이 누가 말하는지 알려 주고 방향 힌트도 건네요.
- 🎁 **50/50 랜덤 비밀 선물** — 두 상자의 정체를 매 판 50% 확률로 새로 섞고, 뽑기 전에는 외형 · HUD 칩 · 말풍선 어디에도 정체가 드러나지 않아요.
- 🕹 **진자 물리 집게** — 집게의 좌우 가속도가 흔들림에 영향을 주고 감쇠하며, 내려가기 → 잡기 → 올라가기 → 운반 → 출구 낙하까지 상태 머신으로 움직여요.
- 💥 **당첨 연출** — 당첨 모달(`🎉 짜잔! 비밀 선물 N 정체 공개!`), 그랜드 엔딩과 총 시도 횟수, 컨페티, 3D 눌림 버튼 효과.
- 🔊 **합성 효과음** — Web Audio API로 이동 틱 · 하강 · 잡힘 · 미끄러짐 · 헛손질 · 코인 · 당첨 팡파레 · 엔딩 팡파레 · 리셋 · 충전음을 코드에서 합성해요. 외부 음원 파일이 없어요.
- 🎨 **인라인 SVG 아트** — 미니 트리 · 털양말 · 눈사람 · 방울 · 진저쿠키 · 루돌프 코 · 선물 상자 · 인형뽑기 기계 · 집게까지 전부 SVG라 어느 화면에서도 또렷해요.
- 📱 **반응형** — 모바일 우선(앱 최대 폭 520px, `100svh`, `safe-area-inset`), `960px` 이상에서는 왼쪽 패널 + 오른쪽 기계의 2단 레이아웃, 낮은 화면(`max-height: 700px`) · 가로 화면용 컴팩트 모드도 있어요. 기계는 300:340 비율을 유지하며 창 크기에 맞춰 커져요.
- ♿ **접근성** — `role="dialog"` · `aria-modal` 모달, `role="status"` + `aria-live` 말풍선, `aria-pressed` 음소거, `:focus-visible` 포커스 링, `prefers-reduced-motion` 대응, 키보드만으로 플레이 가능.
- 🌈 **파스텔 팔레트** — 크림 배경 위 버터옐로우(`#ffdc74`) · 피치코랄(`#ff9676`) · 세이지(`#87b99a`) · 스카이(`#6cc3fa`).

## 🛠 기술 스택

| 구분 | 내용 |
| --- | --- |
| 마크업 · 스타일 | HTML5 · CSS3 (CSS 변수, Grid, `@media`, CSS 애니메이션) |
| 스크립트 | Vanilla JavaScript (IIFE, 프레임워크 · 라이브러리 0) |
| 그래픽 | 인라인 SVG |
| 사운드 | Web Audio API (코드 합성) |
| 입력 | Pointer Events + Pointer Capture(터치 · 마우스 · 드래그), Keyboard Events |
| 루프 | `requestAnimationFrame` + 델타 타임 기반 물리 |
| 빌드 | 없음 — `index.html` 한 파일 |
| 배포 | GitHub Pages (`main` 브랜치 `/` 루트) |

## 📂 파일 구성

```text
xmas-claw/
├── index.html   # 게임 본체 — HTML · CSS · JS · SVG · 사운드가 모두 들어 있어요 (외부 의존 0)
└── README.md
```

## ▶ 로컬에서 실행하기

```bash
git clone https://github.com/rntakt0517/xmas-claw.git
cd xmas-claw
python3 -m http.server 8000   # → http://localhost:8000
```

`index.html`을 더블클릭해 브라우저로 열어도 바로 플레이돼요.

## 🧩 커스터마이징 메모

`index.html`의 `<script>` 상단 값만 바꾸면 게임을 쉽게 손볼 수 있어요.

| 바꾸고 싶은 것 | 위치 |
| --- | --- |
| 선물 · 미끼의 이름 · 위치 · 크기 · 멘트 | `ITEM_DEFS` (월드 좌표 300 × 340) |
| 난이도 (판정 반경 · 잡힘 범위 · 진자 세기 · 속도) | `GRAB_R`, `STRONG_D`, `MED_D`, `OMEGA2`, `DAMP`, `DRIVE`, `THETA_MAX`, `DESC_SPEED`, `ASC_SPEED`, `CARRY_SPEED`, `MOVE_SPEED` |
| 한 판 코인 개수 | `fullReset()` · `refillCoins()`의 `S.coins = 5` |
| 말풍선 · 멘트 | `INTRO_LINE`, `WIN_TEXT`, `ITEM_DEFS[].slipLine`, `say(...)` 호출부 |
| 캐릭터 이모지 · 이름 | `CHAR_EMOJI`, `CHAR_NAME` |
| 아이콘 그림 | `ART` (인라인 SVG) |
| 색 팔레트 | CSS `:root` 변수 (`--butter #ffdc74`, `--coral #ff9676`, `--sage #87b99a`, `--sky #6cc3fa`, `--paper #fffaf1`) |

> 🧪 콘솔에서 `XmasClaw.debug()`를 부르면 현재 상태(`state`, `coins`, `attempts`, `wins`, `secrets`, `items` 등)를 읽기 전용으로 돌려줘요.

---

<div align="center">

🎄 **Merry Christmas!** — 안나 × 덕수

</div>
