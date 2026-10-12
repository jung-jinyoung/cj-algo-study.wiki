## 주차 목표

- 그래프와 트리의 연결 관계를 자료구조로 표현할 수 있다.
- 문제 조건에 따라 DFS와 BFS를 구분해 사용할 수 있다.
- 재귀의 종료 조건과 상태 복구 시점을 결정할 수 있다.
- 우선순위 큐와 최소·최대 힙의 동작 원리를 이해하고, 문제 조건에 따라 활용할 수 있다.

## 학습 범위

### 재귀와 깊이 우선 탐색

- 재귀 호출과 종료 조건
- DFS
- 백트래킹
- 순열과 조합

### 너비 우선 탐색

- BFS
- 최단 이동 횟수
- 단계별 탐색
- 격자 탐색
- 연결 요소

### 그래프와 트리

- 인접 리스트와 인접 행렬
- 방문 배열
- 방향·무방향 그래프
- 트리 순회
- 부모와 깊이

### 우선순위 큐

- 최소 힙
- 최대 힙
- 우선순위 기준 설정
- Java `PriorityQueue`
- Python `heapq`

## 과제

> 과제 PR 마감: 금요일 12:59

<details>
<summary><strong>과제 1 — DFS·백트래킹</strong></summary>

<br>

| 구분 | 문제 | 플랫폼 | 난이도 | 링크 |
|---|---|---|---|---|
| 필수 | 타겟 넘버 | 프로그래머스 | Level 2 | [문제 풀기](https://school.programmers.co.kr/learn/courses/30/lessons/43165) |
| 필수 | 78. Subsets | LeetCode | Medium | [문제 풀기](https://leetcode.com/problems/subsets/) |
| 도전 | 46. Permutations | LeetCode | Medium | [문제 풀기](https://leetcode.com/problems/permutations/) |

**학습 목표**
- 재귀 함수의 호출 구조와 종료 조건을 이해하고 설명할 수 있다.
- DFS를 활용하여 가능한 경우를 탐색하고 구현할 수 있다.
- 백트래킹에서 상태 변경과 복구가 필요한 이유를 설명하고 구현할 수 있다.
- 순열과 부분집합을 생성하는 과정에서 탐색 조건과 방문 상태를 관리할 수 있다.

</details>

<details>
<summary><strong>과제 2 — BFS·격자 탐색</strong></summary>

<br>


| 구분 | 문제 | 플랫폼 | 난이도 | 링크 |
|---|---|---|---|---|
| 필수 | 733. Flood Fill | LeetCode | Easy | [문제 풀기](https://leetcode.com/problems/flood-fill/) |
| 필수 | 게임 맵 최단거리 | 프로그래머스 | Level 2 | [문제 풀기](https://school.programmers.co.kr/learn/courses/30/lessons/1844) |
| 도전 | 994. Rotting Oranges | LeetCode | Medium | [문제 풀기](https://leetcode.com/problems/rotting-oranges/) |


**학습 목표**
- BFS의 탐색 순서와 큐를 사용하는 이유를 이해하고 설명할 수 있다.
- 2차원 격자에서 이동 조건과 방문 처리를 구현할 수 있다.
- BFS를 활용하여 최단 이동 횟수를 계산하고 그 원리를 설명할 수 있다.
- 여러 시작점에서 동시에 탐색하는 BFS를 구현할 수 있다.

</details>

<details>
<summary><strong>과제 3 — 트리·우선순위 큐</strong></summary>

<br>

| 구분 | 문제 | 플랫폼 | 난이도 | 링크 |
|---|---|---|---|---|
| 필수 | 144. Binary Tree Preorder Traversal | LeetCode | Easy | [문제 풀기](https://leetcode.com/problems/binary-tree-preorder-traversal/) |
| 필수 | 104. Maximum Depth of Binary Tree | LeetCode | Easy | [문제 풀기](https://leetcode.com/problems/maximum-depth-of-binary-tree/) |
| 도전 | 1046. Last Stone Weight | LeetCode | Easy | [문제 풀기](https://leetcode.com/problems/last-stone-weight/) |

**학습 목표**
- 트리의 계층 구조와 노드 간의 관계를 이해하고 설명할 수 있다.
- 재귀를 활용하여 트리를 순회하고 최대 깊이를 계산할 수 있다.
- 최소 힙과 최대 힙의 동작 원리 및 차이를 설명할 수 있다.
- 우선순위 큐를 활용하여 우선순위가 높은 데이터를 효율적으로 처리할 수 있다.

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