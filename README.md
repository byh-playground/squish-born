# 꾹꾹 디펜스 · Squish Born

다양한 재질의 볼을 누르고 떼어 털실 동료를 부화시키고 작은 정원을 지키는 자동 디펜스 게임입니다. 재질마다 다른 감각과 타이밍을 익히며 동료를 모읍니다.

**[바로 플레이](https://byh-playground.github.io/squish-born/)** · [소개 영상](https://byh-playground.github.io/squish-born/#/showcase) · [BLOOM PLAYGROUND](https://byh-playground.github.io/bloom-world/playground/)

![속성별 털실 동료](docs/element-characters.png)

## 주요 특징

- 서로 다른 입력 타이밍을 가진 9종의 볼
- 동료 부화와 속성 조합을 활용한 정원 방어
- 정확한 입력에 따른 보상과 동료 도감
- 전투 없이 즐기는 연습 모드

## 플레이 방법

마우스 또는 터치로 볼을 누른 뒤 재질에 맞는 순간 놓습니다. 시작 화면에서 정원 방어 또는 연습 모드를 선택합니다.

PC·모바일 브라우저에서 실행하며 설치 가능한 웹 앱(PWA)을 지원합니다.

## 로컬 실행

저장소 루트에서 다음 명령을 실행합니다.

```sh
npm ci
npm run dev
```

터미널에 표시된 주소를 브라우저에서 엽니다. 로컬 개발에서는 원본 HTML과 모듈을 HTTP 서버에서 읽습니다. `npm run check`와 `npm test`를 사용합니다.

## 관련 문서

- [성장과 전투](docs/growth-combat.md)
- [속성 전투](docs/element-combat.md)
- [오디오 출처](docs/audio-sources.md)
- [개발 지침](AGENTS.md)
- [이전 README 기록](docs/readme-archive.md)
- [공통 개발 규칙](https://github.com/byh-playground/bloom-reference)

## Pages 배포

[Pages 워크플로](.github/workflows/pages.yml)는 PR과 게시 시 같은 절차로 `_site`를 만듭니다. 고정된 GameKit의 `browser-build.mjs stage _site`로 브라우저 코드와 공통 로더를 패키징하고 `browser-build.mjs verify _site`로 결과물을 검사합니다. 검증을 통과한 산출물만 게시하며 빌드 결과는 소스에 커밋하지 않습니다.
