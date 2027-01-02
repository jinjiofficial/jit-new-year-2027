# SWDS — Saengrim World Design System

**Compact Adaptive Forest · v1.2.1**

월드가 주인공이다. 조작에 필요한 정보만 표시하고 하나의 동작에는 하나의 버튼을 둔다. 픽셀 아트, 게임 카메라, 사용자 데이터는 UI가 직접 수정하지 않는다.

## 기준과 테마

세 진입점은 main.ts에서 swds.css와 swds.ts를 공유한다. 기존 화면 레이아웃은 base 레이어에 두고 공통 토큰과 상태는 swds.css에서 정의한다. 브랜드 색은 Forest Green #39845C이다.

| 토큰 | 낮 | 밤 |
|---|---|---|
| --main | #286344 | #39845C |
| --second | #39845C | #8BC9A0 |
| --paper | #F2F7F3 | #192D24 |
| --ink | #203B2C | #F2F7F3 |
| --money | #886318 | #E5C36B |
| --danger | #A52C30 | #FFB5AC |
| --warning | #894C05 | #FFD191 |

환경의 sky().period가 night이면 html[data-sw=dark]를 쓴다. climate 이벤트와 월드 시계를 사용한다. OS 테마나 별도 DB 요청에 의존하지 않는다. 패널을 다시 만들지 않고 색을 전환한다.

- 간격은 --g 6px을 기본으로 12, 18, 24px을 쓴다. 가독성과 터치 영역을 우선한다.
- --radius 12px, --control 8px, --blur 12px, --motion 180ms, --morph 220ms를 사용한다.
- HUD는 오른쪽 위 안전 영역에서 각각 6px을 띄운다. 배경만 불투명도 20%로 설정한다. 아이콘은 20×20px SVG, 선 두께 1.8, 둥근 끝을 사용한다. 44px 조작 영역 사이와 바 안쪽에 6px을 둔다.
- #showPeople의 SVG 정중앙에 절대 배치한 #total을 겹친다. 숫자는 흰색에 검은 외곽선, pointer-events none을 쓴다. 배지와 수직 나열은 금지한다.
- #purse는 바 아래 6px, 오른쪽 정렬로 숫자와 C만 표시한다. 금색 글자에 대비되는 외곽선을 둔다. 별도 아이콘, 배경, 블러, 테두리를 넣지 않는다.

## SWDS Morph UI

game.ts의 sections에 제목을 등록하고 #panel 아래에 section을 추가한다. #swKeys의 show + 메뉴명 버튼은 iconButton과 ui.ts의 icon으로 만든다. 권한별 버튼이 달라지면 접힌 폭과 모바일 터치 영역도 검사한다.

morphPanel()은 동일한 #swDock에 data-view를 설정하고 #panel을 그 안에서 연다. 버튼을 inert 처리하고 잔액을 숨긴다. 오른쪽 위를 기준으로 폭과 높이를 220ms 동안 전환한다. 메뉴 크기는 --w, --h로 지정한다. 내용만 스크롤하고 .swHead의 X 한 개와 Esc로 닫는다. 닫을 때 이전 포커스와 게임 입력을 복구한다. 전환 중 새 요청은 이전 애니메이션을 취소한다.

너비 760px 이하, 터치 중심 기기 또는 높이 510px 이하에서는 같은 컨테이너를 화면 전체로 확장한다. 100dvh와 visualViewport를 사용하고 회전, 노치, 키보드에 대응한다. 상점, 오브젝트, 출입, 미니게임, 이벤트, 확인창은 독립적으로 유지한다. 상점 등은 panel(key, true)를 사용한다.

## 공통 컴포넌트

| 대상 | 재사용 방식 |
|---|---|
| Button, IconButton, Tooltip | button, .primary, iconButton(id, icon(key), label). 아이콘에는 title과 aria-label을 함께 적용 |
| Panel, MorphPanel | #panel, .swHead, morphPanel(). 아이콘 바 대신 별도 팝업을 띄우지 않는다 |
| Modal, ConfirmDialog | dialog.showModal()과 await confirmAction(설명, 동작명). 결제 금액과 위험을 텍스트로 표시 |
| Input, Select, Toggle, Slider | label과 기본 input, select, checkbox, range. 상태는 기존 설정에 연결 |
| Tabs, Badge | role=tablist 안의 tab과 aria-selected, 또는 기존 탐색의 aria-current. .swBadge와 .channel은 상태 설명용 |
| Toast, ProgressBar, LoadingIndicator | ui.ts의 toast, progress 또는 #court 게이지, #loading과 #travel의 role=status |
| ItemCard, CurrencyDisplay | economy.ts의 .product, .buy, #terms, #purse. 구매 확정 전에 최신 가격 검증 |
| InteractionPrompt | #interact, #targetRing과 기존 키·터치 이벤트를 재사용 |

## 접근성과 성능

보조 설명은 색상만으로 전달하지 않는다. 포커스와 키보드 조작을 유지한다. 공통 클릭 스냅을 중복 재생하지 않는다. prefers-reduced-motion과 .still, .flat을 존중한다. 숨은 화면을 매 프레임 다시 그리거나 UI용 Firebase 구독을 추가하지 않는다. 독립 토큰, 중복 CSS, 임의 아이콘 크기, 새 패널 복제, 장식용 가짜 버튼을 금지한다.

로컬 demo-jit 에뮬레이터와 5191 개발 서버에서 node sw-test.mjs, node sw-touch.mjs를 순서대로 실행한다. 테스트는 전용 에뮬레이터에 시드 데이터를 준비한다. 실제 서비스 계정으로 실행하지 않는다.
