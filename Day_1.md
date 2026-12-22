# Time and Space Complexity

## What Is an Algorithm?

An **algorithm** is a list of steps a computer follows to solve a problem.

For example, to find a red ball in a box of toys, you might check each toy until you find it. A computer can follow similar steps.

## What Are Time and Space Complexity?

When we write a program, we want to know:

- **Time complexity:** How does the amount of work grow as the input gets bigger?
- **Space complexity:** How does the amount of extra memory grow as the input gets bigger?

They do not tell us the exact number of seconds or bytes. They help us compare how solutions behave with small and large inputs.

## What Does `n` Mean?

We use **`n`** to mean the size of the input.

- For a list of 20 toys, `n = 20`.
- For a list of 1,000 numbers, `n = 1,000`.

## Time Complexity

### `O(1)` — Constant Time

The amount of work stays about the same, even if the input gets bigger.

```python
first = toys[0]
```

This picks the first toy directly.

### `O(n)` — Linear Time

The work grows along with the number of items.

```python
for toy in toys:
    check(toy)
```

If there are twice as many toys, you may need about twice as many checks.

### `O(n²)` — Quadratic Time

The work grows roughly like `n × n`. This often happens when a loop is inside another loop.

```python
for first_toy in toys:
    for second_toy in toys:
        compare(first_toy, second_toy)
```

With 10 toys, that could mean around 100 comparisons. With 100 toys, around 10,000.

### `O(log n)` — Logarithmic Time

The algorithm repeatedly cuts the remaining search area, often in half.

Imagine looking up a word in a dictionary: open near the middle, then keep searching the half where the word could be. This works because dictionary words are in order.

## Space Complexity

Space complexity describes how much **extra memory** the algorithm needs as the input grows.

Reading items one at a time uses a small amount of extra memory:

```python
for toy in toys:
    check(toy)
```

Making another list that holds every toy needs more memory:

```python
toy_copy = list(toys)
```

The copy grows when the original list grows.

## How to Figure Out Complexity

When you look at code, ask:

1. How many items are in the input? Call that number `n`.
2. Does the code look at each item once? That often means `O(n)`.
3. Is there a loop inside another loop? That often means `O(n²)`.
4. Does the code cut the problem in half at each step? That often means `O(log n)`.
5. Does it need to save a growing list or lots of recursive calls? That can use `O(n)` extra space.

## Quick Comparison

| Complexity | Simple meaning | Example |
| --- | --- | --- |
| `O(1)` | Same amount of work | Pick the first item |
| `O(log n)` | Keep cutting the search in half | Search a sorted list |
| `O(n)` | Check items one by one | Find a toy in an unsorted box |
| `O(n²)` | Compare many pairs of items | Compare each toy with every other toy |

