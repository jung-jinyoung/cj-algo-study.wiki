# 주차 목표

- 가중치가 있는 그래프에서 최단 경로를 구할 수 있다.
- 서로소 집합을 이용해 원소의 연결 관계를 관리할 수 있다.
- 반복되는 계산을 DP 상태와 점화식으로 표현할 수 있다.
- 문제 구조에 따라 그래프 알고리즘과 DP를 구분할 수 있다.

## 학습 범위

### 최단 경로

- 우선순위 큐 복습
- 다익스트라 알고리즘
- 거리 배열
- 인접 리스트
- 최단 거리 갱신

### 서로소 집합

- Union-Find
- `find`와 `union`
- 경로 압축
- 집합 연결 여부 확인
- 사이클 판별

### 동적 계획법

- DP 상태 정의
- 점화식과 초기값
- 메모이제이션
- 바텀업과 탑다운
- 1차원 DP
- 2차원 DP
- 배낭과 LIS 기초

## 과제

> 과제 PR 마감: 화요일 23:59

<details>
<summary><strong>과제 1 — 다익스트라</strong></summary>

<br>

### 학습 목표

- 음수 가중치가 없는 그래프에서 다익스트라를 적용할 수 있다.
- 인접 리스트로 방향 그래프와 무방향 그래프를 표현할 수 있다.
- 거리 배열과 우선순위 큐를 이용해 최단 거리를 갱신할 수 있다.
- 오래된 큐 항목을 건너뛰는 이유를 설명할 수 있다.
- 도달 불가능한 정점을 처리할 수 있다.

### 문제

| 문제 | 플랫폼 | 난이도 | 링크 |
|---|---|---|---|
| Dijkstra Algorithm | GeeksforGeeks | Medium | [문제 풀기](https://www.geeksforgeeks.org/problems/implementing-dijkstra-set-1-adjacency-matrix/1) |
| 743. Network Delay Time | LeetCode | Medium | [문제 풀기](https://leetcode.com/problems/network-delay-time/) |
| 배달 | 프로그래머스 | Lv. 2 | [문제 풀기](https://school.programmers.co.kr/learn/courses/30/lessons/12978) |

</details>

<details>
<summary><strong>과제 2 — 서로소 집합</strong></summary>

<br>

### 학습 목표

- `find`와 `union`으로 원소의 연결 관계를 관리할 수 있다.
- 경로 압축과 size 또는 rank 기반 합치기를 구현할 수 있다.
- 대표 원소를 비교해 두 원소의 연결 여부를 확인할 수 있다.
- 연결된 집합의 개수를 구할 수 있다.
- 무방향 그래프에서 Union-Find로 사이클을 판별할 수 있다.

### 문제

| 문제 | 플랫폼 | 난이도 | 링크 |
|---|---|---|---|
| 1971. Find if Path Exists in Graph | LeetCode | Easy | [문제 풀기](https://leetcode.com/problems/find-if-path-exists-in-graph/) |
| 네트워크 | 프로그래머스 | Lv. 3 | [문제 풀기](https://school.programmers.co.kr/learn/courses/30/lessons/43162) |
| 684. Redundant Connection | LeetCode | Medium | [문제 풀기](https://leetcode.com/problems/redundant-connection/) |


</details>

<details>
<summary><strong>과제 3 — 동적 계획법</strong></summary>

<br>

### 학습 목표

- 반복되는 계산을 찾아 DP 상태로 정의할 수 있다.
- 작은 입력을 분석해 점화식과 초기값을 도출할 수 있다.
- 메모이제이션을 사용하는 탑다운과 바텀업의 차이를 설명할 수 있다.
- 1차원 DP로 경우의 수, 최소 비용, 최대 이익을 구할 수 있다.

### 문제

| 문제 | 플랫폼 | 난이도 | 링크 |
|---|---|---|---|
| 70. Climbing Stairs | LeetCode | Easy | [문제 풀기](https://leetcode.com/problems/climbing-stairs/) |
| 746. Min Cost Climbing Stairs | LeetCode | Easy | [문제 풀기](https://leetcode.com/problems/min-cost-climbing-stairs/) |
| 198. House Robber | LeetCode | Medium | [문제 풀기](https://leetcode.com/problems/house-robber/) |

</details>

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