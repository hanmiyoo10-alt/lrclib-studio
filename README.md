# LRCLIB 가사 스튜디오

**웹에서 바로 열기 (HTTPS):** https://hanmiyoo10-alt.github.io/lrclib-studio/

[LRCLIB](https://lrclib.net) / [LRCLIBup](https://lrclibup.boidu.dev) 규격에 맞는 싱크 가사(`.lrc`)와 `Lyricsfile 1.0 (.yaml)`을 브라우저에서 바로 변환·제작할 수 있는 단일 HTML 웹 앱입니다.

## 주요 기능
- **기존 가사 변환**: 로마자 → 한글 변환, 기존 타임스탬프에 원문 가사 이식, 원어 유지, 워터마크/ELRC 태그 정리, 멀티 타임스탬프 전개, 전체 오프셋 미세 조정
- **가사 → 싱크 찍기**: 일반 가사 붙여넣기 후 노래를 들으며 탭/스페이스바로 싱크 기록, 반주곡(`[au: instrumental]`) 모드, 자동 균등 분배
- **노래 재생 → 자동 제작**:
  - 로컬 음원·영상 파일 재생 및 오프스크린 캐시 파형 · 보컬 구간 자동 감지
  - YouTube / YouTube Music / Vimeo / SoundCloud / Dailymotion / 직링크 URL 및 외부 재생 타이머 지원
  - 실시간 음성인식(Web Speech API), 들으며 바로 받아쓰기(한글 IME 조합 안전 처리)
  - AI 고정밀 추출: 브라우저 Whisper AI(Web Worker 백그라운드 실행) 및 Gemini API 지원
- **모바일 최적화**: 외부 CDN 없는 순수 HTML/CSS/JS 단일 파일, 단일 재생 루프(~15fps), 대용량 파일 자동 디코딩 가드
