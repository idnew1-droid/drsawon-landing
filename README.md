# 사초생 박사원 랜딩 — 운영 메모

## 배포 (GitHub Pages)
- 저장소: `idnew1-droid/drsawon-landing`, `main` 브랜치
- 공개 URL: https://idnew1-droid.github.io/drsawon-landing/
- 배포 파일: `index.html`, `prompts.md`, `README.md`, `assets/`
- Drive 정본 홈: `AI YouTube/박사원` (ID 19l8hf6t6FL2bF8QN1qm9QGKKnga39hIT)

## 프롬프트 동기화 (주간 제작 완료 조건)
- 전문 정본은 `../01_프롬프트팩_v1.md`다. 새 Day 프롬프트를 추가하면 같은 제작 회차에서 반드시 아래를 실행한다.
  1. `python3 .taste-skill/build.py`
  2. `index.html`의 PROMPTS 개수와 최신 ID가 프롬프트팩·캡션·블로그 payload 번호와 같은지 확인
  3. `index.html`, `prompts.md`, `README.md`를 GitHub Pages에 배포
  4. 라이브 URL에서 `?utm_campaign=promptN`으로 들어갔을 때 해당 프롬프트가 자동으로 열리는지 확인
- 빌더는 프롬프트 전문을 MD에서 글자 단위로 추출하고, 설명·요약은 해당 Day의 `captions.md`와 블로그 payload에서 가져온다. `index.html`을 손으로 고치면 다음 빌드에서 사라지므로 템플릿과 빌더를 고친다.
- 딥링크 형식: `?utm_campaign=prompt55`, `?prompt=p55`, `#p55` 모두 지원한다. 검색과 분류 필터도 PROMPTS 배열에서 자동 생성된다.
- `prompts.md`는 전체 프롬프트 다운로드 파일이며 빌더가 함께 재생성한다.

## GA4 측정 ID 교체 (1곳)
- `.taste-skill/template.html` 상단 `<head>`의 `window.GA_MEASUREMENT_ID = 'G-XXXXXXXXXX';` 한 줄을 실제 ID로 교체한 뒤 빌드·배포한다.
- 교체하면 gtag가 자동 로드되고, 복사 버튼 클릭마다 `copy_prompt` 이벤트(`prompt_id`, `prompt_name`)가 전송된다.
- 실제 ID가 들어가기 전까지 복사 CTR은 측정 불가로 보고한다. 플레이스홀더 상태의 dataLayer만 보고 측정된다고 말하지 않는다.

## 광고·수익화 슬롯
- `.ad-slot` 2곳이 `hidden` 상태로 예약돼 있다: 본문 중간(`data-ad-slot="in-content"`), 하단(`data-ad-slot="pre-footer"`).
- 광고를 붙일 때 해당 div의 `hidden`을 제거하고 승인된 광고 코드를 넣는다.
- 전체 다운로드와 확장팩 안내가 프롬프트 목록 아래에 있다. 유료 확장팩 링크는 실제 상품 페이지가 준비된 뒤에만 연결한다.

## 사진 교체 시
- 오픈 컬렉션 사진 4장은 `assets/`에 있고 푸터에 크레딧이 표기돼 있다. 같은 파일명으로 교체하면 크레딧 줄도 함께 고친다.
- 박사원 아바타: `assets/drsawon_avatar.jpg` (자체 제작 일러스트, 히어로·소개·CTA·파비콘에 동시 반영)
