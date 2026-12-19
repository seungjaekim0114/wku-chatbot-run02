# 실험 기록

`uv run train`이 run을 하나 기록할 때마다 이 파일을 다시 만든다. 직접 고치지 않는다.
run마다 모델 카드(`README.md`), 전체 결과(`result.json`), 그때의 학습·검증 문항 사본(`data/`)이 `run-NN/` 폴더에 있다. 두 run의 문항별 차이는 `uv run compare`로 본다.

| run | 메모 | 학습 문항 | 바뀐 학습 문항 | 학습 예시 | 학습 설정 | loss | valid | public |
|---|---|---:|---|---:|---|---:|---:|---:|
| [run-01](run-01/README.md) | 예시 문항 그대로 | 40 | - | 39 | 기본값 | 0.1258 | 55.17 | 64.90 |
| [run-02](run-02/README.md) | 예시 문항 그대로 | 40 | 없음 | 39 | 기본값 | 0.1258 | 55.17 | 64.90 |

바뀐 학습 문항은 바로 앞 run과 견준 것이다(+ 더함, - 뺌, 고침). 학습 설정은 `training.toml`의 값 가운데 과제 틀의 기본값(epochs 3, learning_rate 0.0002, rank 16, max_length 1024)과 다른 것만 적는다. 점수 뒤의 `*`는 앞 run과 그 세트의 문항이 달라 점수를 바로 비교할 수 없다는 표시다.

## 범주별 점수

| run | valid fact | valid composite | valid unknown | public fact | public composite | public unknown |
|---|---:|---:|---:|---:|---:|---:|
| run-01 | 66.67 | 75.83 | 0.00 | 90.00 | 54.50 | 0.00 |
| run-02 | 66.67 | 75.83 | 0.00 | 90.00 | 54.50 | 0.00 |
