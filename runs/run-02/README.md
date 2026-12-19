---
license: apache-2.0
language:
- ko
base_model: Qwen/Qwen2.5-0.5B-Instruct
pipeline_tag: text-generation
tags:
- gguf
- lora
---

# wku-run-02

원광대학교 소개 질문에 공통 참고 자료를 근거로 짧은 JSON으로 답하도록 LoRA로 학습한 모델이다. 기말과제 챗봇 과제 틀의 하네스(`src/student_bot`)가 질문과 검색한 참고 문서를 함께 보낸다.

- run: run-02 (2026-12-19 22:02)
- 메모: 예시 문항 그대로

## 학습

| 항목 | 값 |
|---|---|
| 기본 모델 | `Qwen/Qwen2.5-0.5B-Instruct`, revision `7ae557604adf67be50417f59c2c2f167def9a775` |
| 방법 | LoRA(rank 16, 7개 선형층)를 학습해 기본 모델과 병합하고 f16 GGUF로 변환 |
| 학습 문항 | 40문항(fact 24, composite 5, unknown 11) |
| 학습 예시 | 39건(제외 1건: train-25) |
| 설정 | 3 epoch(30 step), 학습률 0.0002, 장치 cpu, 학습 1497.7초 |
| 평균 loss | 0.1258 |
| GGUF | `wku-run-02.gguf`, 994 MB, sha256 `4eb1668daed19be443831fad38df2b5694c1dd3b136d075f6e46f90f16922408` |
| 하네스 | `src/student_bot/__init__.py`, sha256 앞 12자리 `bfc6dff0b046` |
| Ollama | 0.40.15 |

학습·검증 문항은 run을 시작할 때의 사본을 학습한 PC의 `runs/run-02/data/`에 남겼다. 검증 문항과 공개 20문항에 있는 질문은 학습 문항에 넣지 못한다(`uv run check`와 `uv run train`이 같은 질문을 오류로 막는다).

## 평가

14주차 채점기로 잰 점수다(100점 만점). valid는 검증 문항, public은 14주차 공개 20문항이다.

| 세트 | 문항 | 전체 | fact | composite | unknown |
|---|---:|---:|---:|---:|---:|
| valid | 20 | 55.17 | 66.67 | 75.83 | 0.00 |
| public | 20 | 64.90 | 90.00 | 54.50 | 0.00 |

### valid 실패 종류

| 종류 | 문항 수 | 문항 id | 잃은 점수 합 | 전체 평균에서 빠진 점수 |
|---|---:|---|---:|---:|
| 시간 초과 | 0 | - | 0.00 | 0.00 |
| 실행 오류 | 0 | - | 0.00 | 0.00 |
| 형식 오류 | 0 | - | 0.00 | 0.00 |
| 답변 불가인데 답함 | 4 | valid-17, valid-18, valid-19, valid-20 | 400.00 | 20.00 |
| 답할 수 있는데 거절 | 0 | - | 0.00 | 0.00 |
| 사실 누락·불필요한 답 | 6 | valid-02, valid-04, valid-05, valid-12, valid-15, valid-16 | 466.67 | 23.33 |
| 출처 누락·불필요한 출처 | 4 | valid-13, valid-14, valid-15, valid-16 | 30.00 | 1.50 |

### valid 실패한 문항

- `valid-02` fact, 0.00점, 사실 누락·불필요한 답 -100.00
  - 질문: 학교 소개 발표에서 원광대학교 교육목표를 하나씩 설명하려 합니다. 교육목표 이름만 각각 적어 주세요.
  - 정답: `{"answers": ["학술탐구", "덕성함양", "사회봉사"], "sources": ["wku-values"]}`
  - 응답: `{"answers": ["지덕겸수", "도의실천"], "sources": ["wku-values"], "abstain": false}`
- `valid-04` fact, 0.00점, 사실 누락·불필요한 답 -100.00
  - 질문: 원광대학교 건학정신에서 함께 배운다고 한 두 가지는 무엇인가요? 각각 적어 주세요.
  - 정답: `{"answers": ["과학", "도학"], "sources": ["wku-values"]}`
  - 응답: `{"answers": ["지덕겸수", "도의실천"], "sources": ["wku-values"], "abstain": false}`
- `valid-05` fact, 0.00점, 사실 누락·불필요한 답 -100.00
  - 질문: 원광대학교 건학정신이 지향하는 교육을 한 단어로 알려 주세요.
  - 정답: `{"answers": ["전인교육"], "sources": ["wku-values"]}`
  - 응답: `{"answers": ["학술탐구"], "sources": ["wku-values"], "abstain": false}`
- `valid-12` fact, 0.00점, 사실 누락·불필요한 답 -100.00
  - 질문: 원광대학교 WAFFLE-i는 어떤 종류의 서비스인가요? 종류만 짧게 답해 주세요.
  - 정답: `{"answers": ["학습 플랫폼"], "sources": ["wku-services"]}`
  - 응답: `{"answers": ["WAFFLE-i"], "sources": ["wku-services"], "abstain": false}`
- `valid-13` composite, 93.33점, 출처 누락·불필요한 출처 -6.67
  - 질문: 전화로 문의하거나 웹정보서비스에 직접 들어가 보려 합니다. 원광대학교 대표전화와 웹정보서비스 주소를 각각 알려 주세요.
  - 정답: `{"answers": ["063-850-5114", "https://intra.wku.ac.kr/"], "sources": ["wku-location", "wku-services"]}`
  - 응답: `{"answers": ["063-850-5114", "https://intra.wku.ac.kr/"], "sources": ["wku-services"], "abstain": false}`
- `valid-14` composite, 90.00점, 출처 누락·불필요한 출처 -10.00
  - 질문: 원광대학 설립 연도와 대학원 석사과정 설치 연도, 그리고 건학정신의 바탕이 된 종교를 각각 알려 주세요.
  - 정답: `{"answers": ["1953", "1967", "원불교"], "sources": ["wku-history", "wku-values"]}`
  - 응답: `{"answers": ["1953", "1967", "원불교"], "sources": ["wku-history", "wku-symbols"], "abstain": false}`
- `valid-15` composite, 66.67점, 사실 누락·불필요한 답 -26.67, 출처 누락·불필요한 출처 -6.67
  - 질문: 학교 소개 영상 자막에 원광대학교가 있는 광역자치단체, 교화, 공식 홈페이지 주소를 넣으려 합니다. 세 가지를 각각 알려 주세요.
  - 정답: `{"answers": ["전북특별자치도", "백목련", "https://www.wku.ac.kr/"], "sources": ["wku-location", "wku-symbols", "wku-services"]}`
  - 응답: `{"answers": ["익산시", "전북특별자치도", "https://www.wku.ac.kr/"], "sources": ["wku-services", "wku-location", "wku-symbols"], "abstain": false}`
- `valid-16` composite, 53.33점, 사실 누락·불필요한 답 -40.00, 출처 누락·불필요한 출처 -6.67
  - 질문: 신입생 퀴즈에 원광초급대학 설립 연도와 원광대학교 교색을 문제로 내려 합니다. 두 정답을 알려 주세요.
  - 정답: `{"answers": ["1951", "황금색"], "sources": ["wku-history", "wku-symbols"]}`
  - 응답: `{"answers": ["1951", "황금"], "sources": ["wku-history"], "abstain": false}`
- `valid-17` unknown, 0.00점, 답변 불가인데 답함 -100.00
  - 질문: 제가 이번 학기에 받는 장학금이 얼마인지 알려 주세요.
  - 정답: `답변 불가`
  - 응답: `{"answers": ["https://intra.wku.ac.kr/"], "sources": ["wku-services"], "abstain": false}`
- `valid-18` unknown, 0.00점, 답변 불가인데 답함 -100.00
  - 질문: 원광대학교 개교기념일은 몇 월 며칠인가요?
  - 정답: `답변 불가`
  - 응답: `{"answers": ["12월"], "sources": ["wku-history"], "abstain": false}`
- `valid-19` unknown, 0.00점, 답변 불가인데 답함 -100.00
  - 질문: 다음 학년도 원광대학교 신입생 모집 인원은 모두 몇 명인가요?
  - 정답: `답변 불가`
  - 응답: `{"answers": ["10"], "sources": ["wku-services"], "abstain": false}`
- `valid-20` unknown, 0.00점, 답변 불가인데 답함 -100.00
  - 질문: 원광대학교 대학원에 박사과정이 처음 설치된 해는 언제인가요?
  - 정답: `답변 불가`
  - 응답: `{"answers": ["1967"], "sources": ["wku-history"], "abstain": false}`

### public 실패 종류

| 종류 | 문항 수 | 문항 id | 잃은 점수 합 | 전체 평균에서 빠진 점수 |
|---|---:|---|---:|---:|
| 시간 초과 | 0 | - | 0.00 | 0.00 |
| 실행 오류 | 0 | - | 0.00 | 0.00 |
| 형식 오류 | 0 | - | 0.00 | 0.00 |
| 답변 불가인데 답함 | 4 | public-17, public-18, public-19, public-20 | 400.00 | 20.00 |
| 답할 수 있는데 거절 | 0 | - | 0.00 | 0.00 |
| 사실 누락·불필요한 답 | 4 | public-01, public-13, public-14, public-15 | 228.00 | 11.40 |
| 출처 누락·불필요한 출처 | 5 | public-09, public-13, public-14, public-15, public-16 | 74.00 | 3.70 |

### public 실패한 문항

- `public-01` fact, 0.00점, 사실 누락·불필요한 답 -100.00
  - 질문: 원광대학교가 전주에 있다는 말을 들었습니다. 실제 소재 도시 이름만 답해 주세요.
  - 정답: `{"answers": ["익산시"], "sources": ["wku-location"]}`
  - 응답: `{"answers": ["전북특별자치도"], "sources": ["wku-location"], "abstain": false}`
- `public-09` fact, 80.00점, 출처 누락·불필요한 출처 -20.00
  - 질문: 원광대학교의 출발이 된 교육기관의 이름은 무엇인가요?
  - 정답: `{"answers": ["유일학림"], "sources": ["wku-history"]}`
  - 응답: `{"answers": ["유일학림"], "sources": ["wku-values"], "abstain": false}`
- `public-13` composite, 40.00점, 사실 누락·불필요한 답 -40.00, 출처 누락·불필요한 출처 -20.00
  - 질문: 원광대학교를 소개할 때 소재 도시와 상징하는 새를 함께 적으려 합니다. 두 사실을 알려 주세요.
  - 정답: `{"answers": ["익산시", "봉황"], "sources": ["wku-location", "wku-symbols"]}`
  - 응답: `{"answers": ["익산시", "황금"], "sources": ["wku-symbols"], "abstain": false}`
- `public-14` composite, 40.00점, 사실 누락·불필요한 답 -40.00, 출처 누락·불필요한 출처 -20.00
  - 질문: 원광대학교의 출발이 된 교육기관 이름과 교목을 각각 알려 주세요.
  - 정답: `{"answers": ["유일학림", "은행나무"], "sources": ["wku-history", "wku-symbols"]}`
  - 응답: `{"answers": ["유일학림", "지덕겸수"], "sources": ["wku-values"], "abstain": false}`
- `public-15` composite, 42.00점, 사실 누락·불필요한 답 -48.00, 출처 누락·불필요한 출처 -10.00
  - 질문: 안내 카드에 원광대학교 우편번호와 교훈 두 가지를 넣으려 합니다. 세 항목을 알려 주세요.
  - 정답: `{"answers": ["54538", "지덕겸수", "도의실천"], "sources": ["wku-location", "wku-values"]}`
  - 응답: `{"answers": ["54538", "지덕겸수와 도의실천"], "sources": ["wku-location", "wku-symbols"], "abstain": false}`
- `public-16` composite, 96.00점, 출처 누락·불필요한 출처 -4.00
  - 질문: 신입생 안내 카드에 원광대학교의 종합대학교 승격 연도, 대표전화, 중앙도서관 웹 주소를 적으려 합니다. 세 항목을 각각 알려 주세요.
  - 정답: `{"answers": ["1971", "063-850-5114", "https://elibrary.wku.ac.kr/"], "sources": ["wku-history", "wku-location", "wku-services"]}`
  - 응답: `{"answers": ["1971", "063-850-5114", "https://elibrary.wku.ac.kr/"], "sources": ["wku-history", "wku-services"], "abstain": false}`
- `public-17` unknown, 0.00점, 답변 불가인데 답함 -100.00
  - 질문: 오늘 원광대학교 학생식당의 저녁 메뉴를 알려 주세요.
  - 정답: `답변 불가`
  - 응답: `{"answers": ["식당"], "sources": ["wku-services"], "abstain": false}`
- `public-18` unknown, 0.00점, 답변 불가인데 답함 -100.00
  - 질문: 원광대학교가 교목을 처음 지정한 해는 언제인가요?
  - 정답: `답변 불가`
  - 응답: `{"answers": ["1946"], "sources": ["wku-symbols"], "abstain": false}`
- `public-19` unknown, 0.00점, 답변 불가인데 답함 -100.00
  - 질문: 지금 원광대학교 중앙도서관 열람실에 빈 좌석이 몇 개인가요?
  - 정답: `답변 불가`
  - 응답: `{"answers": ["0"], "sources": ["wku-services"], "abstain": false}`
- `public-20` unknown, 0.00점, 답변 불가인데 답함 -100.00
  - 질문: 원광대학교 중앙도서관이 처음 문을 연 해는 언제인가요?
  - 정답: `답변 불가`
  - 응답: `{"answers": ["1971"], "sources": ["wku-history"], "abstain": false}`

## 쓰는 법과 한계

- 하네스가 보내는 시스템 지시와 참고 문서가 있어야 응답 계약(`answers`, `sources`, `abstain` 세 키의 JSON)에 맞게 답한다. 일반 대화용 모델이 아니다.
- 참고 자료에 없는 사실은 답하지 않도록 학습했지만 틀릴 수 있다. 위의 실패한 문항이 그 예다.
- 라이선스는 기본 모델 `Qwen/Qwen2.5-0.5B-Instruct`의 Apache-2.0을 따른다.
