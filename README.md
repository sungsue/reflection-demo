# reflection-demo — Liquid Glass 물결 굴절 효과

[aikawakenichi.com](https://aikawakenichi.com/)의 'portfolio' 타이틀에 적용된 "수면이 일렁이는" 굴절 효과를 분석·재현한 데모입니다.

## 데모

- **`index.html`** — WebGL(순수 GLSL) 버전. 마우스/터치 위치를 중심으로 한 국소 렌즈 굴절, 마우스 이동 속도 기반 가변 파라미터, 색수차(prism), glow, 커서 정지 시 서서히 잦아드는 애니메이션까지 구현.
- **`svg-filter-demo.html`** — 원본 사이트의 기법(SVG `feTurbulence` → `feDisplacementMap`)을 그대로 재현한 경량 버전.

GitHub Pages를 켜면 `index.html`이 바로 실행됩니다.

## 원본 기법 분석 요약

원본 사이트는 두 가지 방식을 함께 사용합니다.

1. **텍스트 타이틀** — SVG 필터 `#glass-distortion`
   - `feTurbulence(fractalNoise)` 로 노이즈 생성 → `feDisplacementMap` 으로 픽셀 왜곡
   - `feSpecularLighting` 유리 광택 + 색수차(chromatic aberration)
2. **이미지 카드/슬라이더** — Three.js + OGL 기반 WebGL 셰이더
   - 마우스 중심 영향도: `pow(clamp(1 - dist/radius, 0, 1), falloff)`
   - `uEffectsMousePrism` / `uEffectsMouseGlow` / velocity blur 등

이 데모의 `index.html`은 위 WebGL 방식을 순수 WebGL로 재구현한 것입니다.

## index.html 주요 기능

- 마우스/터치 위치 기반 국소 굴절 렌즈 (반경·감쇠 조절)
- **마우스 이동 속도(가속/감속)** 에 따라 왜곡 강도·출렁임 속도·정지 대기·잦아듦 시정수를 가변 적용
- 심플렉스 노이즈 + 옵션 fractalNoise(멀티옥타브) 토글
- 색수차(prism), glow
- 커서 정지 → 일정 시간 후 **진폭이 서서히 잦아들며** 정지
- 컨트롤 패널: 파라미터 실시간 조절 + 설정 `localStorage` 저장/복원
- 영문 폰트 선택(브라우저 설치 폰트 감지 + 임베드 폰트)
- 모바일: 터치 드래그로 동일 조작(속도 매핑 동일), 컨트롤 패널 자동 숨김

## 폰트 라이선스

- **Cormorant** (Light Italic) — SIL Open Font License, Google Fonts. 원본의 상용 서체 *Silk Serif*의 무료 대체.
- **PP Neue Montreal** — 임베드된 파일은 데모/재현 목적. 실제 사용 시 [정식 라이선스](https://pangrampangram.com/products/neue-montreal) 필요.

## 크레딧

원본 디자인/효과: [Kenichi Aikawa](https://aikawakenichi.com/). 본 저장소는 학습·재현 목적의 데모입니다.
