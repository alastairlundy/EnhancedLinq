# EnhancedLinq.Memory Methods

Immediate execution extensions run the operation when you call them. LINQ's `IndexOf`, `Any`, `All`, and `Count` work this way.

## Deferred Execution
These methods provide deferred execution by converting memory segments into enumerables.

| Name | Description | Overloads | Notes |
| :--- | :--- | :--- | :--- |
| **AsEnumerable** | Converts a `Memory<T>` or `ReadOnlyMemory<T>` to an `IEnumerable<T>`. | 1 | |
| **Where** | Filters elements from the specified memory segment based on a specified predicate. | 1 | |
| **Index** | Returns a sequence of indices of all elements within the given memory segment, starting from an initial index of zero. | 1 | Throws `InvalidOperationException` if the source is empty. |
| **Select** | Projects each element of a memory-based enumerable into a new form. | 1 | |
| **OrderBy** | Sorts the elements of a sequence in ascending order according to a specified key. | 2 | |
| **OrderByDescending** | Sorts the elements of a sequence in descending order according to a specified key. | 2 | |

> [!WARNING]
> Multiple enumerations of `IEnumerable<T>` can be computationally expensive. Consider materializing the result using `.ToList()` or `.ToArray()` if the sequence needs to be iterated multiple times.

## Immediate Mode

### Immediate Mode Extensions
General utility extensions for immediate memory operations.

| Name | Description | Overloads | Notes |
| :--- | :--- | :--- | :--- |
| **CountAtLeast** | Determines whether there are at least a specified number of elements in the memory segment (optionally matching a predicate). | 2 | |
| **CountAtMost** | Determines whether there are at most a specified number of elements in the memory segment (optionally matching a predicate). | 2 | |
| **HasNoMatches** | Determines if none of the elements in a memory segment match a predicate condition. | 1 | |
| **Exclude** | Returns a new span containing elements that do not satisfy the given predicate or are not in the provided span. | 2 | |
| **SplitBy** | Splits a span into a list of arrays based on a separator or a predicate. | 2 | |
| **SplitByItemCount** | Splits a span into a list of arrays based on the specified item count per array. | 1 | Throws `ArgumentOutOfRangeException` if count $\le 0$. |
| **SplitByProcessorCount** | Splits a span into a list of arrays based on the number of processors available. | 1 | |
| **SplitByArrayCount** | Splits a span into a list of arrays based on a specified maximum number of arrays. | 1 | Throws `ArgumentOutOfRangeException` if count $\le 0$. |
| **LastIndex** | Gets the index of the last element. This is an extension property, not a method. | 1 | Throws `InvalidOperationException` if the source is empty. |

### LINQ Style Extensions
Immediate mode extensions providing LINQ-like functionality for memory segments. Most methods do not throw if the span/memory is empty, except for `ForEach` and the non-predicate overloads of `First` and `Last`.

| Name | Description | Overloads | Notes |
| :--- | :--- | :--- | :--- |
| **All** | Returns whether all items in a span match the predicate condition. | 1 | |
| **Any** | Returns whether the source is non-empty, or whether any element matches a predicate. | 2 | |
| **Count** | Counts the number of elements within a span that match a predicate condition. | 2 | |
| **Distinct** | Returns a new span containing distinct elements from the source span. | 2 | |
| **DistinctBy** | Returns distinct elements selected by a key selector, with an optional key comparer. | 2 | Available on all four memory types. A null comparer uses `EqualityComparer<TKey>.Default`. |
| **Except** | Returns a new span containing elements present in one span but not the other. | 1 | |
| **ElementAt** | Returns the element at the specified zero-based index. | 1 | Available on `Memory<T>` and `ReadOnlyMemory<T>`. Throws `ArgumentOutOfRangeException` if the index is out of range. |
| **ElementAtOrDefault** | Returns the element at the index, or `default` if the index is out of range. | 1 | `ReadOnlyMemory<T>` throws `ArgumentOutOfRangeException` for a negative index. |
| **ElementsAt** | Returns a slice of `count` elements starting at `index`, in the same memory type as the receiver. | 1 | Throws `ArgumentOutOfRangeException` if the index is negative or the count is not positive. |
| **First** | Retrieves the first element that matches a predicate or simply the first element. | 2 | Non-predicate overload throws `InvalidOperationException` if empty. Predicate overload throws `ArgumentException` if no match. |
| **FirstOrDefault** | Retrieves the first element that matches a predicate or returns default if none match/empty. | 2 | |
| **Last** | Retrieves the last element that matches a predicate or simply the last element. | 2 | Non-predicate overload throws `InvalidOperationException` if empty. Predicate overload throws `ArgumentException` if no match. |
| **LastOrDefault** | Retrieves the last element that matches a predicate or returns default if none match/empty. | 2 | |
| **Select** | Transforms elements of a span according to a selector function. | 1 | |
| **SelectMany** | Projects each element into a collection and flattens the result into a single array. | 2 | Throws `OverflowException` if results exceed `int.MaxValue`. |
| **Skip** | Returns a new span excluding the specified first number of elements. | 1 | Throws `ArgumentOutOfRangeException` if count is too large. |
| **SkipLast** | Returns a new span excluding the specified last number of elements. | 1 | Throws  `ArgumentOutOfRangeException` if count is too large. |
| **SkipWhile** | Returns a new span starting from the first element for which the predicate returns false. | 1 | |
| **Take** | Returns the first `count` elements of the source as a span. | 1 | Available on `Span<T>` and `ReadOnlySpan<T>`. Throws `ArgumentOutOfRangeException` if count is negative or greater than the length. |
| **TakeWhile** | Returns the leading prefix of elements while `predicate(element, index)` is true. | 1 | Available on `Span<T>` and `ReadOnlySpan<T>`. The predicate receives the element index. |
| **TakeLast** | Returns the last `count` elements of the source as a span. | 1 | Available on `Span<T>` and `ReadOnlySpan<T>`. Throws `ArgumentOutOfRangeException` if count is negative or greater than the length. |
| **Where** | Retrieves all elements of a span that meet the predicate condition. | 1 | |
| **GroupBy** | Groups elements of a span by a specified key. | 1 | |
| **Index** | Returns a collection of `(int Index, TSource Item)` tuples for every element, indexed from zero. | 1 | Immediate version for `Span<T>` and `ReadOnlySpan<T>`. Returns an empty collection for empty input. |
| **IndicesOf** | Gets a collection of indices of all elements that match the target value or predicate. | 2 | |
| **ForEach** | Applies an `Action<T>` or a transforming `Func<T,T>` to each element. | 2 | Available on `ref Span<T>` and `ref Memory<T>`. Throws `InvalidOperationException` if empty. |

### Range Extensions
Extensions for manipulating and retrieving ranges within memory segments.

| Name | Description | Overloads | Notes |
| :--- | :--- | :--- | :--- |
| **GetRange** | Retrieves elements as a span using a `Range`, a start/end pair, an `IEnumerable<int>` of indices, or an `ICollection<int>` of indices. | 4 | The `Range` overload requires .NET 10 or later. |
| **InsertRange** | Inserts a collection of elements at the specified start index into the span. | 1 | |
| **RemoveRange** | Creates a new span excluding items at the specified indices or range. | 3 | The `Range` overload requires .NET 10 or later. |

### Maths Extensions
Numeric operations constrained to `INumber<TNumber>` (.NET 10.0+ only).

| Name | Description | Overloads | Notes |
| :--- | :--- | :--- | :--- |
| **Average** | Calculates the arithmetic average of the numbers in the source. | 1 | Available on all four memory types. |
| **Sum** | Calculates the sum of the numbers in the source. | 1 | Available on all four memory types. |
| **Minimum** | Retrieves the lowest number in the source. | 1 | Available on `Span<T>` and `ReadOnlySpan<T>` only. |
| **Maximum** | Retrieves the highest number in the source. | 1 | Available on `Span<T>` and `ReadOnlySpan<T>` only. |

`Minimum` starts from the first element. `Maximum` starts from zero, so an all-negative source returns zero.
