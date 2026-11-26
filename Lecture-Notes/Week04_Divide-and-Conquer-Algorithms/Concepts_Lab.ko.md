# 4주차 실습 — 고급 분할 정복

[레포지토리 안내](../../README.ko.md) | [English](Concepts_Lab.md) | [한국어](Concepts_Lab.ko.md)

> **최종 수정일:** 2026-11-27

> **학습 목표:**
> 1. 병합 정렬을 구현하고 재귀 실행 트리를 추적할 수 있다
> 2. 분할 절차를 사용하여 랜덤 선택(k번째로 작은 원소)을 구현할 수 있다
> 3. 분할 정복을 이용하여 최근접 점 쌍 알고리즘을 구현할 수 있다
> 4. 단순 O(n²) 접근법과 최적화된 분할 정복 해법을 실험적으로 비교할 수 있다

---

## 목차

- [1. 개요](#1-개요)
  - [1.1 실습 목표](#11-실습-목표)
  - [1.2 실습 구성](#12-실습-구성)
- [2. Type A: 알고리즘 구현](#2-type-a-알고리즘-구현)
  - [2.1 A-1: 병합 정렬 추적](#21-a-1-병합-정렬-추적)
    - [2.1.1 문제](#211-문제)
    - [2.1.2 코드](#212-코드)
  - [2.2 A-2: k번째로 작은 원소 찾기](#22-a-2-k번째로-작은-원소-찾기)
    - [2.2.1 문제](#221-문제)
    - [2.2.2 랜덤 선택의 동작 원리](#222-랜덤-선택의-동작-원리)
    - [2.2.3 풀이](#223-풀이)
    - [2.2.4 성능 비교](#224-성능-비교)
  - [2.3 A-3: 최근접 점 쌍](#23-a-3-최근접-점-쌍)
    - [2.3.1 문제](#231-문제)
    - [2.3.2 분할 정복 전략](#232-분할-정복-전략)
    - [2.3.3 풀이 (핵심 부분)](#233-풀이-핵심-부분)
    - [2.3.4 성능 비교](#234-성능-비교)
- [3. Type B: 웹 코드 분석](#3-type-b-웹-코드-분석)
  - [3.1 B-1: 자동완성 API](#31-b-1-자동완성-api)
    - [3.1.1 설정](#311-설정)
    - [3.1.2 실험](#312-실험)
- [4. 분할 정복 패턴](#4-분할-정복-패턴)
- [요약](#요약)
- [점검 문제](#점검-문제)

---

<br>

## 1. 개요

### 1.1 실습 목표

- 병합 정렬의 재귀 호출 트리를 **추적** 한다.
- **랜덤 선택(Randomized Select)** 을 구현하여 평균 O(n)에 k번째로 작은 원소를 찾는다.
- 분할 정복을 이용해 **최근접 점 쌍** 문제를 해결한다.
- 자동완성 API에서 **선형 탐색과 이진 탐색**을 비교한다.

### 1.2 실습 구성

| 섹션 | 주제 |
|:-----|:-----|
| **A-1** | 병합 정렬 추적 |
| **A-2** | k번째로 작은 원소 찾기 |
| **A-3** | 최근접 점 쌍 |
| **B-1** | 자동완성 API 비교 |

*표 1. 실습 섹션별 주제*

---

<br>

## 2. Type A: 알고리즘 구현

### 2.1 A-1: 병합 정렬 추적

병합 정렬(3주차 이론과 4주차 이론에서 다룸)은 배열을 반으로 나누고, 각 절반을 재귀적으로 정렬한 후, 결과를 병합한다. 여기서는 실행 과정을 추적하고 구현한다.

#### 2.1.1 문제

**목표**: 호출 트리를 시각화하여 병합 정렬의 재귀 구조를 이해한다.

```text
merge_sort([38, 27, 43, 3, 9, 82, 10])
  merge_sort([38, 27, 43, 3])
    merge_sort([38, 27])
      merge_sort([38])
      merge_sort([27])
      -> merged: [27, 38]
    merge_sort([43, 3])
      merge_sort([43])
      merge_sort([3])
      -> merged: [3, 43]
    -> merged: [3, 27, 38, 43]
  merge_sort([9, 82, 10])
    merge_sort([9, 82])
      merge_sort([9])
      merge_sort([82])
      -> merged: [9, 82]
    merge_sort([10])
    -> merged: [9, 10, 82]
  -> merged: [3, 9, 10, 27, 38, 43, 82]
```

*그림 1. 7개 원소에 대한 병합 정렬의 재귀 호출 트리*

#### 2.1.2 코드

```python
def merge_sort_trace(arr, depth=0):
    """Merge sort that visualizes recursive calls."""
    indent = "  " * depth
    print(f"{indent}merge_sort({arr})")

    if len(arr) <= 1:
        return arr[:]

    mid = len(arr) // 2
    left = merge_sort_trace(arr[:mid], depth + 1)
    right = merge_sort_trace(arr[mid:], depth + 1)

    merged = []
    i = j = 0
    while i < len(left) and j < len(right):
        if left[i] <= right[j]:
            merged.append(left[i]); i += 1
        else:
            merged.append(right[j]); j += 1
    merged.extend(left[i:])
    merged.extend(right[j:])

    print(f"{indent}  -> merged: {merged}")
    return merged
```

> **참고:** 그림 1은 7개 원소를 왼쪽 4개, 오른쪽 3개로 나눈 경우이다. 위 코드는 `mid = len(arr) // 2 = 3`이므로 실제로는 `merge_sort([38, 27, 43])`과 `merge_sort([3, 9, 82, 10])`을 먼저 호출하고, 중간 병합 결과도 [27, 43], [27, 38, 43], [3, 9], [10, 82], [3, 9, 10, 82]로 그림과 다르다. 최종 결과 [3, 9, 10, 27, 38, 43, 82]는 같다.

**병합 추적([27, 38]과 [3, 43]의 병합):** 27 vs 3 비교 → 3을 취함. 27 vs 43 비교 → 27을 취함. 38 vs 43 비교 → 38을 취함. 나머지 43을 취함. 결과: [3, 27, 38, 43].

**핵심 관찰**: `depth` 매개변수가 들여쓰기를 제어하여 **재귀 트리** 구조를 드러낸다.

---

<br>

### 2.2 A-2: k번째로 작은 원소 찾기

#### 2.2.1 문제

**문제**: 정렬되지 않은 배열에서 k번째로 작은 원소를 찾아라.

```text
Array:   [7, 10, 4, 3, 20, 15, 8]
Sorted:  [3, 4, 7, 8, 10, 15, 20]

1st smallest = 3
2nd smallest = 4
3rd smallest = 7
4th smallest = 8    <-- median
```

**두 가지 접근법:**

| 접근법 | 방법 | 복잡도 |
|:-------|:-----|:-------|
| 단순 | 정렬 후 인덱싱 | O(n log n) |
| **랜덤 선택** | 퀵 정렬처럼 분할 | **O(n) 평균** |

*표 2. k번째로 작은 원소를 찾는 두 가지 접근법*

하나의 원소만 필요한데 왜 전체 배열을 정렬해야 하는가?

#### 2.2.2 랜덤 선택의 동작 원리

랜덤 선택은 전화번호부에서 이름을 찾을 때 모든 페이지를 읽는 대신 임의의 페이지를 펼쳐서 왼쪽과 오른쪽 중 어디를 볼지 결정하는 것과 같다.

퀵 정렬의 **분할(partition)** 단계를 사용하되, **한쪽**으로만 재귀한다.

```text
Find the 4th smallest in [7, 10, 4, 3, 20, 15, 8]
                             k = 3 (0-indexed)

Step 1: Random pivot = 10, partition:
        [7, 4, 3, 8]  [10]  [20, 15]
        ^-- 4 elements  ^-- index 4
        k=3 < 4, search left only

Step 2: Random pivot = 4, partition:
        [3]  [4]  [7, 8]
              ^-- index 1
        k=3 > 1, search right
        new k = 3 - 2 = 1 (within right subarray)

Step 3: Random pivot = 7, partition:
        []  [7]  [8]
             ^-- index 0
        k=1 > 0, recurse into right subarray [8].
        Single element -> return 8.
        This is the 4th smallest element overall.
```

*그림 2. 랜덤 선택으로 4번째로 작은 원소를 찾는 과정*

#### 2.2.3 풀이

퀵 정렬의 분할(partition) 단계를 처음 보는 경우를 위한 설명: 피벗을 하나 선택하고, 피벗보다 작은 원소는 왼쪽에, 피벗은 최종 위치에, 피벗보다 큰 원소는 오른쪽에 오도록 배열을 재배치한다.

```python
import random

def partition(arr, left, right, pivot_idx):
    pivot = arr[pivot_idx]
    # Move pivot to the end so it's out of the way
    arr[pivot_idx], arr[right] = arr[right], arr[pivot_idx]
    store = left  # Boundary between "smaller" and "unsorted" regions
    for i in range(left, right):
        if arr[i] < pivot:
            # Swap current element into the "smaller" region
            arr[i], arr[store] = arr[store], arr[i]
            store += 1
    # Place pivot in its final sorted position
    arr[store], arr[right] = arr[right], arr[store]
    return store  # Return the pivot's final index

def randomized_select(arr, left, right, k):
    """Find the k-th smallest element (0-indexed)."""
    if left == right:
        return arr[left]
    pivot_idx = random.randint(left, right)
    final_pos = partition(arr, left, right, pivot_idx)
    if k == final_pos:
        return arr[k]
    elif k < final_pos:
        return randomized_select(arr, left, final_pos - 1, k)
    else:
        return randomized_select(arr, final_pos + 1, right, k)
```

> **참고:** 그림 2는 단계 2부터 부분 배열 안의 상대 인덱스로 k를 다시 계산한다. 위 코드는 원래 배열의 절대 인덱스를 그대로 쓰므로 재귀할 때 k를 바꾸지 않는다.

#### 2.2.4 성능 비교

```python
def kth_smallest(arr, k):
    """Wrapper: returns the k-th smallest element (0-indexed)."""
    data = arr[:]  # work on a copy to avoid mutating the original
    return randomized_select(data, 0, len(data) - 1, k)

# Randomized select: O(n) average
result1 = kth_smallest(big_data, n // 2)

# Sort + index: O(n log n)
result2 = sorted(big_data)[n // 2 - 1]
```

> **참고:** `kth_smallest`의 k는 0부터 세므로 `kth_smallest(big_data, n // 2)`는 정렬했을 때 인덱스 `n // 2`의 원소를 반환하지만, `sorted(big_data)[n // 2 - 1]`은 인덱스 `n // 2 - 1`의 원소이다. 두 방법이 같은 원소를 구하게 하려면 `sorted(big_data)[n // 2]`와 비교해야 한다.

**N = 1,000,000에서의 결과:**

```text
Method                  Time      Complexity
-----------------------------------------
Randomized Select       0.15s     O(n) average
Sort + Index            0.85s     O(n log n)
```

**핵심 통찰**: 랜덤 선택은 각 단계에서 한쪽 분기만 처리하므로, 문제 크기가 매번 절반으로 줄어든다고 근사하면 평균적으로 O(n) + O(n/2) + O(n/4) + ... = O(2n) = O(n) 작업을 수행한다.

---

<br>

### 2.3 A-3: 최근접 점 쌍

#### 2.3.1 문제

**문제**: 2차원 평면 위의 n개의 점이 주어졌을 때, 가장 가까운 두 점을 찾아라.

```text
         50 |                 o (40,50)
            |
         30 |        o (12,30)
            |
         10 |        o (12,10)
            |
          4 |  o (3,4)
          3 | o (2,3)   <-- closest pair: distance = sqrt(2) ~ 1.41
          1 |     o (5,1)
            +--+--+--+--+--+--+--+--+---> x
               2  5  12       40
```

*그림 3. 2차원 평면 위의 점들과 최근접 점 쌍*

**두 가지 접근법:**

| 접근법 | 복잡도 | 방법 |
|:-------|:-------|:-----|
| 완전 탐색 | O(n²) | n(n-1)/2개의 모든 쌍을 검사 |
| **분할 정복** | **O(n log n)** | 분할하고, 각 절반을 풀고, 띠(strip)를 검사 |

*표 3. 최근접 점 쌍 문제의 두 가지 접근법*

이 방법은 군중 속에서 가장 가까이 서 있는 두 사람을 찾는 것과 같다. 군중을 반으로 나누고 경계선 근처를 확인하면 모든 사람을 일일이 비교하는 것보다 훨씬 빠르다.

#### 2.3.2 분할 정복 전략

```text
1. Sort points by x-coordinate
2. Split into left and right halves at the midpoint

       LEFT   |   RIGHT
   o    o     |     o       o
      o       |        o
         o    |  o
              |
            mid_x

3. Recursively find closest pair in left  -> d_L
4. Recursively find closest pair in right -> d_R
5. d = min(d_L, d_R)

6. STRIP check: points within distance d from mid_x
   (the closest pair might span the two halves!)

        |<- d ->|<- d ->|
        |  strip region |
        |   o        o  |  <- only check these points
        |      o        |
```

*그림 4. 최근접 점 쌍 문제의 분할 정복 전략*

#### 2.3.3 풀이 (핵심 부분)

```python
import math

def dist(p1, p2):
    """Euclidean distance between two points."""
    return math.sqrt((p1[0]-p2[0])**2 + (p1[1]-p2[1])**2)

# closest_pair_bruteforce(pts) checks all pairs in O(n^2);
# used as the base case when n <= 3.

def closest_pair_dc(points):
    """O(n log n): divide and conquer approach."""
    points_sorted = sorted(points, key=lambda p: p[0])
    return _closest_dc(points_sorted)

def _closest_dc(pts):
    n = len(pts)
    if n <= 3:
        return closest_pair_bruteforce(pts)

    mid = n // 2
    mid_x = pts[mid][0]
    left_result = _closest_dc(pts[:mid])
    right_result = _closest_dc(pts[mid:])

    d = min(left_result[0], right_result[0])
    best = left_result if left_result[0] <= right_result[0] \
                       else right_result

    # Strip check — Key fact: for any point in the strip, at most 7 other
    # points need to be checked (those within distance d in the y-direction).
    # Points in each half are at least d apart, so only a constant number
    # fit in a d x 2d rectangle. This keeps the strip check at O(n) total.
    strip = [p for p in pts if abs(p[0] - mid_x) < d]
    strip.sort(key=lambda p: p[1])
    for i in range(len(strip)):
        j = i + 1
        while j < len(strip) and strip[j][1] - strip[i][1] < d:
            dd = dist(strip[i], strip[j])
            if dd < d:
                d = dd
                best = (dd, (strip[i], strip[j]))
            j += 1
    return best
```

> **참고:** 이 구현은 재귀 호출마다 띠를 y좌표로 다시 정렬하므로 점화식이 $T(n) = 2T(n/2) + O(n \log n)$이 되어 전체 시간은 $O(n \log^2 n)$이다. 교재(CLRS) 33.4절처럼 점들을 y좌표로도 미리 정렬해 두고 재귀 호출에 나누어 전달하면 띠 검사가 $O(n)$이 되어 $O(n \log n)$을 달성한다.

#### 2.3.4 성능 비교

완전 탐색과 분할 정복의 실행 시간을 입력 크기별로 비교하면 다음과 같다.

```text
N       Brute Force     Divide & Conquer  Speedup
----------------------------------------------
100     0.0030s         0.0020s           1.5x
1,000   0.3000s         0.0100s           30x
5,000   7.5000s         0.0600s           125x
```

*(근사값이며, 실행 결과는 다를 수 있다.)*

완전 탐색은 금방 비실용적이 되지만, 분할 정복은 입력이 커져도 완만하게 확장된다.

```text
Time
  ^
  |        x                     x = Brute force O(n^2)
  |                              o = Divide & conquer O(n log n)
  |    x
  |
  | x
  |
  | o  o   o    o     o
  +-------------------------> N
   100  1K  5K  10K  50K
```

*그림 5. 입력 크기에 따른 완전 탐색과 분할 정복의 실행 시간*

---

<br>

## 3. Type B: 웹 코드 분석

### 3.1 B-1: 자동완성 API

#### 3.1.1 설정

먼저 `pip install flask`로 의존성을 설치한 뒤 Flask 앱을 실행한다. Flask는 경량 Python 웹 프레임워크이다.

**100,000개 단어** 사전에 대해 접두사 검색을 수행한다.

**두 엔드포인트:**

| 엔드포인트 | 알고리즘 | 복잡도 |
|:-----------|:---------|:-------|
| `GET /autocomplete/linear?q=pre` | 순차 탐색 | O(n) |
| `GET /autocomplete/binary?q=pre` | 정렬 + 이진 탐색 | O(log n + k) |

*표 4. 자동완성 API의 두 엔드포인트*

여기서 k는 매칭 결과 수이다.

```mermaid
flowchart TD
    U["사용자 입력: #quot;pre#quot;"] --> L["선형 탐색: 100K개 단어를 하나씩 스캔, 쿼리당 O(n)"]
    U --> B["이진 탐색: O(log n)으로 #quot;pre#quot; 영역으로 바로 점프"]
    L --> RL["[predict, prefix, prepare, present, ...]"]
    B --> RB["[predict, prefix, prepare, present, ...]"]
```

*그림 6. 선형 탐색과 이진 탐색의 자동완성 처리 흐름*

#### 3.1.2 실험

**시도할 쿼리:**

검색창에 문자를 입력하고 응답 시간을 관찰한다.

| 쿼리 | 선형 탐색 | 이진 탐색 |
|:------|:----------|:----------|
| `a` | ~50 ms | ~0.5 ms |
| `pre` | ~50 ms | ~0.3 ms |
| `algorithm` | ~50 ms | ~0.2 ms |

*표 5. 쿼리별 선형 탐색과 이진 탐색의 응답 시간*

**핵심 관찰:**

- 선형 탐색 시간은 쿼리에 관계없이 **일정** 하다. 항상 전체를 스캔한다.
- 이진 탐색은 모든 쿼리에서 **빠르다**. 올바른 영역으로 바로 이동한다.
- 100K개 단어에서도 이미 차이가 눈에 띈다.
- 수백만 개의 항목이 있는 실제 검색 엔진에서는 차이가 훨씬 커진다.

**토론:**

실제 자동완성 시스템은 **트라이(trie)** 와 **역인덱스(inverted index)** 같은 더 고급 자료구조를 사용한다. 그래도 정렬된 데이터에 대한 이진 탐색은 훌륭한 출발점이다.

---

<br>

## 4. 분할 정복 패턴

이 실습의 알고리즘은 모두 다음 세 단계를 따른다.

```text
1. DIVIDE    -- Break the problem into smaller subproblems
2. CONQUER   -- Solve each subproblem recursively
3. COMBINE   -- Merge the subproblem solutions
```

---

<br>

## 요약

| 개념 | 핵심 요약 |
|:-----|:---------|
| 병합 정렬 추적 | 병합 정렬의 재귀 호출 트리를 **추적** 하면 분할 정복의 분할, 정복, 결합 구조를 확인할 수 있다. |
| 랜덤 선택 | 퀵 정렬의 분할을 이용하되 한쪽으로만 재귀하여 평균 O(n)에 k번째로 작은 원소를 찾는다. |
| 최근접 점 쌍 | 완전 탐색은 O(n²)이지만, 분할 정복은 띠 안의 각 점이 상수 개의 이웃만 검사하여 O(n log n)에 해결한다(이 실습의 구현은 O(n log² n)이다). |
| 선형 탐색 vs 이진 탐색 | 웹 자동완성 API에서 이진 탐색은 정렬된 사전의 해당 접두사 영역으로 바로 이동하므로 매번 전체를 스캔하는 선형 탐색보다 훨씬 빠르다. |
| 분할 정복 패턴 | 문제를 더 작은 부분 문제로 분할하고, 각 부분 문제를 재귀적으로 정복한 뒤, 부분 문제의 해를 결합한다. |

---

<br>

## 점검 문제

1. 병합 정렬 추적에서 8개 원소 배열에 대해 병합(merge) 함수는 몇 번 호출되는가? 이것은 재귀 트리와 어떤 관계가 있는가?

   <details>
   <summary>정답</summary>

   8개 원소의 경우 병합 함수는 **7번** 호출된다. 재귀 트리의 각 **내부 노드**마다 한 번씩이다. $n$개 원소의 병합 정렬은 $n$개의 리프(크기 1의 기저 사례)와 $n-1$개의 내부 노드를 갖는 균형 이진 트리를 만든다. 각 내부 노드는 정렬된 두 절반을 합치는 `MERGE` 호출 하나에 대응한다. 따라서 $n$개 리프에는 $n-1$번의 병합이 필요하고, 총 작업량은 레벨당 $\Theta(n)$에 $\log_2 n$개 레벨을 곱한 $\Theta(n \log n)$이다.

   </details>

2. 랜덤 선택이 매번 나쁜 피벗을 선택하면 최악 시간 복잡도는 얼마인가? 랜덤 피벗에서 이런 일이 발생할 확률은?

   <details>
   <summary>정답</summary>

   매번 최솟값이나 최댓값을 피벗으로 잡으면 분할 결과가 크기 $0$과 $n-1$이 되어 $T(n) = T(n-1) + \Theta(n) = \Theta(n^2)$이다. **균등 랜덤** 피벗 선택에서 각 레벨에서 극단값을 뽑을 확률은 $2/n$이고, **모든** 재귀 호출에서 연달아 그런 일이 일어날 확률은 대략 $(2/n)(2/(n-1)) \cdots \approx 2^n / n!$로 천문학적으로 작다. 기대 시간은 $\Theta(n)$이며 $\Theta(n^2)$ 최악의 경우는 랜덤 피벗 하에서는 실질적으로 발생하지 않는다.

   </details>

3. 최근접 점 쌍 벤치마크에서 분할 정복 접근법이 완전 탐색보다 처음으로 빨라진 입력 크기는? 더 작은 크기에서는 왜 그렇지 않은가?

   <details>
   <summary>정답</summary>

   벤치마크 표 기준으로 **N = 100**에서 분할 정복이 이미 1.5배 빠르다. 격차는 N = 1,000에서 30배, N = 5,000에서 125배로 커진다. 매우 작은 $n$에서는 재귀 호출 오버헤드, 띠를 y좌표로 정렬하는 비용, 리스트 슬라이싱 같은 **상수 인자**가 점근적 이득을 상쇄한다. 매우 작은 $n$ (예: $n \leq 3$)에서는 완전 탐색의 단순한 $O(n^2)$ 이중 루프가 부가 비용이 있는 $O(n \log^2 n)$보다 빠르다. 그래서 기저 사례 `n <= 3`에서는 완전 탐색을 사용한다.

   </details>

4. 띠 검사에서 7개 이웃으로 제한하지 않고 모든 쌍을 비교하면 최근접 점 쌍 알고리즘의 복잡도는 어떻게 되는가?

   <details>
   <summary>정답</summary>

   최악의 경우 띠 안에 모든 $n$개의 점이 들어올 수 있다. 예를 들어 점들이 모두 분할선 근처에 몰리면, 띠 내 모든 쌍을 비교하는 데 최상위 레벨에서만 $\Theta(n^2)$이 든다. 점화식은 $T(n) = 2T(n/2) + \Theta(n^2)$이고, 마스터 정리 **경우 3**에 따라 $T(n) = \Theta(n^2)$이다. 이 경우 완전 탐색과 다를 바 없다. 기하학적 채우기 논증(packing argument)으로 얻는 7개 이웃 상한이 띠 검사를 $O(n)$으로 줄여 이 실습의 구현에서 전체 $O(n \log^2 n)$을 보장한다.

   </details>
