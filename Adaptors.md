
> Note that the declarations below have been simplified for documentation purposes.
>
> * Adaptor functions take ownership of the sequences that are passed to them, and are documented below as taking such parameters by value. In actuality, lvalues of non-`trivially_copyable` types are rejected: if you want to pass a copy of a non-trivial sequence to an adaptor, make an explicit copy at the call site with e.g. `flux::copy()` or C++23 `auto{}`.
> * Except where noted, adaptor functions are implemented using function objects, not function templates.
> * Template parameters marked `/*not deduced*/` must be supplied by the caller; all other template parameters are deduced
> * Except where noted, all functions are `constexpr`.


<!--
Doc template, copy-and-paste to the appropriate place and then fill in

# `fn_name` #

```cpp
/* signature goes here */
```

Description goes here

**Parameters:**
 * `seq`: A sequence
 * `more`: Another param

**Return value:**
 * Description goes here

**Example:**

```cpp
/* Quick demonstration of how to use the function */
```

**See also:**
 * [`std::ranges::fn_name()`] + github link
 * Other flux functions

-->

# `adjacent` #

```cpp
template <distance_t N /*not deduced*/>
    requires (N > 0)
auto adjacent(multipass_sequence auto seq) -> multipass_sequence auto;
```

Given a compile-time size `N` and a multipass sequence `seq`, returns a new sequence which yields sliding windows of size `N` as an `N`-tuple of elements of `seq`. If `seq` has fewer than `N` elements, the adapted sequence will be empty.

The returned sequence is always a `multipass_sequence`. It is also
 * bidirectional when `seq` is bidirectional
 * random-access when `seq` is random-access
 * sized when `seq` is sized
 * bounded when `seq` is *both* bounded and bidirectional

The `slide()` adaptor is similar to `adjacent()`, but takes its window size as a run-time rather than a compile-time parameter, and returns length-`n` subsequences rather than tuples.

Equivalent to

```cpp
zip(seq, drop(seq, 1), drop(seq, 2), ..., drop(seq, N-1));
```

**Template parameters:**
 * `N`: The size of the sliding windows. Must be greater than zero.

**Parameters:**
 * `seq`: A multipass sequence

**Return value:**
 * A sequence adaptor whose element type is `std::tuple` of size `N`, or `std::pair` if `N == 2`.

**Example:**

```cpp
std::vector vec{1, 2, 3, 4, 5};

flux::sequence auto adj = flux::adjacent<3>(std::move(vec));

for (auto [a, b, c] : adj) {
    std::cout << a << ' ' << b << ' ' << c << '\n';
}
// prints
// [1 2 3]
// [2 3 4]
// [3 4 5]
```

**See also:**
 * [`std::views::adjacent`](https://en.cppreference.com/w/cpp/ranges/adjacent_view)
 * [`flux::adjacent_map`](#adjacent_map)
 * [`flux::pairwise`](#pairwise)
 * [`flux::slide`](#slide)


# `adjacent_map` #

```cpp
template <distance_t N /*not deduced*/,
          multipass_sequence Seq, typename Func>
    requires (N > 0) && /*see below*/
auto adjacent_map(Seq seq, Func func) -> multipass_sequence auto;
```

Given a compile-time size `N` and an `N-ary` function `func`, returns a sequence adaptor whose elements are the result of calling `func` with the `N` elements of a sliding window over `seq`. If `seq` contains fewer than `N` elements, the resulting adapted sequence will be empty.

The returned sequence is always a `multipass_sequence`. It is also
 * bidirectional when `seq` is bidirectional
 * random-access when `seq` is random-access
 * sized when `seq` is sized
 * bounded when `seq` is *both* bounded and bidirectional

Equivalent to

```cpp
adjacent<N>(seq).map([&func](auto tuple) {
    return std::apply(func, std::move(tuple));
});
```

but avoids forming the intermediate tuple.

**Template parameters:**
 * `N`: The size of the sliding windows. Must be greater than zero.

**Requires:**
 * `std::regular_invocable<Func&, REPEAT<N>(element_t<Seq>)...>`, where `REPEAT<N>(T)` indicates `N` parameters of type `T`.

**Parameters:**
 * `seq`: A multipass sequence
 * `func`: An `N`-ary function which will be applied to windows of elements of `seq`.

**Return value:**
 * A sequence adaptor whose element type is `std::tuple` of size `N`, or `std::pair` if `N == 2`.

**Example:**

```cpp
std::vector vec{1, 2, 3, 4, 5};

auto tuple_sum = [](auto... args) { return (args + ...); };

auto sums = flux::adjacent_map<3>(std::move(vec), tuple_sum);

sums.write_to(std::cout); // prints [6, 9, 12]
```

**See also:**
 * [`std::views::adjacent_transform`](https://en.cppreference.com/w/cpp/ranges/adjacent_transform_view)
 * [`flux::adjacent`](#adjacent)
 * [`flux::pairwise_map`](#pairwise_map)

# `cache_last` #

```cpp
template <sequence Seq>
    requires bounded_sequence<Seq> ||
        (multipass_sequence<Seq> && not infinite_sequence<Seq>>)
auto cache_last(Seq seq) -> sequence auto;
```

The `cache_last` function is used to turn a non-bounded sequence into a `bounded_sequence`. The first time `last()` is called on the returned adaptor, it iterates through the sequence until it finds the cursor for which `is_last()` is true and caches it. It then returns the cached cursor on each subsequent call to `last()`. The returned sequence retains all the capabilities of the source sequence (bidirectional, random-access etc) in addition to being bounded, but is never const-iterable.

If passed a sequence which is already bounded, `cache_last(seq)` just returns its argument.

**Parameters:**
 * `seq`: A sequence, must be multipass if not already bounded.

**Return value:**
 * A new sequence yielding the same elements as `seq`

**Example:**

```cpp
std::array arr{1, 2, 3, 4, 5, 6, 7, 8, 9, 10};

flux::from(arr)
    .take_while([](int i) { return i <= 5; }) // not bounded
    .cache_last()
    .inplace_reverse(); // requires bounded

assert(flux::equal(arr, std::array{5, 4, 3, 2, 1, 6, 7, 8, 9, 10}));
```

**See also:**


# `cartesian_product` #

```cpp
auto cartesian_product(sequence auto seq0, multipass_sequence auto... seqs) -> sequence auto;
```

Takes a pack of one or more sequences and returns a sequence whose element type is a tuple of the [*cartesian product*](https://en.wikipedia.org/wiki/Cartesian_product) of the elements of the source sequences. The total number of elements in the returned sequence is the product of the numbers of elements in the source sequences. All of the source sequences except the first must be multipass.

The returned sequence is:
 * multipass if the first source sequence is multipass
 * bidirectional if all source sequences are bidirectional and bounded
 * random-access if all source sequences are random-access and bounded
 * bounded if the *first* source sequence is bounded
 * sized if all source sequences are sized

**Parameters:**
 * `seq0`: A sequence, may be single-pass
 * `seqs...`: A pack of zero or more multipass sequences

**Return value:**
 * A new sequence yielding the cartesian product of the elements of the source sequences

**Example:**

```cpp
std::array<int, 2> arr{100, 200};
std::vector<float> vec{10.0f, 20.0f};
std::list<std::string> list{"1", "2"};

auto prod = flux::cartesian_product(arr, vec, list);

assert(prod.size() == 2 * 2 * 2);

assert(flux::equal(prod, std::vector<std::tuple<int, float, std::string>>{
    {100, 10.0f, "1"}, {100, 10.0f, "2"},
    {100, 20.0f, "1"}, {100, 20.0f, "2"},
    {200, 10.0f, "1"}, {200, 10.0f, "2"},
    {200, 20.0f, "1"}, {200, 20.0f, "2"},
}));
```

**See also:**
 * [`flux::cartesian_product_with()`](#cartesian_product_with)

# `cartesian_product_with` #

```cpp
template <typename Func, sequence Seq0, multipass_sequence... Seqs>
    requires std::regular_invocable<Func&, element_t<Seq0>, element_t<Seqs>...>
auto cartesian_product_with(Func func, Seq0 seq0, Seqs... seqs) -> sequence auto;
```

Takes `N` sequences and an `N`-ary function `func`, and returns the result of calling `func` with every combination of elements of the source sequences.

> Note that because this function takes a variadic number of sequences, `func` appears as the *first* parameter: that is, the argument order is different to most other adaptor functions.

The returned sequence is:
 * multipass if the first source sequence is multipass
 * bidirectional if all source sequences are bidirectional and bounded
 * random-access if all source sequences are random-access and bounded
 * bounded if the *first* source sequence is bounded
 * sized if all source sequences are sized

Equivalent to

```cpp
cartesian_product(seq0, seqs...).map([&func](auto tuple) {
    return std::apply(func, std::move(tuple));
});
```

but avoids forming the intermediate tuple.

**Parameters:**
 * `func`: An `N`-ary function, where `N` is `(1 + sizeof...(seqs))`.
 * `seq0`: A sequence, may be single-pass
 * `seqs...`: A pack of zero or more multipass sequences

**Return value:**
 * A new sequence yielding the result of `func` applied the cartesian product of the elements of the source sequences

**Example:**

```cpp
auto sum = [](auto... args) { return (args + ...); };

auto arr = std::array{100, 200};
auto vec = std::vector{1, 2, 3};

auto prod = flux::cartesian_product_with(sum, arr, vec);

prod.write_to(std::cout); // prints [101, 102, 103, 201, 202, 203]
```

**See also:**
 * [`flux::cartesian_product()`](#cartesian_product)

# `chain` #

```cpp
template <sequence Seq0, sequence... Seqs>
    requires /* see below */
auto chain(Seq0 seq0, Seqs... seqs) -> sequence auto;
```

Takes a pack of one or more sequences and returns a new sequence adaptor which acts as the concatenation of all of the source sequences. The element type of the resulting sequence is the common reference type of the element types of the source sequences, and the value type is the common type of the value types of the sources.

The returned adaptor is
 * A `multipass_sequence` if all source sequences are multipass
 * A `bidirectional_sequence` if all source sequences are bidirectional and bounded
 * A `random_access_sequence` if all source sequences are random-access and bounded
 * A `bounded_sequence` if the *last* source sequence is bounded
 * A `sized_sequence` if all source sequences are sized

**Requires:**
 * `std::common_reference_t<element_t<Seq0>, element_t<Seqs>...>` is valid, and the element type of every source sequence is convertible to this type
 * `std::common_type_t<value_t<Seq0>, value_t<Seqs>...>` is valid, and the value type of every source sequence is convertible to this type

**Parameters:**
 * `seq0`: The first sequence to concatenate
 * `seqs...`: Zero or more further sequences to concatenate

**Return value:**
 * A new sequence which acts as the concatenation of all the source sequences.

**Example:**

```cpp
std::vector vec{1, 2, 3};
std::list list{4, 5, 6};
std::array arr{7, 8, 9};

auto chained = flux::chain(vec, list, arr);

auto sz = chained.size(); // Okay, all sources are sized
assert(sz == 9);

chained.write_to(std::cout); // Prints [1, 2, 3, 4, 5, 6, 7, 8, 9]
```

**See also:**
 * [`flux::flatten()`](#flatten)

# `chunk` #

```cpp
auto chunk(sequence auto seq, std::integral auto chunk_sz) -> sequence auto;
```

Returns a new sequence which yields non-overlapping subsequences ("chunks") of size `chunk_sz`. The last chunk may have fewer than `chunk_sz` elements.

The returned sequence will be multipass, bidirectional, random-access and sized when `seq` models the respective concepts. It is bounded when `seq` is bounded and either multipass (only) or both bidirectional and sized.

**Parameters:**
 * `seq`: A sequence to be chunked
 * `chunk_sz`: The size of each chunk. Must be greater than zero.

**Return value:**
 * A new sequence which returns subsequences of `seq`

**Example:**

```cpp
std::vector vec{1, 2, 3, 4, 5, 6, 7, 8, 9, 10};

auto chunked = flux::chunk(std::move(vec), 3);

for (auto chunk : chunked) {
    flux::write_to(chunk, std::cout);
    std::cout << std::endl;
}
// prints
// [1, 2, 3]
// [4, 5, 6]
// [7, 8, 9]
// [10]
```

**See also:**
 * [`std::views::chunk()`](https://en.cppreference.com/w/cpp/ranges/chunk_view)
 * [`flux::chunk_by()`](#chunk_by)

# `drop` #

```cpp
auto drop(sequence auto seq, std::integral auto count) -> sequence auto;
```

Returns a new sequence which skips the first `count` elements of `seq`. If `seq` contains fewer than `count` elements, the resulting sequence will be empty. The returned sequence retains the capabilities of `seq`, all the way up to `contiguous_sequence`.

**Parameters:**
 * `seq`: A sequence
 * `count`: The number of elements to drop. A negative value is treated as equivalent to dropping zero elements.

**Return value:**
 * A new sequence which skips over the first `count` elements of `seq`.

**Example:**

```cpp
std::vector<int> vec{1, 2, 3, 4, 5, 6, 7, 8, 9, 10};

auto dropped = flux::drop(vec, 3);

dropped.write_to(std::cout); // Prints [4, 5, 6, 7, 8, 9, 10]
```

**See also:**
 * [`std::views::drop()`](https://en.cppreference.com/w/cpp/ranges/drop_view)
 * [`flux::drop_while()`](#drop_while)

# `drop_while` #

```cpp
template <sequence Seq, typename Pred>
    requires std::predicate<Pred&, element_t<Seq>>
auto drop_while(Seq seq, Pred pred) -> sequence auto;
```

Returns an adaptor which skips elements from the front of the `seq` as long as `pred` returns `true`. Once `pred` returns false, the adaptor has done its job and the rest of the elements will be returned as normal.

**Parameters:**
 * `seq`: A sequence
 * `pred`: A unary predicate accepting `element_t<Seq>`

**Return value:**
 * A new sequence which skips elements from the front of `seq` for as long as `pred` returns `true`.

**Example:**

```cpp
std::vector<int> vec{1, 2, 3, 4, 5, 6, 7, 8, 9, 10};

auto dropped = flux::drop_while(vec, [](int i) { return i < 5; });

dropped.write_to(std::cout); // Skips 1, 2, 3, 4
                             // Prints [5, 6, 7, 8, 9, 10]
```

**See also:**
 * [`std::views::drop_while()`](https://en.cppreference.com/w/cpp/ranges/drop_while_view)
 * [`flux::drop()`](#drop)


# `filter` #

```cpp
template <sequence Seq, typename Pred>
    requires std::predicate<Pred&, element_t<Seq>&>
auto filter(Seq seq, Pred pred) -> sequence auto;
```

Returns an adapted sequence whose elements are those elements of the source sequence for which `pred` returns true.

The returned sequence is a `multipass_sequence` if `seq` is multipass, `bidirectional` if `seq` is bidirectional, and `bounded` if `seq` is bounded.

Equivalent to `std::views::filter`.

```cpp
std::vector<int> vec{1, 2, 3, 4, 5, 6, 7, 8, 9, 10};

auto filtered = flux::filter(vec, [](int i) { return i % 2 == 0; });

filtered.write_to(std::cout); // Prints [2, 4, 6, 8, 10]
```

# `map` #

```cpp
template <sequence Seq, typename Func>
    requires std::regular_invocable<Func&, element_t<Seq>>
auto map(Seq seq, Func func) -> sequence auto;
```

Returns a sequence adaptor which calls `func` on the underlying sequence's element whenever it is read from. The returned sequence retains all the capabilities of the source sequence, up to random-access (that is, the returned sequence is never a `contiguous_sequence`).

Equivalent to `std::views::transform`.

```cpp
std::vector<int> vec{1, 2, 3, 4, 5};

auto mapped = flux::map(vec, [](int i) { return 1.1 * i; });

mapped.write_to(std::cout); // Prints [1.1, 2.2, 3.3, 4.4, 5.5]
```

# `reverse` #

```cpp
template <bidirectional_sequence Seq>
    requires bounded_sequence<Seq>
auto reverse(Seq seq) -> bidirectional_sequence auto;
```

Returns a sequence adaptor which iterates through the elements of `seq` in reverse order. The returned adaptor is random_access if `Seq` is a `random_access_sequence`, and a sized if `Seq` is a `sized_sequence`.

Equivalent to `std::views::reverse`.

```cpp
std::vector<int> vec{1, 2, 3, 4, 5};

auto reversed = flux::reverse(vec);

reversed.write_to(std::cout); // Prints [5, 4, 3, 2, 1]
```

# `split` #

```cpp
template <multipass_sequence Seq, multipass_sequence Pattern>
    requires std::equality_comparable_with<element_t<Seq>, element_t<Pattern>>
auto split(Seq seq, Pattern pattern) -> sequence auto;

template <multipass_sequence Seq>
auto split(Seq seq, value_t<Seq> delim) -> sequence auto;
```

Equivalent to `std::views::split`.

```cpp
using std::string_view_literals;

auto str = "The quick brown fox"sv;
auto pattern = " "sv;

// Overload 1
auto seq = flux::split(str, pattern);
assert(flux::equal(seq, std::array{"The"sv, "quick"sv, "brown"sv, "fox"sv));

// Overload 2
auto seq2 = flux::split(str, ' ');
assert(flux::equal(seq2, std::array{"The"sv, "quick"sv, "brown"sv, "fox"sv}));
```

# `take` #

```cpp
auto take(sequence auto seq, std::integral auto count) -> sequence auto;
```

Returns a sequence adaptor which returns at most `count` elements from the underlying sequence.

Equivalent to `std::views::take`;

```cpp
std::vector<int> vec{1, 2, 3, 4, 5};

flux::take(vec, 3).write_to(std::cout); // Prints [1, 2, 3]
```

# `take_while` #

```cpp
template <sequence Seq, typename Pred>
    requires std::predicate<Pred&, element_t<Seq>>
auto take_while(Seq seq, Pred pred) -> sequence auto;
```

Equivalent to `std::views::take_while`.

```cpp
std::vector<int> vec{1, 2, 3, 4, 5, 6, 7, 8, 9, 10};

auto taken = flux::take_while(vec, [](int i) { return i < 6; ));

taken.write_to(std::cout); // Prints [1, 2, 3, 4, 5]
```

# `zip` #

```cpp
template <sequence... Seqs>
auto zip(Seqs... seqs) -> sequence auto;
```

Given one or more sequences, `zip` returns an adaptor which iterates the underlying sequences in lock-step, returning a pair or tuple of elements from the underlying sequences when read. The adapted sequence is exhausted when any of the underlying sequences is exhausted.

The element type of the returned adaptor is `std::pair<element_t<Seqs>...>` if exactly two sequences are passed, and `std::tuple<element_t<Seqs>...>` otherwise.

The returned sequence is:
 * multipass if every underlying sequence is multipass
 * bidirectional if every underlying sequence is bidirectional
 * random-access if every underlying sequence is random-access
 * bounded if every underlying sequence is sized and random-access
 * sized if every underlying sequence is sized
 * infinite if every underlying sequence is infinite

If no arguments are passed (i.e. `sizeof...(Seqs) == 0`), equivalent to `flux::empty<std::tuple<>>`.

Equivalent to `std::views::zip`

```cpp
std::vector<int> vec1{1, 2, 3, 4, 5};
std::vector<std::string> vec2{"a", "b", "c"};
std::list<float> list{1.1, 2.2, 3.3, 4.4, 5.5};

auto zipped = flux::zip(vec1, vec2, list);

for (auto const& [i, s, f] : zipped.view()) {
    std::cout << i << ' ' << s << ' ' << f << \n';
}
/* Prints
   1 a 1.1
   2 b 2.2
   3 c 3.3
*/
```

