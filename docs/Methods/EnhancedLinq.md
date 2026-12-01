# EnhancedLinq Methods

Deferred execution extensions run the operation when the sequence is enumerated. LINQ's `Select`, `GroupBy`, and `Where` work this way.

Immediate execution extensions run the operation when you call them. LINQ's `IndexOf`, `Any`, `All`, and `Count` work this way.

## Deferred Execution

| Name | Description | Overloads | Notes |
| :--- | :--- | :--- | :--- |
| AppendRange | Appends a sequence to the end of another sequence. | | |
| PrependRange | Prepends a sequence to the front of another sequence. | 1 | |
| Insert | Inserts a single element at the specified index, returning a new deferred sequence. | 1 | Throws `ArgumentOutOfRangeException` if the index is negative. |
| InsertRange | Inserts a sequence at the specified index, returning a new deferred sequence. | 1 | |
| Exclude | Excludes items in one sequence from another sequence, or those that match a predicate. | | |
| RemoveRange | Removes every element within a sequence of elements from a sequence of elements. | | |
| ElementsAt | Gets the elements in a source sequence at the corresponding sequence of indices. | 3 | The `Range` overload requires .NET 10 or later. |
| IndicesOf | Gets the indices of all elements that match the target value or predicate. | 4 | Also extends `string` with char and substring overloads. |
| FirstNIndicesOf | Gets the first N indices of the specified item, predicate, char, or substring. | | |
| LastNIndicesOf | Gets the last N indices of the specified item, predicate, char, or substring. | | |
| FindDuplicates | Returns a deferred sequence containing only the duplicate elements from the source. | 2 | |
| SplitBy | Splits a sequence on a separator element or whenever a predicate returns true. | 2 | |
| SplitByItemCount | Splits a sequence into sequences of at most the specified number of elements. | 1 | |
| SplitByProcessorCount | Splits a sequence into sequences based on the number of logical processors. | | |
| GenerateNumberRange | Generates a range of numbers starting from the source value, using the specified count and incrementor. | | Generic `INumber<TNumber>` overloads require .NET 10 or later. Earlier targets use `int`. |

### KeyValuePairs

| Name | Description | Overloads | Notes |
| :--- | :--- | :--- | :--- |
| ToKeys | Selects the keys from a sequence of `KeyValuePair<TKey, TValue>`. | | |
| ToValues | Selects the values from a sequence of `KeyValuePair<TKey, TValue>`. | | |

## Immediate Execution

| Name | Description | Overloads | Notes |
| :--- | :--- | :--- | :--- |
| LastIndexOf | Gets the index of the last element that matches a predicate or object. | | |
| LastIndex | Returns the last valid index of a collection, or -1 when it is empty. | 1 | |
| CountAtLeast | Determines if the sequence contains at least the specified number of elements matching a condition. | | |
| CountAtMost | Determines if the sequence contains at most the specified number of elements. | | |
| HasNoMatches | Determines whether a sequence contains no elements that match a predicate. | | |
| ForEach | Performs a specified action on each element of the sequence. | | |
| ContainsDuplicates | Determines whether a sequence contains duplicate instances of an object. | | |
| IndexOf | Returns the index of an element matching a value or predicate, or of a substring in a string. | 3 | The string overload throws `ArgumentException` if either string is null or empty. |
| ElementsAt | Gets the elements in a source sequence at the corresponding list of indices. | 2 | |
| Distinct | Returns distinct elements from a list or an array, with an optional comparer. | 4 | |
| Exclude | Returns a list or array without the given items or items matching a predicate. | 4 | |
| GetRange | Returns the elements from a start index for a specified count, or the elements at a collection of indices. | 2 | |
| RemoveRange | Removes elements at a start index and count, or at a collection of indices. | 3 | Mutates the source list in place. |
| InsertRange | Inserts a sequence of elements starting from the specified index. | 2 | |
| AddRange | Adds the elements of a collection to the end of a list. | 2 | Also extends `IDictionary<TKey, TValue>` and `ConcurrentBag<T>`, listed below. |
| Replace | Replaces all occurrences of an old value within a list with a new value. | | |
| Reverse | Reverses the elements of a list in place, or returns a reversed array, collection, or list. | 4 | Only the `List<T>` overload mutates the source. |
| Take | Returns the first specified number of elements from an array, `IList<T>`, or `ICollection<T>`. | 3 | Throws `ArgumentOutOfRangeException` if the count is negative or greater than the source size. |
| TakeLast | Returns the last specified number of elements from an array, `IList<T>`, or `ICollection<T>`. | 3 | Throws `ArgumentOutOfRangeException` if the count is negative or greater than the source size. |
| GenerateNumberRangeAsArray | Generates an array of TNumber values starting from a specified value and continuing for a specified count. | | Requires .NET 10 or later. |
| GenerateNumberRangeAsList | Generates a list of TNumber values starting from a specified value and continuing for a specified count. | | Requires .NET 10 or later. |

### Collections

| Name | Description | Overloads | Notes |
| :--- | :--- | :--- | :--- |
| AsGroupingCollection | Creates an `IGroupingCollection<TKey, TElement>` from an `IGrouping<TKey, TElement>`. | 1 | |

### Concurrent

| Name | Description | Overloads | Notes |
| :--- | :--- | :--- | :--- |
| GetRange | Retrieves a specified number of elements from a concurrent collection starting from a start index. | 2 | The `Range` overload requires .NET 10 or later. |
| Remove | Removes all occurrences of a specified object from a `ConcurrentBag<T>` and returns a new `ConcurrentBag<T>`. | | |
| RemoveRange | Removes a sequence of elements from a concurrent collection. | 4 | Returns a new collection instead of mutating the source. |
| AddRange | Adds a sequence of elements to a `ConcurrentBag<T>`. | 1 | |
| EnqueueRange | Adds all items of a sequence to a `ConcurrentQueue<T>`. | 1 | |
| TryAddRange | Attempts to add a sequence of elements to an `IProducerConsumerCollection<T>`. | 1 | Returns `bool`. |

### Dictionary

| Name | Description | Overloads | Notes |
| :--- | :--- | :--- | :--- |
| GetKeyByValue | Gets the key associated with the specified value from an `IDictionary<TKey, TValue>`. | | |
| GetKeysByValue | Returns all keys whose value equals the specified value. | 1 | |
| TryAddRange | Attempts to add a range of elements to a dictionary. | 2 | |
| AddRange | Adds the elements of a collection to a dictionary. | 2 | |
