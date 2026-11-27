# 🎬 프리컷 (Pre-Cut)

AI 영상 생성 전에 **미리보기 스틸컷**과 **바로 붙여넣는 영어 영상 프롬프트**를 만들어 주는 싱글 파일 모바일 웹앱입니다.

- 라이브: https://royfafa.github.io/precut/
- 구성: `index.html` 한 파일 (외부 빌드·서버 없음, GitHub Pages로 바로 배포)

## 사용 방법

1. 앱 오른쪽 위 **API 키 설정**을 누릅니다.
2. [Google AI Studio](https://aistudio.google.com/apikey)에서 무료로 발급한 Gemini API 키를 입력하고 **연결 테스트** → **저장**합니다.
3. 장면 설명을 한 줄 입력하고 비율·구도·색감·스타일·타겟 AI를 고른 뒤 **✨ 미리보기 생성**을 누릅니다.

## 동작

- 프롬프트 생성: Google Gemini (`gemini-3.5-flash-lite` 기본, 설정에서 모델 변경 가능 — `gemini-2.5-flash`는 2026-12-01 지원 종료)
- 스틸컷 미리보기: [Pollinations.ai](https://pollinations.ai) 무료 이미지 엔드포인트 (키 불필요)
  - 무료 등급은 IP당 45초에 1장까지라, 2장째는 첫 장이 끝난 뒤 45초 간격을 지켜 순서대로 그립니다(슬롯에 남은 초 표시).
- 최근 생성 기록 3건과 선택값은 브라우저 localStorage에만 저장됩니다.

## 보안

- API 키는 사용자 브라우저의 localStorage에만 저장되며, 이 저장소에는 어떤 키도 포함되지 않습니다.
- 공용 기기에서는 설정에서 **[키 삭제]** 를 눌러 주세요.
