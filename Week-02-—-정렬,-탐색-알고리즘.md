## 주차 목표

- 입력 크기를 바탕으로 필요한 시간복잡도를 판단할 수 있다.
- 정렬과 탐색을 활용해 비효율적인 풀이를 개선할 수 있다.
- 연속된 구간을 효율적으로 탐색할 수 있다.
- 정렬 기준과 탐색 조건을 코드로 정확하게 구현할 수 있다.

## 학습 범위

### 정렬

- 기본 정렬
- 오름차순·내림차순
- 다중 조건 정렬
- 객체와 문자열 정렬
- 정렬 후 중복 제거

### 이분탐색

- 정렬된 배열에서 값 찾기
- Lower Bound와 Upper Bound
- 파라메트릭 서치

### 구간 처리

- 누적합
- 투 포인터
- 슬라이딩 윈도우

<a id="week-02-assignment"></a>

## 과제

> 과제 PR 마감: 목요일 오프라인 스터디 전까지 (2026.10.08. 14:00)

<details>
<summary><strong>1. 정렬</strong></summary>

<br>

| 구분 | 문제 | 플랫폼 | 난이도 | 링크 |
|:---:|---|---|:---:|:---:|
| 필수 | K번째수 | 프로그래머스 | Level 1 | [문제 풀기](https://school.programmers.co.kr/learn/courses/30/lessons/42748) |
| 필수 | 1208. Flatten | SWEA | D3 | [문제 풀기](https://swexpertacademy.com/main/code/problem/problemDetail.do?contestProbId=AV139KOaABgCFAYh) |
| 도전 | H-Index | 프로그래머스 | Level 2 | [문제 풀기](https://school.programmers.co.kr/learn/courses/30/lessons/42747) |

### 학습 포인트

- 언어에서 제공하는 정렬 함수를 사용할 수 있다.
- 오름차순과 내림차순 정렬의 차이를 이해한다.
- 정렬된 배열에서 최솟값과 최댓값을 쉽게 찾을 수 있다.
- 문제에서 요구하는 조건에 따라 정렬 기준을 설정할 수 있다.
- 정렬을 단순한 결과 출력이 아니라 문제 해결을 위한 전처리로 활용한다.
- 일반적인 비교 기반 정렬의 시간복잡도 `O(N log N)`을 이해한다.

### 문제를 풀고 생각해보기

- 정렬하지 않고 문제를 해결한다면 어떤 방법을 사용할 수 있을까?
- 데이터가 정렬되어 있으면 어떤 정보를 더 쉽게 찾을 수 있을까?
- 정렬에 `O(N log N)`이 필요하더라도 정렬을 사용하는 것이 유리한 경우는 언제일까?

</details>


<details>
<summary><strong>2. 이분 탐색</strong></summary>

<br>

| 구분 | 문제 | 플랫폼 | 난이도 | 링크 |
|:---:|---|---|:---:|:---:|
| 필수 | 704. Binary Search| LeetCode | Easy | [문제 찾기](https://leetcode.com/problems/binary-search/description/) |
| 필수 | 34. Find First and Last Position of Element in Sorted Array  | LeetCode | Medium | [문제 찾기](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/description/) |
| 도전 | 입국심사 | 프로그래머스 | Level 3 | [문제 풀기](https://school.programmers.co.kr/learn/courses/30/lessons/43238) |

### 학습 포인트

- 정렬된 데이터에서 탐색 범위를 절반씩 줄이는 원리를 이해한다.
- `left`, `right`, `mid`가 각각 어떤 범위를 나타내는지 이해한다.
- 탐색 대상과 `mid`의 값을 비교하여 다음 탐색 범위를 결정할 수 있다.
- 이분 탐색의 종료 조건을 정확하게 설정할 수 있다.
- 선형 탐색 `O(N)`과 이분 탐색 `O(log N)`의 차이를 이해한다.
- 배열의 값을 찾는 것뿐 아니라 정답의 범위 자체를 이분 탐색할 수 있음을 이해한다.
- 파라메트릭 서치에서 특정 값이 정답으로 가능한지 판별하는 조건을 만들 수 있다.

### 문제를 풀고 생각해보기

- 이분 탐색을 하기 전에 데이터가 정렬되어 있어야 하는 이유는 무엇일까?
- `left`, `right`를 잘못 갱신하면 어떤 문제가 발생할까?
- `mid`를 직접적인 정답이 아니라 가능한 정답 후보로 생각하면 어떤 문제를 해결할 수 있을까?

</details>


<details>
<summary><strong>3. 구간 처리</strong></summary>

<br>

| 구분 | 문제 | 학습 알고리즘 | 플랫폼 | 난이도 | 링크 |
|:---:|---|---|---|:---:|:---:|
| 필수 | 4835. 구간합 **python only** | 누적합 | SWEA | D2 | [문제 찾기](https://swexpertacademy.com/main/code/problem/problemList.do?problemTitle=4835) |
| 필수 | 303. Range Sum Query | 누적합 | LeetCode | Easy | [문제 찾기](https://leetcode.com/problems/range-sum-query-immutable/description/) |
| 필수 | 연속된 부분 수열의 합 | 투 포인터 | 프로그래머스 | Level 2 | [문제 풀기](https://school.programmers.co.kr/learn/courses/30/lessons/178870) |
| 도전 | 할인 행사 | 슬라이딩 윈도우 | 프로그래머스 | Level 2 | [문제 풀기](https://school.programmers.co.kr/learn/courses/30/lessons/131127) |

### 학습 포인트

#### 누적합

- 반복되는 구간 합 계산을 미리 계산한 값으로 처리할 수 있다.
- 누적합 배열이 무엇을 의미하는지 이해한다.
- 특정 구간의 합을 누적합의 차이로 계산할 수 있다.
- 매번 직접 더하는 방법과 누적합을 사용하는 방법의 시간복잡도를 비교한다.

#### 투 포인터

- 두 개의 포인터가 현재 탐색하고 있는 구간을 나타내도록 만들 수 있다.
- 현재 구간의 상태에 따라 왼쪽 또는 오른쪽 포인터를 이동할 수 있다.
- 이미 확인한 범위를 다시 탐색하지 않는 이유를 이해한다.
- 모든 구간을 확인하는 `O(N²)` 방식과 투 포인터를 사용하는 `O(N)` 방식의 차이를 이해한다.

#### 슬라이딩 윈도우

- 일정한 크기의 연속된 구간을 효율적으로 이동시킬 수 있다.
- 새로운 값이 들어오고 기존 값이 빠지는 방식으로 현재 상태를 갱신할 수 있다.
- 매번 구간 전체를 다시 계산하지 않고 이전 계산 결과를 재사용할 수 있다.
- 투 포인터와 슬라이딩 윈도우의 차이를 이해한다.

### 문제를 풀고 생각해보기

- 구간의 합을 여러 번 물어본다면 매번 처음부터 더해야 할까?
- 탐색해야 하는 구간의 크기가 계속 달라진다면 어떤 방법을 사용할 수 있을까?
- 탐색해야 하는 구간의 크기가 고정되어 있다면 어떤 방법을 사용할 수 있을까?
- 누적합, 투 포인터, 슬라이딩 윈도우는 각각 어떤 상황에서 사용하는 것이 좋을까?

</details>


<a id="week-02-mock-test"></a>
## 모의 코딩 테스트

> 문제는 오프라인 스터디 당일 공개합니다.

| 항목 | 내용 |
|---|---|
| 진행 시간 | 약 2시간 |
| 문제 수 | 2~3문제 |
| 사용 언어 | 개인 주 언어 |
| AI 사용 | 금지 |
| 풀이 검색 | 금지 |

### 테스트 문제

테스트 종료 후 문제 정보를 추가합니다.

<details>
<summary><strong>문제 1</strong></summary>

<br>

| 항목 | 내용 |
|---|---|
| 문제 | 테스트 종료 후 공개 |
| 난이도 | - |
| 문제 링크 | - |

</details>

<details>
<summary><strong>문제 2</strong></summary>

<br>

| 항목 | 내용 |
|---|---|
| 문제 | 테스트 종료 후 공개 |
| 난이도 | - |
| 문제 링크 | - |

</details>

<details>
<summary><strong>문제 3</strong></summary>

<br>

| 항목 | 내용 |
|---|---|
| 문제 | 테스트 종료 후 공개 |
| 난이도 | - |
| 문제 링크 | - |

</details>

---

[← Home으로 돌아가기](Home)