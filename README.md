# Streaming Algorithms Experiment

## 프로젝트 개요
MovieLens 1M 데이터셋을 활용하여 스트리밍 알고리즘의
정확도, 메모리 사용량, 처리 시간을 비교한다.

## 데이터셋
- MovieLens 1M
- 1,000,209개 레코드
- MovieID 기반 스트리밍 처리

## 구현 알고리즘
- Bloom Filter
- Count-Min Sketch

## 실험 항목
- False Positive Rate
- Mean Absolute Error
- Mean Relative Error
- Memory Usage
- Processing Time
- Throughput

## 파라미터 비교
- Bloom Filter: bit array size, hash count
- Count-Min Sketch: width, depth

## 실행 방법
1. Google Colab에서 ipynb 파일을 실행한다.
2. 데이터셋을 다운로드한다.
3. 모든 코드 셀을 순서대로 실행한다.
4. CSV 결과와 그래프를 확인한다.

## 데이터 출처
https://grouplens.org/datasets/movielens/1m/
