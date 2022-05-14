
# Sequence adaptors #

## `bounds_checked` ##

```cpp
template <adaptable_sequence Seq>
auto bounds_checked(Seq&& seq) -> sequence auto;
```

Wraps the given sequence, returning a new adaptor which performs bounds checking when incrementing, decrementing or reading via an index. If a bounds check fails, throws an exception of type `std::out_of_bounds`. The returned sequence retains all the capabilities (random-access, sized etc) of the source sequence.

```cpp
std::vector<int> vec{1, 2, 3};

auto checked = flux::bounds_checked(vec);

auto idx = checked.first(); // Okay
int val = checked[idx]; // Okay, in-bounds

idx = checked.last(); // Okay, past-the-end index
try {
    val = checked[idx]; // Error, out of bounds
} catch(...) {}

idx = checked.first(); // Okay

try {
    checked.dec(idx); // Error, decrement causes out-of-bounds index
} catch(...) {}
```

## `chain` ##

```cpp
template <adaptable_sequence... Seqs>
    requires // see below
auto chain(Seqs&&... seqs) -> sequence auto;
```

Takes a pack of one or more sequences and returns a new sequence adaptor which acts as the concatenation of all of the source sequences.

Requires:
 * The source sequences have a common reference type to which their element types are convertible. This is the element type of the returned adaptor
 * The source sequences have a common type to which their value types are convertible. This is the value type of the returned adaptor.

The returned adaptor is
 * A `multipass_sequence` if all source sequences are multipass
 * A `bidirectional_sequence` if all source sequences are bidirectional and bounded
 * A `random_access_sequence` if all source sequences are random-access and bounded
 * A `bounded_sequence` if the *last* source sequence is bounded
 * A `sized_sequence` if all source sequences are sized

```cpp
std::vector vec{1, 2, 3};
std::list list{4, 5, 6};
std::array arr{7, 8, 9};

auto chained = flux::chain(vec, list, arr);

auto sz = chained.size(); // Okay, all sources are sized
assert(sz == 9);

chained.write_to(std::cout); // Prints [1, 2, 3, 4, 5, 6, 7, 8, 9]
```

## `drop` ##

```cpp
template <adaptable_sequence Seq>
auto drop(Seq&& seq, distance_t<Seq> count) -> sequence auto;
```

If `seq` is random-access, returns a subsequence starting `count` elements from the front. Otherwise, returns an adaptor which skips the first `count` elements of `seq`.

Equivalent to `std::views::drop`.

```cpp
std::vector<int> vec{1, 2, 3, 4, 5, 6, 7, 8, 9, 10};

auto dropped = flux::drop(vec, 3);

dropped.write_to(std::cout); // Prints [4, 5, 6, 7, 8, 9, 10]
```

## `drop_while` ##

```cpp
template <adaptable_sequence Seq, typename Pred>
    requires std::predicate<Pred&, element_t<Seq>>
auto drop_while(Seq&& seq, Pred pred) -> sequence auto;
```

Returns an adaptor which skips element from the front of the sequence as long as `pred` returns `true`. Once `pred` returns false, the adaptor has done its job and the rest of the elements will be returned as normal.

Equivalent to `std::views::drop`.

```cpp
std::vector<int> vec{1, 2, 3, 4, 5, 6, 7, 8, 9, 10};

auto dropped = flux::drop_while(vec, [](int i) { return i < 5; });

dropped.write_to(std::cout); // Skips 1, 2, 3, 4
                             // Prints [5, 6, 7, 8, 9, 10]
```


## `filter` ##

```cpp
template <adaptable_sequence Seq, typename Pred>
    requires std::predicate<Pred&, element_t<Seq>&>
auto filter(Seq&& seq, Pred pred) -> sequence auto;
```

Returns an adapted sequence whose elements are those elements of the source sequence for which `pred` returns true.

The returned sequence is a `multipass_sequence` if `seq` is multipass, `bidirectional` if `seq` is bidirectional, and `bounded` if `seq` is bounded.

Equivalent to `std::views::filter`.

```cpp
std::vector<int> vec{1, 2, 3, 4, 5, 6, 7, 8, 9, 10};

auto filtered = flux::filter(vec, [](int i) { return i % 2 == 0; });

filtered.write_to(std::cout); // Prints [2, 4, 6, 8, 10]
```

## `map` ##

```cpp
template <adaptable_sequence Seq, typename Func>
    requires std::regular_invocable<Func&, element_t<Seq>>
auto map(Seq&& seq, Func func) -> sequence auto;
```

Returns a sequence adaptor which calls `func` on the underlying sequence's element whenever it is read from. The returned sequence retains all the capabilities of the source sequence, up to random-access (that is, the returned sequence is never a `contiguous_sequence`).

Equivalent to `std::views::transform`.

```cpp
std::vector<int> vec{1, 2, 3, 4, 5};

auto mapped = flux::map(vec, [](int i) { return 1.1 * i; });

mapped.write_to(std::cout); // Prints [1.1, 2.2, 3.3, 4.4, 5.5]
```



# Sequence operations #

## `all` ##

```cpp
template <sequence Seq, typename Pred>
    requires predicate_for<Pred, Seq>
auto all(Seq&& seq, Pred pred) -> bool; // takes projection
```

Takes a `sequence` and a predicate, and returns `true` if every element of the sequence satisfies the predicate. This algorithm is short-circuiting: it will stop iterating (returning `false`) as soon as it finds an element which does not satisfy the predicate.

Equivalent to `std::all_of()`.

```cpp
std::vector<int> vec{1, 2, 3, 4, 5};

bool b = flux::all(vec, [](int i) { return i < 10; }); 
assert(b == true);
```

## `any` ##

```cpp
template <sequence Seq, typename Pred>
    requires predicate_for<Pred, Seq>
auto any(Seq&& seq, Pred pred) -> bool; // takes projection
```

Takes a `sequence` and a predicate, and returns `true` if any element in the sequence satifies the predicate. This algorithm is short-circuiting: it will stop iterating (returning `true`) as soon as it has found a satisfactory element.

Equivalent to `std::any_of()`.

```cpp
std::vector<int> vec{1, 2, 3, 4, 5}

bool b = flux::any(vec, [](int i) { return i == 3; });
assert(b == true);
```

