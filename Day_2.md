# Day 2: Binary Search

## What Is Binary Search?

**Binary search** is a fast way to find a value in a **sorted** list. Instead of checking every item one by one, it checks the middle item and removes half of the remaining search area each time.

> Important: The list must be sorted for binary search to work correctly.

## A Simple Example

Suppose we want to find `23` in this sorted list:

```text
[3, 7, 11, 15, 19, 23, 27, 31, 35]
```

1. Check the middle value: `19`.
2. `23` is bigger than `19`, so ignore the values to the left of `19`.
3. Check the middle of the remaining values: `27`.
4. `23` is smaller than `27`, so ignore the values to the right of `27`.
5. The remaining value is `23`, so we found it.

Each check helps us discard about half of the values.

## Python Example

This function returns the index of the target. If the target is not in the list, it returns `-1`.

```python
num= [3, 7, 11, 15, 19, 23, 27, 31, 35]
target=23

start = 0
end = len(numbers) - 1

while start <= end:
    mid = (start + end ) // 2

    if num[mid] == target:
        print(num[mid])
    elif num[mid] < target:
        start = mid + 1
    else:
        end = mid- 1

return -1 #index not found




```

## How the Code Works

- `left` marks the start of the part we are searching.
- `right` marks the end of the part we are searching.
- `middle` is the index halfway between `left` and `right`.
- If the middle value is too small, search the right half.
- If the middle value is too large, search the left half.
- If `left` becomes bigger than `right`, the target was not found.

## Time and Space Complexity

- **Time complexity: `O(log n)`** — each check cuts the search area roughly in half.
- **Space complexity: `O(1)`** — the loop uses only a few extra variables, no matter how large the list is.

For comparison, checking every item one by one takes **`O(n)`** time in the worst case.

## When Should You Use Binary Search?

Use binary search when:

1. The values are in sorted order.
2. You need to find a value or a position in those values.
3. You can quickly access the middle item, as you can in a Python list.

## Practice

For this list, trace the checks binary search makes when looking for `8`:

```text
[1, 3, 5, 7, 8, 10, 12, 14, 16]
```

Then try searching for `9`. What does the function return when the target is not in the list?
