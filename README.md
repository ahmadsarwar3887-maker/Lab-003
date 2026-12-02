# Linear Search

A C++ program that searches an array for a value by checking each element in order.

## File
`3_linear_search.cpp`

## How It Works
- `linearSearch(arr, size, key)` walks through the array from index 0 to `size - 1`.
  - Returns the index of the first element equal to `key`.
  - Returns `-1` if the key is not found.
- `display()` prints the elements and the current size.
- The array is declared with `CAPACITY = 10` but only the first `size = 5` slots are used.

## Demonstration in `main()`
Array: `10 20 30 40 50`
- Search for **40** (present)
- Search for **77** (absent)

## Sample Output
```
Array: 10 20 30 40 50    (size = 5)
40 found at index 3
77 not found
```

## Complexity
- Best case: O(1) (key is the first element)
- Worst/average case: O(n)
- Space: O(1)
- Works on unsorted arrays.

## Compile & Run
```bash
g++ 3_linear_search.cpp -o linear_search
./linear_search
```
