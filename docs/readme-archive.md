# 이전 README 기록

이 문서는 README 정리 이전의 기획·구현·버전·검증 기록을 보존하는 읽기 전용 이력입니다. 기록 당시의 내용이며 현행 요구사항이나 검증 통과의 근거가 아닙니다. [원문 스냅샷](https://github.com/byh-playground/squish-born/blob/2da0aeabf87a4c039f3967db37f1bafd95a416e7/README.md)에서 당시 상대 경로와 내용 전체를 확인할 수 있습니다. 현행 공개 안내는 [README](../README.md), 개발 기준은 [AGENTS](../AGENTS.md)를 따릅니다.

---

# 꾹꾹 디펜스 · Squish Born

재질마다 다른 볼을 누르고 떼어 털실 동료를 부화시키고, 작은 정원을 지키는 자동 디펜스입니다. 바삭·쪼물·팝·버터·키캡·꿀·초콜릿·탄산·공기빼기 9종을 만지며 Good·Perfect·무결점 보상과 동료 도감을 모읍니다.

**[바로 플레이 · Play](https://byh-playground.github.io/squish-born/)** · **0.19.1** · [단일 HTML 프리뷰](https://byh-playground.github.io/squish-born/index.html)

![털실 속성 동료 다섯 역할](../docs/element-characters.png)

Press, hold and release textured balls to hatch yarn companions in a cozy auto-defense game. Nine materials reward different timing. Practice without combat or defend the garden with an elemental companion party.

## 조작·실행

- PC 마우스 / 터치: 볼의 금·주름·기포를 눌렀다 재질에 맞는 순간 놓습니다. 공기빼기볼은 가운데를 꾹 눌러 거의 납작해질 때 놓습니다.
- Space / 1: 현재 목표 위치 보조. 누르는 시간은 직접 조절합니다. P / Esc 또는 상단 일시정지 버튼으로 쉽니다.
- 처음 화면에서 정원 방어 또는 전투 없는 연습을 선택합니다. 도감·소리 설정은 상단에서 엽니다.

게임 빌드는 필요 없습니다. 실행 진입점은 `index.html`이며 원본 CSS·ESM은 `src/` 아래에서 로드합니다. SVG와 음원·고정 GameKit 모듈도 함께 제공합니다. Node.js 22 이상에서:

```sh
npm run dev
# http://127.0.0.1:8767
npm ci
npm run check
npm test
npm run test:growth
npm run test:elements
npm run test:mobile-pages
```

Windows 검증은 설치된 Edge를 사용합니다. 다른 환경은 Playwright Chromium을 설치하고 BROWSER_CHANNEL=chromium을 지정합니다. TEST_URL로 공개 Pages에 같은 사용자 시나리오를 실행할 수 있습니다. 실행당 상한은 180초입니다.

## 0.19.1 · 새로고침이 곧 최신 버전 · GameKit v0.41.3

- 페이지를 읽거나 새로고침하면 항상 최신 배포를 엽니다. GameKit `pwa` v0.41.0에서 백그라운드 다운로드·대기 worker·업데이트 알림이 없어졌으므로 하단의 **새 버전이 준비됐어요 · 새로 고침** 알림과 그 버튼, 버튼을 그리던 알림 코드·스타일을 지웠습니다. 대신하는 알림은 없고, 이 게임에는 "업데이트 확인" 설정 항목이 없어 새로 더하지 않았습니다.
- 생성 `sw.js`는 설치 때 아무것도 받지 않습니다. 같은 origin 파일은 매번 서버에 재확인(`no-cache`)하고 받은 사본을 오프라인용으로 둡니다. 그래서 오프라인 시작은 service worker가 제어한 상태로 한 번 읽은 뒤(두 번째 방문)부터입니다. `scripts/pwa.mjs`에서 없어진 `precache` 목록을 지웠습니다. 커밋 고정 GameKit 주소는 계속 cache-first입니다.
- `<head>`의 `bloom-pwa` 마커 사이 태그는 v0.41.3 생성기가 Prettier 모양을 따르지만 따옴표 밖 공백·`/>` 차이를 같은 것으로 보므로 `index.html`은 다시 쓰이지 않았습니다. 이 저장소는 Prettier를 쓰지 않아 `.prettierignore`가 없습니다.
- 모든 GameKit 모듈과 생성기 `pwa-build.mjs`를 dist `c819a0b`(v0.41.3, 소스 `bb3f5961`) 하나로 올렸습니다. 이 게임이 쓰는 것 중 바이트가 바뀐 것은 rendering·vector-assets·vector-assets-loader·save·pwa·pwa-build이며, input·simloop·scenario(소개)는 그대로입니다. 이 게임에 닿는 Breaking은 `pwa` v0.41.0뿐입니다. `save` v0.40.0(이관 오류를 `unreadable`로 감쌈)은 이 게임이 `migrate`를 쓰지 않아 영향이 없습니다. 새 모듈 `boot`(v0.41.1)·`i18n`(v0.41.2)은 쓰지 않습니다.

## 0.19.0 · 설치·오프라인 실행(PWA) · GameKit v0.39.1

- 한 번 방문하면 그다음부터는 오프라인으로도 시작합니다. GameKit `pwa` 모듈의 생성기(`scripts/vendor/gamekit/pwa-build.mjs`, dist `fcd3a02`에서 받은 그대로이며 sha256은 `docs/gamekit.json`과 `npm run check`가 확인)를 `node scripts/pwa.mjs`로 실행해 `manifest.webmanifest`·`pwa/*.png`(아이콘 192·512·maskable·apple-touch, 공유 이미지 1200×630)·`sw.js`·`index.html`의 `bloom-pwa` 마커 사이 태그를 만들고 결과를 커밋합니다. 원본 그림은 `assets/pwa/*.svg`(게임 SVG에서 옮긴 바위갓·동료·둥지, 글자는 Noto Sans KR 윤곽선)입니다.
- `npm run check`는 `node scripts/pwa.mjs --check`도 돌려, 원본(index.html·src·SVG·그림)을 고치고 생성기를 다시 돌리지 않았으면 실패합니다. Pages 배포는 `sw.js`·`manifest.webmanifest`·`pwa/`도 함께 올립니다.
- 새 버전이 배포되어 기다리면 하단 알림에 **새 버전이 준비됐어요 · 새로 고침**이 남고, 누르면 새 버전으로 다시 읽습니다. 등록에 실패하면 같은 알림 자리에 이유를 보입니다.
- 브라우저가 설치를 허락하면(`beforeinstallprompt`) 처음 화면의 **전투 없이 왁뿌 연습** 옆에 **홈 화면에 설치**가 나타납니다.
- 소개 장면(`?showcaseDemo=1` iframe)은 service worker를 등록하지 않습니다. 시작에 필요한 다른 origin 주소는 커밋 고정 GameKit 모듈뿐이며 생성기가 precache합니다.
- 모든 GameKit 모듈을 dist `fcd3a02`(v0.39.1, 소스 `47d9ec10`) 하나로 올리고 `pwa.js`를 더했습니다. 옛 핀과 바이트가 다른 기존 모듈은 이 게임이 쓰지 않는 `rollback.js`(버전 문자열)뿐이고, v0.39.1은 호환 추가라 Breaking이 없습니다.

## 0.18.1 · 읽지 못한 기록에서 새로 시작 · GameKit v0.39.0

- "기록을 열 수 없어요" 화면은 기록이 잠겼을(`save.locked`) 때만 **기록 지우고 새로 시작** 버튼을 보입니다. 누르면 도감·조개·영구 성장·설정이 사라지고 되돌릴 수 없다는 확인을 한 번 더 받고, 확인하면 `squish-born.profile` 하나만 `save.reset()`으로 새 기록(`createProfileData`)으로 바꾼 뒤 새로고침해 처음 화면으로 갑니다. 취소하면 원본을 그대로 둡니다. `reset()`이 실패하면 같은 문구 자리에 실패를 보입니다. 저장소 자체를 열지 못한 경우(잠금 아님)에는 버튼이 없습니다.
- 모든 GameKit 모듈(rendering·vector-assets·vector-assets-loader·save·input·simloop, 소개의 scenario)을 dist 커밋 `1a3ef387`(v0.39.0, 소스 `d5c35c3d`) 하나로 올렸습니다. 바이트가 바뀐 모듈은 `save.js`(v0.38.1 `reset()` 추가)뿐이고 나머지는 옛 핀과 같습니다. 이 게임은 GameKit `audio`·`transport`를 쓰지 않아 v0.38.0·v0.39.0 Breaking과 무관합니다.

## 0.18.0 · 기록을 GameKit save로 보관

도감·조개·영구 성장·설정은 GameKit `save` 모듈의 레코드 하나(`squish-born.profile`, localStorage 어댑터)에 저장합니다. 옛 키 `bloom.waxHatchery.profile`은 읽지도 옮기지도 않으므로 이전 기록은 처음부터 시작합니다. 게임은 기록을 연 뒤에 시작합니다.

- 저장된 기록이 깨졌거나 형식이 틀리면 빈 기록으로 바꾸지 않습니다. "저장된 기록을 읽지 못했어요" 화면을 보여 주고 게임을 시작하지 않으며 원본을 그대로 둡니다.
- 저장소 오류(권한·공간)나 다른 탭과의 충돌로 쓰지 못하면 알림과 하단 저장 안내로 알립니다. 충돌이면 최신 기록을 다시 읽습니다. 구매는 저장이 끝난 뒤에만 확정됩니다.
- 소개 장면(`?showcaseDemo=1` iframe)은 메모리 어댑터로 열려 실제 기록을 읽거나 쓰지 않습니다. 브라우저 Storage를 가로채던 우회는 삭제했습니다.
- 같은 dist 커밋 `53361a10`으로 rendering·vector-assets-loader도 올렸습니다. 차이는 스케치 에코(v0.37.0/1)와 스프라이트 이름(v0.36.0)뿐이며 이 게임은 둘 다 쓰지 않습니다.

## 0.15.1 — Browser-startup SVG compilation

Squish keeps its authored field, hatch, characters, nest, and kneading skin as the 19 original SVG files in `assets/svg/`. On the first game load, the pinned shared GameKit browser loader verifies each source SHA-256, compiles retained geometry once, and caches it for gameplay. Metadata still owns parts, pivots, sockets, expressions, clips, shader surfaces, and paint order; each canvas owns one `WebGLDevice` and one `VectorContext`, and `createVectorActor(context, compiled, options)` actors draw the resulting geometry (yarn and sketch surfaces are materials of the actor mesh; the game creates no renderer of its own). No generated vertex/index arrays, base64 mesh modules, local copy of the shared compiler, PNG, canvas texture, or rasterized SVG artwork is shipped. The gameplay canvases use GameKit WebGL 2; simulation and sorting remain in the game.

The deploy requires `index.html`, the authored `src/` modules/styles, and the original SVG directory/manifest. Run `npm run check` to verify the SDK pin, source hashes, and startup-loader contract. CI checks source/SDK/asset integrity without a deploy build. Full browser scenarios and visual comparisons remain available via manual workflow dispatch.

## 0.14.3 · 화면 전환 시 손길 정리

볼을 누르는 중 작업대 탭을 바꾸거나 회전/너비 변경으로 입력 좌표계가 바뀌면 진행 중인 손길을 취소합니다. 완료한 작업·보상은 유지하며 숨은 화면에서 누름이 계속되지 않습니다. 기존 취소 경로를 사용하며 판정·물리·전투 규칙은 변경하지 않습니다.

## 0.14.2 · 스크롤 대신 화면·카드 전환

모바일 플레이는 화면 높이 안에서 전투를 유지하고 아래의 **부화 / 볼·대기열 / 성장**으로 작업을 전환합니다. 볼 정보와 저장 안내는 볼·대기열 탭에서 확인하며, 도움말은 상단 **?**로 엽니다. 볼을 줄이거나 문서 스크롤로 버튼을 찾을 필요가 없습니다. 가로 회전에서는 전투와 작업대를 나란히 놓고 헤더·HUD를 한 줄로 묶습니다.

성장은 **미니 트리 / 선택 효과 / 조건**, 도감은 **일반·금실 분류와 이전·다음 카드**, 도움말·출처는 **주제 선택과 페이지**, 소리는 **설정 / 미리 듣기**, 결과는 **결과 / 도전 기록**으로 나눕니다. 모든 내용과 링크·닫기·구매 동작에 접근할 수 있으며 필요한 내용을 overflow로 잘라 숨기지 않습니다. 성장·도감·도움말의 선택은 URL과 F5·뒤로에 연결합니다.

`npm run test:mobile-pages`는 360×667 / 390×844 / 430×932와 대응 가로 화면에서 화면 전환·노드·조건·카드·문서 페이지·닫기·터치 문서 이동·주소창에 따른 높이 변화·safe-area·실제 세로↔가로 전환을 검증합니다. 결과 화면은 로컬 종료 상태 fixture이며 공개 URL 모드에서는 제외합니다. 실물 휴대폰과 브라우저 주소창 자체 애니메이션은 미검증입니다. 게임·재질 판정·저장·전투·렌더·GameKit은 변경하지 않았습니다.

[360×667 플레이 화면](../docs/mobile-pages.png) · [가로 플레이 화면](../docs/mobile-pages-landscape.png). 전후 픽셀·넘침 측정과 실제 결과는 해당 PR에 기록합니다.

## 0.14.1 · 모바일에서 전투를 크게 (이전 배치)

모바일 세로 화면의 부화 영역에 남던 250px 최소 높이를 해제하고 중복 제목·보상 설명을 압축했습니다. 당시 360×800 / 390×844 / 430×932의 전투 높이는 296/312/345px였습니다. 당시 허용했던 짧은 화면의 하단 스크롤은 0.14.2의 화면 전환 구조로 교체했습니다.

[390px 수정 전 화면](../docs/mobile-layout-before.png) · [수정 후 화면](../docs/mobile-layout-after.png). 실제 Edge 전후 측정·터치·안전영역·성장 복귀와 공개 확인 결과는 해당 수정 PR에 기록합니다.

## 0.14.0 · 도전 밖의 영구 성장과 군집 연쇄

완성 보상과 웨이브 보상으로 얻은 **조개**를 모아 다음 도전을 준비합니다. 패배·도전 종료·새로고침에도 잔액과 성장이 남습니다. 처음 화면과 결과 화면의 **정원의 성장**에서 부화/연쇄/속성/방어 탭 → 미니 트리 → 선택 상세 → 명시적 구매로 진행합니다. 전투 중에는 조회만 가능하고 연습은 재화·도감·기록을 저장하지 않습니다.

- 부화장은 공격하지 않습니다. 시작 불꽃싹이 첫 방어를 맡으며, 영구 성장으로 바위갓의 시작 합류도 열 수 있습니다.
- 모든 원거리 동료의 사거리는 560입니다. 대형 이동 제한과 공격 범위를 분리해 적이 나타날 때부터 공격합니다. 바위갓의 근접 역할은 유지합니다.
- 기본 3회 튕김과 화상·감속·젖음/증기·빙결·전도는 처음부터 열려 있습니다. 성장으로 4회·5회 튕김, 피해 유지율과 연결 반경을 높입니다.
- 일반 적 36/60/90/132/180 + 보스 1명, 총 499명을 군집으로 상대합니다. HP 배율은 0.8/0.9/1/1.15/1.35로 조정했습니다. 실제 탄의 짧은 궤적·방향 고리·압축 타격을 보강하며 장식 실 파티클만 제한합니다.
- 9종 재질 조작·Good/Perfect 보상·직접 부화의 첫 두 역할과 셔플백·기존 도감 키는 유지합니다. 타워 전용 강화와 판 안의 구매는 제거했습니다.

노드 12개의 가격·효과·조건, 보상 저장과 시작 흐름, 물량 튜닝은 [성장·군집 전투 정의](../docs/growth-combat.md), 속성의 실제 비행·반응은 [속성 전투 정의](../docs/element-combat.md)에 있습니다. 수치는 Config에서 관리합니다.

`npm test`는 실제 마우스·390px 터치의 입력/완성/취소/과압/오디오/일시정지와 연습 저장 차단을 확인합니다. `npm run test:growth`는 기존 프로필에서 선택·구매·더블클릭·자연 패배·재시작·실제 방어 부화·즉시 새로고침을 확인합니다.

`npm run test:elements` 또는 `npm run test:chain-natural`은 실제 웨이브·HP·피해·이동을 사용합니다. 성공 Good 부화만 5초마다 제공하며 PC는 기본 3회, 390px은 성장 5회 튕김으로 499명과 보스를 끝까지 확인합니다. 130~144초 구간은 실제 시간으로 재생하며 다른 구간은 60Hz로 빠르게 진행합니다. 생성물은 `artifacts/element-combat/`에 남으며 자동 assertion 외에 실제 캡처·영상 프레임을 검토합니다.

`node tests/element-natural.e2e.cjs --serve`는 http://127.0.0.1:8772 에서 같은 130~144초 전투를 재생합니다. `npm run check`는 고정된 공식 SDK 해시와 ESM 구문을 확인합니다. 내부 경계와 부하 벤치마크는 개발 중 임시로 실행하며 영구 단위 테스트로 누적하지 않습니다.

이번 검증의 5웨이브 완주는 부화 성공을 일정하게 제공한 격리 시나리오입니다. 사람의 무보조 난이도, 실기기 모바일, 사람의 청취, 모든 재질/특성 조합과 장기 성장 경제는 미검증입니다. 정확한 head/merge SHA·성능 비교·공개 배포 확인은 이번 PR에 기록합니다.

## 검증·배포

[0.11.3 SDK 갱신 검증](../docs/verification-gamekit031-local.json): 공식 모듈·manifest SHA-256, ESM 구문, 게임 코드 보존 검사는 PASS입니다. Linux Chromium은 시작 시 로컬 소켓 권한 오류로 차단되어 이번 버전의 브라우저 사용자 시나리오는 미실행이며, 사용자 요청으로 이번 호환 PATCH는 정적 검증을 기준으로 배포하며 실제 플레이 재검증은 추후로 남깁니다. 아래 기록은 각 과거 버전의 결과입니다.

[0.11.2 로컬 Edge 155 검증](../docs/verification-name-local.json): 20개 PASS, 오류 0. [0.11.1 공개 Pages 검증](../docs/verification-pages.json)도 같은 게임 흐름에서 20개 PASS입니다. 마우스·390×844 터치 압착, 조기 해제·취소·과압, Good 1명/무결점 3명 부화, 중복 보상 없음, 오디오 20개 버퍼·실제 출력 샘플, 도감·일시정지·재시작·저장 복원, 방어 웨이브를 확인했습니다. [모바일 화면](../docs/squish-born-mobile.png).

물리 스마트폰·스피커 청취·5웨이브 전체 밸런스·9종의 모든 특성과 겹볼 조합은 이번 재검증 범위가 아닙니다. 멀티플레이 기능은 없습니다. 원본의 과거 검증 주장을 현재 PASS로 합산하지 않습니다.

PR CI는 실제 내장 SDK 해시와 ESM 구문을 검사합니다. main 병합 시 `index.html`과 참조하는 원본 `src/`, `assets/`를 GitHub Actions Pages에 내용 변경 없이 복사합니다. CI 구문 검사와 실제 브라우저 검증 기록은 별개입니다.

## 원본·공통 모듈·권리

원본 출처는 **왁뿌 부화장 0.11.0**입니다. 현재 정식 이름은 게임 화면·문서 제목·도움말·진단 모두 **꾹꾹 디펜스 / Squish Born**으로 맞췄으며, 그림·재질·조작·저장 키는 유지했습니다. [원본 출처·SHA-256](../docs/origin.json) · [이번 수정과 구조 검토](../docs/refactor.md) · [GameKit 고정 정보](../docs/gamekit.json).

GameKit **v0.3.1** / dist **72b09b260edf9650353017acb49c06873fe9f5a1**의 공식 input·simloop를 그대로 내장합니다. 이전 pointer capture/listener와 자체 accumulator/rAF chain을 제거했습니다. 게임 판정·보상·전투는 하나의 Simulation, 각 재질은 WaxBall 하위 타입, 겹볼은 기존 재질을 조합해 상태를 소유합니다. 단독 로컬 플레이에 불필요한 네트워크·예측·호환 번들은 추가하지 않았습니다.

[음원 출처·CC0 확인](../docs/audio-sources.md)을 읽어 주세요. 모든 기존 음원·그래픽 고지를 유지했습니다. 게임 전체에 MIT 등 새 라이선스를 임의 부여하지 않습니다. 공개됨이 별도 재사용 라이선스를 의미하지 않습니다.

[개발 규칙](https://github.com/byh-playground/bloom-reference/blob/006093adbbe27d2566a60ceacac1d544fd9e1978/rules/development.html) · [관리·검증 규칙](https://github.com/byh-playground/bloom-reference/blob/006093adbbe27d2566a60ceacac1d544fd9e1978/rules/project-management.html) · [UI/UX 규칙](https://github.com/byh-playground/bloom-reference/blob/006093adbbe27d2566a60ceacac1d544fd9e1978/rules/visual-ux.html)
