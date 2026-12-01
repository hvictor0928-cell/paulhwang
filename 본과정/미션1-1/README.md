# 미션 1-1 AI Agent에게 일 시키기 — 리뷰 답글 (할매손칼국수, 가상 매장)

사장님 대신 네이버 리뷰 답글을 쓰는 딸을 위해, AI에게 "할매손 사장님" 역할을 주고 답글을 맡겨 본 기록입니다.

| 순서 | 문서 | 한 줄 소개 |
|:-:|---|---|
| 1 | [docs/model-comparison.md](docs/model-comparison.md) | Claude·ChatGPT(무료)·Gemini(무료)를 같은 프롬프트와 셀 수 있는 기준 4개로 비교해 Claude 선정 |
| 2 | [docs/system-design.md](docs/system-design.md) | 페르소나 6요소, 시스템·유저 프롬프트·입력 템플릿, Few-shot 3건, 환각 검증 5건(Pass 4·Fail 1), v1→v2 |
| 3 | [docs/run-log.md](docs/run-log.md) | 작업 기록과 14턴 대화 원문(조건 변경·같은 입력 반복·[환각] 표시), v2 확인 실행 |
| 4 | [docs/unresolved.md](docs/unresolved.md) | 끝내 풀지 못한 과업 2건(정보표 밖 질문, 답글만 출력) |

`docs/원문/`: 모델 3종 비교 원문 PDF, Few-shot 실행 PDF.
가상 매장·가상 리뷰만 사용했고, 실명·계정 정보는 넣지 않았습니다.
