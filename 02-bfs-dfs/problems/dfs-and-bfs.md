# DFS와 BFS 프로그램 (백준 1260 DFS와 BFS)

- **출처**: Do it! 알고리즘 코딩테스트 with 파이썬 — BFS / 백준 1260
- **유형**: DFS + BFS 방문 순서 출력
- **푼 날짜**: 2026-12-01
- **결과**: 오답 (논리는 맞지만 재귀 한도 초과 — [연결 요소](connected-components.md)와 같은 실수)

## 문제 요약
노드 N개(≤ 1,000), 간선 M개(≤ 10,000)인 방향 없는 그래프에서 시작 노드 V부터 **DFS로 방문한 순서**와 **BFS로 방문한 순서**를 각각 한 줄씩 출력한다. 갈 수 있는 노드가 여럿이면 **번호가 작은 것부터** 방문한다.

## 떠올렸어야 할 단서
- "번호가 작은 것부터" → 인접 리스트를 **정렬**
- DFS는 재귀(또는 스택), BFS는 **큐(deque)**
- N이 1,000 → 일렬 그래프면 DFS 재귀 깊이 1,000 → `sys.setrecursionlimit` 필요

## 내 풀이

```python
from collections import deque
n, m, start = map(int, input().split())
a = [[] for _ in range(n + 1)]

for i in range(m):
    s, e = map(int, input().split())
    a[s].append(e)
    a[e].append(s)

for i in range(n+1):
    a[i].sort()
    
def dfs(v):
    print(v, end=' ')
    visited[v] = True
    for i in a[v]:
        if not visited[i]:
            dfs(i)

visited = [False] * (n + 1)

dfs(start)

def bfs(v):
    queue = deque()
    queue.append(v)
    visited[v] = True
    while queue:
        node = queue.popleft()
        print(node, end=' ')
        for i in a[node]:
            if not visited[i]:
                visited[i] = True
                queue.append(i)

print()
visited = [False] * (n + 1)
bfs(start)
```

- 시간복잡도: O(N + M log M) (정렬 포함)
- 평가
  - **논리는 정확하다.** 예제 3개와 중복 간선·자기 자신 간선을 섞은 무작위 2,000개에서 DFS·BFS 순서 모두 정답.
  - 이웃 정렬, DFS·BFS 사이에 `visited`를 **새로 만든 것**, BFS에서 **큐에 넣을 때** 방문 표시한 것 모두 정확하다.
  - **문제**: 1-2-3-…-1000 일렬 그래프에서 `RecursionError`. [연결 요소](connected-components.md)에서 기록한 것과 같은 실수 → 재귀 DFS에는 `sys.setrecursionlimit(10**6)`.

## 정답 풀이 (책 풀이 방식)

내 풀이 맨 위에 세 줄만 추가.

```python
import sys
sys.setrecursionlimit(10**6)
input = sys.stdin.readline
from collections import deque

n, m, start = map(int, input().split())
a = [[] for _ in range(n + 1)]
for _ in range(m):
    s, e = map(int, input().split())
    a[s].append(e)
    a[e].append(s)

for i in range(n + 1):
    a[i].sort()                     # 번호 작은 이웃부터 방문하도록

def dfs(v):
    print(v, end=' ')
    visited[v] = True               # 들어오자마자 표시
    for i in a[v]:
        if not visited[i]:
            dfs(i)                  # 한 이웃으로 끝까지 깊게

def bfs(v):
    queue = deque([v])
    visited[v] = True
    while queue:
        node = queue.popleft()      # 먼저 들어온 것부터
        print(node, end=' ')
        for i in a[node]:
            if not visited[i]:
                visited[i] = True   # 넣을 때 표시
                queue.append(i)

visited = [False] * (n + 1)
dfs(start)
print()
visited = [False] * (n + 1)         # BFS 전에 방문 기록 초기화
bfs(start)
```

## 해설

### DFS와 BFS의 차이: "깊게 먼저" vs "넓게 먼저"
예제 1 (`1-2, 1-3, 1-4, 2-4, 3-4`, 시작 1):

```
  1
 /|\
2 3 4     (2-4, 3-4도 연결)
```

**DFS** (실제 실행 기록) → `1 2 4 3`
```
DFS(1)
  DFS(2)          ← 1의 첫 이웃 2로 바로 들어감
    DFS(4)        ← 2의 이웃 중 안 간 4로 또 들어감
      DFS(3)      ← 4의 이웃 중 안 간 3
  3, 4 이미 방문  ← 1로 돌아왔을 땐 다 가 봄
```
- 갈 수 있는 데까지 **한 방향으로 끝까지** 가고, 막히면 돌아와서 다음 갈래.

**BFS** → `1 2 3 4`
```
1 꺼냄 → 2, 3, 4를 큐에 넣음   큐 [2, 3, 4]
2 꺼냄 → 새로 넣을 것 없음      큐 [3, 4]
3 꺼냄                           큐 [4]
4 꺼냄                           큐 []
```
- 시작점에서 **한 칸 거리인 노드를 전부** 먼저, 그다음 두 칸 거리…

| | DFS | BFS |
|---|---|---|
| 도구 | 재귀 (= 스택) | 큐 (`deque`) |
| 순서 | 한 갈래를 끝까지 | 가까운 것부터 층층이 |
| 방문 표시 | 함수에 **들어올 때** | 큐에 **넣을 때** |
| 주로 쓰는 곳 | 연결 요소, 경로·백트래킹 | 최단 거리 ([미로 탈출](maze-escape.md)) |

### 정렬이 필요한 이유
- 간선이 입력된 순서대로 이웃이 쌓인다. 정렬하지 않으면 "번호가 작은 것부터" 조건을 못 지킨다.
- DFS와 BFS 모두 같은 인접 리스트를 쓰므로 **한 번만** 정렬하면 된다.

### `visited`를 두 번 만드는 이유
- DFS가 끝나면 갈 수 있는 노드가 전부 `True`다. 그대로 BFS를 돌리면 시작 노드 말고는 아무 데도 안 간다.
- 그래서 BFS 전에 `visited = [False] * (n + 1)`로 **새로** 만든다.

### BFS에서 "넣을 때" 표시하는 이유
- 꺼낼 때 표시하면, 아직 꺼내지 않은 노드를 다른 노드가 또 큐에 넣어 **같은 노드가 여러 번** 들어간다 → 출력 중복, 시간 낭비.
- 넣는 순간 표시해 두면 큐 안에 같은 노드는 한 번만 들어간다. ([02 README](../README.md) "자주 하는 실수"의 첫 줄)

## 검증
- 예제 1 → `1 2 4 3` / `1 2 3 4`, 예제 2 → `3 1 2 5 4` / `3 1 4 2 5`, 예제 3 → `1000 999` / `1000 999`
- 노드 1 ~ 12, 중복·자기 자신 간선 포함 무작위 2,000개에서 스택 DFS·큐 BFS 기준 결과와 일치
- 일렬 1,000개: 내 풀이 `RecursionError`, 정답 풀이 정상 (DFS·BFS 각 1,000개 출력)

## 배운 점
- DFS = 깊게 먼저(재귀/스택), BFS = 넓게 먼저(큐). 방문 표시는 DFS는 들어올 때, BFS는 **넣을 때**.
- "번호 작은 것부터" → 인접 리스트 정렬.
- 두 탐색을 연달아 하면 `visited`를 **다시** 만든다.
- 재귀 DFS에는 **항상** `sys.setrecursionlimit(10**6)` (두 번째로 같은 실수).
