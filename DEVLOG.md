---
name: 질문연금술사 (질문 생성기)
summary: 글·PDF·유튜브·웹 자료를 분석해 분석·종합·평가 수준의 핵심 질문을 만들고, 학생의 질문 능력을 진단하는 AI 앱
status: paused
type: web
stack: [Python, Flask, OpenAI API, PyPDF2, YouTube Transcript API, Render]
tool: Cursor
portfolio: public
demo:
---

<!--
status    : idea | in-progress | paused | done
type      : web (웹앱) | desktop (PC 프로그램) | both (둘 다) | mobile (휴대폰 앱)
tool      : Claude Code | Antigravity | 둘 다
portfolio : public | summary | hidden
2026-12-07 저장소의 코드·개발 지침서(question_generator_gpts_guide.md)·커밋 기록을 바탕으로 정리한 기록이다.
-->

## 목적

- 학생이 자료를 읽고 주제와 관련된 핵심 질문을 스스로 찾아내는 능력을 기르도록 돕는다.
- 블룸의 분류(분석·종합·평가)를 기준으로 고차원 질문을 만들고, 학생의 질문 수준을 객관식으로 진단한 뒤 AI 피드백과 학습 전략을 제안한다.

## 핵심 기능

- [x] 콘텐츠 입력 처리 (텍스트, PDF, 유튜브 자막, 웹사이트)
- [x] 요약 및 핵심 주제 추출 (OpenAI API)
- [x] 분석·종합·평가 유형별 고차원 질문 생성
- [ ] 이미지·스캔 자료 OCR (배포 문제로 임시 비활성화)
- [ ] 객관식 질문 수준 진단과 채점
- [ ] AI 피드백 및 학습 전략 제안
- [ ] Render 배포 안정화

## 작업 경과

### 2025-06-27 · Cursor

- Render 배포를 위해 의존성 버전 조정 (OpenAI 0.28.1, pydantic 1.x, Python 3.9 호환), gunicorn·wsgi 설정
- 배포 오류를 줄이려고 OCR 기능 임시 비활성화

### 2025-06-21 · Cursor

- Flask 기반 첫 버전: 콘텐츠 처리, 질문 생성, 결과 표시 화면

## 다음 작업

- [ ] Render 배포가 정상 동작하는지 확인하고 주소를 기록
- [ ] OpenAI 라이브러리를 최신 버전으로 올리고 모델 교체 검토
- [ ] 객관식 진단·피드백 기능 구현 (개발 지침서 기능 4~6)
- [ ] OCR 기능 다시 켜기
