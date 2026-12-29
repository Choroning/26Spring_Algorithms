# 5주차 실습 — 그리디 알고리즘

[레포지토리 안내](../../README.ko.md) | [English](Concepts_Lab.md) | [한국어](Concepts_Lab.ko.md)

> **최종 수정일:** 2026-12-29

> **학습 목표:**
> 1. 그리디 알고리즘의 성공 및 실패 조건을 실험적으로 검증할 수 있다
> 2. 그리디 가치/무게 비율 전략을 사용하여 분할 가능 배낭 문제를 구현할 수 있다
> 3. 허프만 코딩 트리를 구축하고 압축 효율을 분석할 수 있다
> 4. 그리디 전략을 실제 스케줄링 문제에 적용할 수 있다

---

## 목차

- [1. 개요](#1-개요)
  - [1.1 실습 목표](#11-실습-목표)
  - [1.2 실습 구성](#12-실습-구성)
  - [1.3 실행 환경](#13-실행-환경)
- [2. Type A: 알고리즘 구현](#2-type-a-알고리즘-구현)
  - [2.1 A-1: 동전 거스름돈](#21-a-1-동전-거스름돈)
    - [2.1.1 문제](#211-문제)
    - [2.1.2 그리디 코드](#212-그리디-코드)
    - [2.1.3 DP 비교](#213-dp-비교)
    - [2.1.4 확장 테스트 케이스](#214-확장-테스트-케이스)
  - [2.2 A-2: 분할 가능 배낭 문제](#22-a-2-분할-가능-배낭-문제)
    - [2.2.1 문제](#221-문제)
    - [2.2.2 풀이](#222-풀이)
    - [2.2.3 확장 예제](#223-확장-예제)
    - [2.2.4 분할 가능 vs 0-1 배낭 문제](#224-분할-가능-vs-0-1-배낭-문제)
  - [2.3 A-3: 허프만 코딩](#23-a-3-허프만-코딩)
    - [2.3.1 문제](#231-문제)
    - [2.3.2 허프만 트리](#232-허프만-트리)
    - [2.3.3 핵심 코드](#233-핵심-코드)
    - [2.3.4 인코딩과 디코딩](#234-인코딩과-디코딩)
    - [2.3.5 압축 결과](#235-압축-결과)
- [3. Type B: 웹 코드 분석](#3-type-b-웹-코드-분석)
  - [3.1 B-1: 회의실 예약 시스템](#31-b-1-회의실-예약-시스템)
    - [3.1.1 문제](#311-문제)
    - [3.1.2 풀이](#312-풀이)
    - [3.1.3 그리디 코드](#313-그리디-코드)
    - [3.1.4 완전 탐색 비교](#314-완전-탐색-비교)
- [4. 그리디가 작동하는 조건](#4-그리디가-작동하는-조건)
- [요약](#요약)
- [점검 문제](#점검-문제)

---

<br>

## 1. 개요

### 1.1 실습 목표

- 동전 거스름돈 문제를 통해 그리디 접근법이 **성공** 하는 경우와 **실패** 하는 경우를 관찰한다.
- **분할 가능 배낭 문제**를 구현하고 물건을 쪼갤 수 있을 때 그리디가 최적인 이유를 이해한다.
- **허프만 코딩** 트리를 구축하고 압축 효율을 측정한다.
- 회의실 스케줄링 문제에 **활동 선택** (종료 시각 기준 그리디)을 적용한다.

### 1.2 실습 구성

| 섹션 | 주제 |
|:-----|:-----|
| **A-1** | 동전 거스름돈 (그리디 성공/실패) |
| **A-2** | 분할 가능 배낭 문제 |
| **A-3** | 허프만 코딩 |
| **B-1** | 회의실 예약 시스템 |

*표 1. 실습 섹션별 주제*

### 1.3 실행 환경

Type A의 코드는 표준 라이브러리만 사용하므로 외부 패키지가 필요 없고, B-1에만 Flask가 필요하다.

---

<br>

## 2. Type A: 알고리즘 구현

### 2.1 A-1: 동전 거스름돈

그리디 접근법이 최적 DP 해와 비교하여 언제 성공하고 언제 실패하는지 관찰한다.

#### 2.1.1 문제

**목표**: 같은 그리디 규칙을 두 동전 집합에 적용하고 그 결과를 최적해와 비교한다.

**사례 1: 그리디 성공**

```text
Coins: [500, 100, 50, 10]    Amount: 1260

Greedy strategy: always pick the largest coin possible
  500 -> 500 -> 100 -> 100 -> 50 -> 10
  = 6 coins  (this IS optimal)
```

**사례 2: 그리디 실패**

```text
Coins: [1, 3, 4]    Amount: 6

Greedy: pick largest first
  4 -> 1 -> 1 = 3 coins

Optimal (DP):
  3 -> 3     = 2 coins  <-- fewer coins!
```

**그리디가 실패하는 이유.** 이 동전 집합은 약수 관계를 이루지 않으며(4는 3의 배수가 아니다), 지역적으로 최선인 동전 4를 고르면 3 + 3이라는 전역적으로 더 나은 조합이 차단된다.

#### 2.1.2 그리디 코드

```python
def coin_change_greedy(amount, coins):
    """
    Calculate change using the greedy approach.

    Algorithm: Use the largest coin as much as possible first
    Time complexity: O(k * amount/min_coin) (k = number of coin types)
    Space complexity: O(amount/min_coin) (result list)
    """
    # Sort coins in descending order (key to greedy selection)
    coins_sorted = sorted(coins, reverse=True)
    result = []
    remaining = amount
    # For each coin, use it as many times as possible
    for coin in coins_sorted:
        while remaining >= coin:
            result.append(coin)
            remaining -= coin
    # Success if remaining is 0, failure otherwise
    return result if remaining == 0 else None
```

#### 2.1.3 DP 비교

```python
def coin_change_dp(amount, coins):
    """
    Calculate minimum number of coins using DP (always guarantees optimal solution).

    Algorithm: dp[i] = minimum number of coins to make amount i
    Recurrence: dp[i] = min(dp[i - c] + 1) (for all coins c)
    Time complexity: O(k * amount)
    Space complexity: O(amount)
    """
    # dp[i]: minimum number of coins to make amount i (initial value: infinity)
    dp = [float('inf')] * (amount + 1)
    dp[0] = 0  # Base case: amount 0 requires 0 coins
    parent = [-1] * (amount + 1)  # For backtracking: last coin used at each amount
    # Try all coins for every amount
    for i in range(1, amount + 1):
        for c in coins:
            # If coin c can be used and results in fewer coins
            if c <= i and dp[i - c] + 1 < dp[i]:
                dp[i] = dp[i - c] + 1
                parent[i] = c  # Record the coin used for backtracking
    # If the amount cannot be made
    if dp[amount] == float('inf'):
        return None
    # Backtrack: recover the coins used by following the parent array
    result = []
    cur = amount
    while cur > 0:
        result.append(parent[cur])
        cur -= parent[cur]
    return result
```

**핵심 요점:**

| 동전 집합 | 그리디 | DP | 동일 여부 |
|:----------|:-------|:---|:------|
| [500, 100, 50, 10] | 최적 | 최적 | 예 |
| [1, 3, 4] | 3개 동전 | **2개 동전** | **아니오** |

*표 2. 동전 집합별 그리디와 DP의 결과 비교*

그리디는 동전이 **약수 성질**(각 동전이 다음으로 큰 동전을 나누어 떨어뜨림)을 가지면 항상 최적이다. 이 성질은 충분 조건이며, 2.1.4절의 미국 동전처럼 이 성질이 없어도 그리디가 최적인 동전 집합이 있다.

#### 2.1.4 확장 테스트 케이스

`a1_coin_change_greedy.py` 파일은 여러 동전 집합에 대한 상세 비교를 제공한다:

**성공 사례** (그리디 = 최적):

| 레이블 | 동전 | 금액 | 그리디 | 최적 |
|:-------|:-----|:-----|:-------|:-----|
| 한국 표준 | [500, 100, 50, 10] | 770 | 최적 | 최적 |
| 미국 표준 | [25, 10, 5, 1] | 63 | 최적 | 최적 |

*표 3. 그리디가 최적인 동전 집합*

**실패 사례** (그리디 > 최적):

| 레이블 | 동전 | 금액 | 그리디 | 최적 |
|:-------|:-----|:-----|:-------|:-----|
| 실패 1 | [7, 5, 1] | 10 | 7+1+1+1 = **4개** | 5+5 = **2개** |
| 실패 2 | [6, 4, 1] | 8 | 6+1+1 = **3개** | 4+4 = **2개** |
| 실패 3 | [12, 9, 1] | 18 | 12+1x6 = **7개** | 9+9 = **2개** |

*표 4. 그리디가 최적이 아닌 동전 집합*

**그리디가 최적인 경우:**
- 각 동전이 작은 동전의 배수이면(예: 500, 100, 50, 10) 그리디가 최적이다.
- 이 경우 그리디 선택 성질이 성립한다.

**그리디가 실패하는 경우:**
- 동전 사이에 약수 관계가 성립하지 않으면 그리디가 실패할 수 있다. 다만 미국 표준 [25, 10, 5, 1]처럼 약수 관계가 없어도 그리디가 최적인 경우도 있다.
- 이 경우 DP를 사용해야 최적해를 보장할 수 있다.
- 시간 복잡도는 그리디가 O(k)(각 동전의 개수를 나눗셈으로 구하는 경우), DP가 O(k * amount)이다(k는 동전 종류 수).

---

<br>

### 2.2 A-2: 분할 가능 배낭 문제

#### 2.2.1 문제

**문제**: 무게와 가치가 주어진 물건들을 제한된 용량의 배낭에 넣어 총 가치를 최대화하라. 물건을 **쪼갤 수 있다**.

```text
Knapsack capacity: 50kg

Item    Weight   Value   Value/kg
----------------------------------
A        10kg      60      6.0
B        20kg     100      5.0
C        30kg     120      4.0
```

**그리디 전략**: 무게 대비 가치 비율(내림차순)로 정렬한 후 그리디하게 채운다.

```text
Step 1: Take all of A  (10 kg, value 60)   remaining: 40 kg
Step 2: Take all of B  (20 kg, value 100)  remaining: 20 kg
Step 3: Take 2/3 of C  (20 kg, value 80)   remaining: 0 kg
                                   Total value: 240
```

#### 2.2.2 풀이

```python
def fractional_knapsack(capacity, items):
    """
    Solve the fractional knapsack problem using a greedy approach.

    Args:
        capacity: Maximum weight of the knapsack
        items: [(name, weight, value), ...] list

    Returns:
        (maximum value, list of selected items)
        Selected items: [(name, weight added, value added, ratio, was_split), ...]
    """
    # Sort by value/weight ratio in descending order
    sorted_items = sorted(items, key=lambda x: x[2] / x[1], reverse=True)
    total_value = 0.0
    remaining_capacity = capacity
    selected = []

    for name, weight, value in sorted_items:
        if remaining_capacity <= 0:
            break

        ratio = value / weight

        if weight <= remaining_capacity:
            # Can fit the entire item
            selected.append((name, weight, value, ratio, False))
            total_value += value
            remaining_capacity -= weight
        else:
            # Split the item
            fraction = remaining_capacity / weight
            partial_value = value * fraction
            selected.append((name, remaining_capacity, partial_value, ratio, True))
            total_value += partial_value
            remaining_capacity = 0

    return total_value, selected
```

#### 2.2.3 확장 예제

용량 40kg인 5개 물건 배낭에 같은 알고리즘을 적용하면 다음과 같다.

```text
Knapsack capacity: 40 kg

Name       Weight   Value    Ratio
------------------------------------
Jewels      5.0kg     300    60.0/kg
Gold       10.0kg     600    60.0/kg
Silver     20.0kg     500    25.0/kg
Ceramics   15.0kg     200    13.3/kg
Copper     30.0kg     400    13.3/kg
```

그리디 선택 과정:
1. Jewels: 전부 담기 5.0 kg (가치 300, 남은 35.0kg)
2. Gold: 전부 담기 10.0 kg (가치 600, 남은 25.0kg)
3. Silver: 전부 담기 20.0 kg (가치 500, 남은 5.0kg)
4. Ceramics: 33.3% (5.0 kg) 담기 (가치 67, 남은 0.0kg). 이 물건은 **분할**된다.

**최대 가치: 1467**

#### 2.2.4 분할 가능 vs 0-1 배낭 문제

비교를 위해 0-1 배낭 문제를 완전 탐색으로 푸는 코드는 다음과 같다.

```python
def knapsack_01_bruteforce(capacity, items):
    """
    Solve the 0-1 knapsack problem using brute force (for comparison).
    Time complexity: O(2^n * n) -- checks all subsets
    """
    n = len(items)
    best_value = 0
    best_selection = []

    for mask in range(1 << n):
        total_weight = 0
        total_value = 0
        selection = []
        for i in range(n):
            if mask & (1 << i):
                name, weight, value = items[i]
                total_weight += weight
                total_value += value
                selection.append(i)
        if total_weight <= capacity and total_value > best_value:
            best_value = total_value
            best_selection = selection

    return best_value, best_selection
```

```text
     Fractional             0-1 Knapsack
    (can split)           (all or nothing)
+-----------------+     +-----------------+
| Greedy works!   |     | Greedy FAILS    |
| O(n log n)      |     | Need DP: O(nW)  |
+-----------------+     +-----------------+
         value: 240              value: 220

Why the difference?
  Fractional: "How much to take?" -> continuous choice
         0-1: "Take or skip?"     -> discrete choice
```

*그림 1. 분할 가능 배낭과 0-1 배낭의 비교*

**핵심 통찰**: 분할 가능 배낭은 항상 0-1 배낭 이상의 가치를 달성할 수 있다.

**분할 가능 배낭에서 그리디가 최적인 이유:**

- 단위 무게당 가치가 가장 높은 물건을 우선 선택하면 남은 용량에 대해서도 최적 선택이 유지된다.
- 물건을 쪼갤 수 있으므로 각 물건의 포함 여부가 아니라 포함할 양을 정하는 문제가 된다.
- **시간 복잡도**: O(n log n)이며 정렬이 지배적이다.

---

<br>

### 2.3 A-3: 허프만 코딩

#### 2.3.1 문제

**문제**: 문자 빈도가 주어졌을 때, 최적의 이진 접두사 코드(prefix code)를 구축하라.

```text
Text: "abracadabra"

Character frequencies:
  'a': 5    'b': 2    'r': 2    'c': 1    'd': 1
```

**그리디 전략**: 가장 낮은 빈도의 두 노드를 반복적으로 병합한다.

```text
Step 1: Merge 'c'(1) + 'd'(1) = [2]
Step 2: Merge 'b'(2) + 'r'(2) = [4]
Step 3: Merge [2]   + [4]     = [6]
Step 4: Merge 'a'(5) + [6]    = [11]
```

**핵심 성질**: 접두사 코드이다. 어떤 코드워드도 다른 코드워드의 접두사가 아니므로, 구분자 없이도 디코딩이 명확하다.

#### 2.3.2 허프만 트리

```mermaid
graph TD
    r["[11]"] -->|"0"| a["'a'(5)"]
    r -->|"1"| n6["[6]"]
    n6 -->|"0"| n2["[2]"]
    n6 -->|"1"| n4["[4]"]
    n2 -->|"0"| c["'c'(1)"]
    n2 -->|"1"| d["'d'(1)"]
    n4 -->|"0"| b["'b'(2)"]
    n4 -->|"1"| rr["'r'(2)"]
```

*그림 2. "abracadabra"의 허프만 트리*

**결과 코드:**

| 문자 | 빈도 | 코드 | 비트 |
|:-----|:-----|:-----|:-----|
| a | 5 | `0` | 1 |
| b | 2 | `110` | 3 |
| r | 2 | `111` | 3 |
| c | 1 | `100` | 3 |
| d | 1 | `101` | 3 |

*표 5. 허프만 트리에서 얻은 문자별 코드*

빈도가 높은 문자는 짧은 코드를, 빈도가 낮은 문자는 긴 코드를 받는다.

#### 2.3.3 핵심 코드

```python
import heapq
from collections import Counter

class HuffmanNode:
    # A node in the Huffman tree.
    def __init__(self, char=None, freq=0, left=None, right=None):
        self.char, self.freq = char, freq
        self.left, self.right = left, right
    def __lt__(self, other):
        return self.freq < other.freq
    def is_leaf(self):
        return self.left is None and self.right is None

def build_frequency_table(text):
    # Calculate the character frequency of the text
    return dict(Counter(text).most_common())

def build_huffman_tree(freq_table):
    # Build a Huffman tree from the frequency table.
    # Greedy choice: Merge the two nodes with the lowest frequency at each step.
    heap = []
    for char, freq in freq_table.items():
        heapq.heappush(heap, HuffmanNode(char=char, freq=freq))

    # Handle case with only one unique character
    if len(heap) == 1:
        node = heapq.heappop(heap)
        return HuffmanNode(freq=node.freq, left=node)

    # Merge the two smallest nodes until only one remains
    while len(heap) > 1:
        left = heapq.heappop(heap)       # lowest freq
        right = heapq.heappop(heap)      # 2nd lowest
        merged = HuffmanNode(
            freq=left.freq + right.freq,
            left=left, right=right)
        heapq.heappush(heap, merged)

    return heapq.heappop(heap)

def generate_codes(root, prefix="", codes=None):
    # Traverse the Huffman tree to generate the code for each character.
    # Left edge = '0', Right edge = '1'
    if codes is None:
        codes = {}
    if root is None:
        return codes
    if root.is_leaf():
        codes[root.char] = prefix if prefix else "0"
        return codes
    generate_codes(root.left, prefix + "0", codes)
    generate_codes(root.right, prefix + "1", codes)
    return codes
```

#### 2.3.4 인코딩과 디코딩

허프만 코드로 텍스트를 인코딩하고 디코딩하는 함수는 다음과 같다.

```python
def encode(text, codes):
    # Encode the text using Huffman codes.
    return "".join(codes[char] for char in text)

def decode(encoded_text, root):
    # Decode an encoded bit string using the Huffman tree.
    decoded = []
    current = root
    for bit in encoded_text:
        if bit == "0":
            current = current.left
        else:
            current = current.right
        if current.is_leaf():
            decoded.append(current.char)
            current = root
    return "".join(decoded)
```

**인코딩 예제:**

```text
Text:    "abracadabra"
Encoded: "01101110100010101101110"    (23 bits)
Decoded: "abracadabra"                (matches original: PASS)
```

**접두사 코드 검증**: 허프만 코드는 어떤 코드도 다른 코드의 접두사가 아니며, 이 성질이 구분자 없이도 명확한 디코딩을 보장한다.

#### 2.3.5 압축 결과

```text
Text: "abracadabra" (11 chars)

                           Bits     Bits/char
----------------------------------------------
ASCII (8-bit):              88       8.000
Fixed-length (3b):          33       3.000
Huffman:                    23       2.091
Theoretical lower bound:    22.4     2.040
```

**다른 텍스트에 적용한 결과:**

| 텍스트 | 허프만 비트/문자 | 엔트로피 | ASCII 대비 절감률 |
|:-------|:----------------|:---------|:------------------|
| "abracadabra" | 2.091 | 2.040 | 73.9% |
| "the quick brown fox..." | 4.023 | 3.944 | 49.7% |
| "aaaaaaaabbbbccdd" | 1.750 | 1.750 | 78.1% |

*표 6. 텍스트별 허프만 압축 결과*

**허프만이 그리디인 이유**

- 각 단계에서 **가장 빈도가 낮은 두 노드**를 병합한다.
- 이 지역적 최적 선택이 전역적으로 최적인 접두사 코드를 만든다.
- 모든 접두사 코드 중 최적임이 증명되어 있다.

**시간 복잡도**: O(n log n)이다. n은 고유 문자 수이며, 각 힙 연산이 O(log n)이고 병합이 n-1번 수행된다.

---

<br>

## 3. Type B: 웹 코드 분석

### 3.1 B-1: 회의실 예약 시스템

#### 3.1.1 문제

먼저 `pip install flask`로 의존성을 설치한 뒤 Flask 앱을 실행하고 `http://localhost:5000`에 접속한다.

**문제**: 시작/종료 시각이 있는 회의 요청 목록이 주어졌을 때, 스케줄링할 수 있는 **겹치지 않는 최대 회의 수**를 찾아라.

```text
Meeting requests:
  A: [1, 4)    B: [3, 5)    C: [0, 6)
  D: [5, 7)    E: [3, 9)    F: [5, 9)
  G: [6, 8)    H: [8, 11)   I: [8, 12)

Timeline:
  A: |===|
  B:   |==|
  C:|======|
  D:     |==|
  E:   |======|
  F:     |====|
  G:      |==|
  H:        |===|
  I:        |====|
```

*그림 3. 회의 요청 A~I의 시간 구간*

어떤 회의를 선택해야 수를 최대화할 수 있는가?

#### 3.1.2 풀이

**그리디 전략**: **종료 시각**으로 정렬한 후, 겹치지 않는 활동을 그리디하게 선택한다.

```text
Sorted by end time:
  A: [1,4)  B: [3,5)  C: [0,6)  D: [5,7)  G: [6,8)
  E: [3,9)  F: [5,9)  H: [8,11)  I: [8,12)

Selection process:
  Pick A [1,4)    last_end = 4
  Skip B [3,5)    3 < 4, overlaps
  Skip C [0,6)    0 < 4, overlaps
  Pick D [5,7)    5 >= 4, OK!  last_end = 7
  Skip G [6,8)    6 < 7, overlaps
  Skip E [3,9)    3 < 7, overlaps
  Skip F [5,9)    5 < 7, overlaps
  Pick H [8,11)   8 >= 7, OK!  last_end = 11
  Skip I [8,12)   8 < 11, overlaps

Result: {A, D, H} = 3 meetings
```

#### 3.1.3 그리디 코드

```python
def greedy_schedule(meetings):
    """
    Select the maximum number of meetings using greedy.

    Activity Selection: Sort by end time in ascending order,
    then select meetings that do not overlap with the previously selected one.

    Time complexity: O(n log n) -- sorting dominates

    Args:
        meetings: [{"id": int, "name": str, "start": float, "end": float}, ...]

    Returns:
        List of selected meeting ids
    """
    sorted_meetings = sorted(meetings, key=lambda m: m["end"])
    selected = []
    last_end = -1

    for meeting in sorted_meetings:
        if meeting["start"] >= last_end:
            selected.append(meeting["id"])
            last_end = meeting["end"]

    return selected
```

**종료 시각 기준 정렬이 작동하는 이유:**

- **가장 일찍 끝나는** 회의를 선택하면 이후 회의를 위한 여유가 가장 많이 남는다.
- 이 그리디 선택이 최적해로 이어진다는 것은 증명되어 있다.
- **시간 복잡도**: 정렬에 O(n log n)이 든다.

#### 3.1.4 완전 탐색 비교

웹 앱에서는 비교를 위한 완전 탐색 알고리즘도 제공한다 (N <= 20으로 제한):

```python
def bruteforce_schedule(meetings):
    """
    Select the maximum number of meetings using brute force.
    Checks all subsets to find the maximum number of non-overlapping meetings.
    Time complexity: O(2^n * n) -- checks all subsets
    """
    n = len(meetings)
    if n > 20:
        return None  # Prevent timeout

    def is_compatible(subset):
        sorted_sub = sorted(subset, key=lambda m: m["start"])
        for i in range(1, len(sorted_sub)):
            if sorted_sub[i]["start"] < sorted_sub[i - 1]["end"]:
                return False
        return True

    best_selection = []
    for size in range(n, 0, -1):
        for combo in combinations(meetings, size):
            if is_compatible(combo):
                return [m["id"] for m in combo]

    return best_selection
```

**웹 UI 기능:**

- 샘플 회의 데이터 로드 (8, 12, 15개 회의)
- 이름, 시작 시각, 종료 시각으로 사용자 정의 회의 추가
- 선택된 회의(초록)와 거부된 회의(빨강)를 보여주는 시각적 타임라인
- 그리디, 완전 탐색, 또는 두 알고리즘을 나란히 실행
- 그리디가 항상 최적 완전 탐색 결과와 일치하는지 확인

---

<br>

## 4. 그리디가 작동하는 조건

그리디가 최적해를 보장하려면 다음 두 조건이 성립해야 한다.

1. **그리디 선택 성질:** 지역적 최적 선택이 전역적 최적해의 일부이다.
2. **최적 부분 구조:** 그리디 선택을 한 후, 남은 부분 문제도 최적으로 풀 수 있다.

---

<br>

## 요약

| 개념 | 핵심 요약 |
|:-----|:-----|
| 동전 거스름돈 | 그리디는 표준 화폐 단위에서는 최적해를 주지만 임의의 동전 집합에서는 실패할 수 있다. |
| 분할 가능 배낭 | 물건을 쪼갤 수 있으면 가치/무게 비율 기준 그리디가 최적이다. |
| 허프만 코딩 | 빈도가 가장 낮은 두 노드를 그리디하게 병합하면 최적의 접두사 코드를 얻는다. |
| 활동 선택 | 종료 시각으로 정렬하고 겹치지 않는 활동을 그리디하게 선택하면 겹치지 않는 최대 집합을 얻는다. |
| 그리디가 작동하는 조건 | 그리디 선택 성질과 최적 부분 구조가 함께 성립해야 한다. |

---

<br>

## 점검 문제

1. **그리디 동전 거스름돈의 실패:** 동전 [1, 3, 4]와 금액 6에 대해 그리디 동전 거스름돈 알고리즘이 왜 실패하는가? 동전 단위에 어떤 성질이 있으면 그리디가 항상 작동하는가?

   <details>
   <summary>정답</summary>

   그리디는 가장 큰 동전을 먼저 선택하여 `4 → 1 → 1 = 3개`를 쓰지만, 최적은 `3 + 3 = 2개`이다. `4`를 선택하면 나머지 `2`가 한 개의 동전으로 만들어지지 않고 묶이는 반면, 작은 `3`을 선택하면 남은 금액과 정확히 맞아떨어진다. 화폐 단위에 **약수 성질**이 있으면(각 동전이 다음 작은 단위의 배수, 예: {1, 10, 50, 100, 500}) 그리디가 항상 최적이다. 이 구조는 가장 큰 동전을 먼저 확정해도 전역적으로 더 나은 조합을 차단하지 않음을 보장한다. 약수 성질은 충분 조건이며, {1, 5, 10, 25}처럼 25가 10의 배수가 아니어도 그리디가 항상 최적인 화폐 체계도 있다.

   </details>

2. **0-1 배낭과 그리디:** 물건을 쪼갤 수 없는 경우(0-1 배낭), 그리디 가치/무게 비율 전략이 왜 실패하는가? 구체적인 예를 들어라.

   <details>
   <summary>정답</summary>

   0-1 배낭에서는 단위당 가치가 높은 물건이 다른 물건의 분수로 채울 수 없는 **용량을 묶어둘** 수 있다. 2.2.1절의 A(10kg, 60), B(20kg, 100), C(30kg, 120)과 용량 50kg에서 그리디는 A와 B를 선택하여 가치 160을 얻고 20kg이 비어 있다. 0-1 최적해는 **B + C = 220**으로, 단위당 가치가 가장 높은 물건을 포기하고 용량을 완전히 활용한다. 물건마다 포함 여부만 고르는 이산적 선택이므로 그리디 선택 성질이 실패한다. 분할 가능한 경우처럼 남은 공간을 C의 `2/3`로 채울 수 없기 때문이다.

   </details>

3. **허프만 코딩과 엔트로피:** 허프만 코딩 예제에서 문자당 평균 비트 수가 이론적 엔트로피 하한에 얼마나 가까운가? 이 차이는 무엇을 의미하는가?

   <details>
   <summary>정답</summary>

   "abracadabra"에 대해 허프만은 **2.091 비트/문자**를 달성하고, 문자 빈도로 계산한 엔트로피 하한은 약 **2.040 비트/문자**이다. 차이는 약 0.051 비트/문자(약 2.5%)이다. 이 차이는 허프만 코드가 각 기호에 **정수 비트 길이**를 사용해야 하기 때문에 발생한다. 반면 섀넌 엔트로피는 분수 비트 할당을 가정한다. 허프만은 **접두사 코드 중에서** 최적임이 증명되어 있지만 엔트로피에 근접하려면 분수 비트를 효과적으로 인코딩하는 **산술 부호화(arithmetic coding)** 같은 기법이 필요하다. 확률이 2의 음의 거듭제곱에 가까울수록 차이가 줄어들고("aaaaaaaabbbbccdd"에서는 차이가 0이다), 한 기호의 확률이 매우 크면 차이가 커질 수 있다. 여러 기호를 묶어 부호화하면 차이를 줄일 수 있다.

   </details>

4. **활동 선택의 정렬 기준:** 활동 선택에서 종료 시각이 아닌 시작 시각으로 정렬하면 어떻게 되는가? 그리디 알고리즘이 여전히 최적해를 만들어내겠는가?

   <details>
   <summary>정답</summary>

   **아니다.** 시작 시각으로 정렬하면 많은 짧고 호환 가능한 활동을 차단하는 긴 활동을 선택할 수 있다. 반례: 활동 `[0, 10), [1, 2), [3, 4), [5, 6)`. 가장 빠른 시작 우선은 `[0, 10)`을 선택한 뒤 더 선택할 수 있는 활동이 없어 **1개 활동**에 그친다. 가장 빠른 종료 우선은 `[1, 2), [3, 4), [5, 6)`을 선택하여 **3개 활동**을 얻는다. 가장 빠른 종료 휴리스틱이 작동하는 이유는 일찍 끝나면 이후 선택을 위한 **남은 시간이 최대**가 되기 때문이다. 가장 빠른 시작은 선택한 활동이 임의로 길게 진행될 수 있으므로 그런 보장이 없다.

   </details>

5. **최악의 동전 집합:** 동전 집합 {12, 9, 1}에서 금액 18을 만들 때, 그리디는 7개를, 최적은 2개를 사용한다. 왜 이 비율이 테스트 케이스 중 가장 나쁜지, 이 동전 집합이 그리디에 특히 불리한 이유를 설명하라.

   <details>
   <summary>정답</summary>

   그리디는 `12`를 먼저 선택하여 `6`을 남기는데, `9`가 더 이상 들어맞지 않으므로 1원짜리 6개로 떨어져 **7개**가 된다. 최적은 `9 + 9 = 2개`이므로 정확히 **3.5배** 더 나쁘다. 이 비율이 가장 나쁜 이유는 **12와 9의 격차가 작아서**(12를 고르면 9를 고를 때보다 금액이 3만 더 줄어든다) 그리디 이득이 미미하지만, **12를 선택하면 나머지에 9를 전혀 사용할 수 없게 되기** 때문이다. 화폐 단위가 서로 가까우면서도 약수 관계가 아니다. 9와 1 사이에 대체할 동전이 없어, 묶인 나머지가 모두 1원짜리의 긴 꼬리로 무너진다.

   </details>

6. **완전 탐색과 그리디:** 완전 탐색 배낭과 회의 스케줄러 모두 모든 부분 집합을 검사한다. 왜 완전 탐색은 작은 N으로 제한되며, 그리디는 이를 어떻게 피하는가?

   <details>
   <summary>정답</summary>

   완전 탐색은 모든 $2^n$개 부분 집합을 열거한다. N=20에서는 약 $10^6$개(다룰 만함), N=30에서는 약 $10^9$개(초~분 단위), N=50에서는 약 $10^{15}$개(불가능)이다. 이 지수적 폭증으로 인해 실제 입력에 대해서는 완전 탐색이 사용 불가능하다. **그리디**는 **O(n log n)** (정렬이 지배적)에 실행되며 물건을 정확히 한 번만 순회하고, 부분 집합을 열거하지 않는다. 매 단계에서 대안을 탐색하는 대신 단일 지역 최적 선택을 확정함으로써 폭증을 피한다. 완전 탐색이 보장하는 정확성을 큰 속도 이득과 맞바꾸는 것이며, 이 교환은 그리디 선택 성질이 성립할 때 정당화된다.

   </details>
