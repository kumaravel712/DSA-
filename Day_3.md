2. Check `3`. It is not `12`.
3. Check `12`. We found it at index `2`.

Python list indexes start at `0`.

## Python Example

```python
num = [7, 3, 12, 5, 9]
target = 5
for i in range(len(num)):
     if num[i] == target:
        print(i)
        break
else:
    print(-1)
The function returns the index when it finds the target. It returns `-1` if the target is missing.

## Time and Space Complexity

- **Best time `O(1)`** — the first item is the target.
- **Worst time `O(n)`** — the target is last or missing, so we check every item.
- **Extra space `O(1)`** — the function uses a few variables regardless of list size.

## Linear Search and Binary Search

| Feature | Linear search | Binary search |
| --- | --- | --- |
| Sorted list needed | No | Yes |
| How it searches | Checks items one by one | Repeatedly halves the search area |
| Worst time on a list | `O(n)` | `O(log n)` |

## Practice

Use `[4, 8, 2, 6]` and find `2` using linear search. Which indexes are checked? Then try finding `10`. What should the function return?