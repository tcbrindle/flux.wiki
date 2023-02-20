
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
 * [`std::views::adjacent`](https://en.cppreference.com/w/cpp/ranges/adjacent_view) (C++23)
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
 * `std::regular_invocable<Func&, REPEAT<N>(element_t<Seq>)...>`, where `REPEAT<N>(T)` indicates `N` parameters of type `T`
 * `std::invoke_result_t<Func&, REPEAT<N>(element_t<Seq>)...>` is not `void`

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
 * [`std::views::adjacent_transform`](https://en.cppreference.com/w/cpp/ranges/adjacent_transform_view) (C++23)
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
 * A new sequence which yields subsequences of `seq`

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
 * [`std::views::chunk()`](https://en.cppreference.com/w/cpp/ranges/chunk_view) (C++23)
 * [`flux::chunk_by()`](#chunk_by)

# `chunk_by` #

```cpp
template <multipass_sequence Seq, typename Pred>
    requires std::predicate<Pred, element_t<Seq>, element_t<Seq>>
auto chunk_by(Seq seq, Pred pred) -> multipass_sequence auto
```

Takes a multipass sequence and a binary predicate, and returns an adaptor that splits `seq` into non-overlapping subsequences ("chunks"). The adaptor compares consecutive pairs of elements from the underlying sequence, and starts a new chunk when `pred` returns `false`.

The returned adaptor is always a `multipass_sequence`. It is also be a `bidirectional_sequence` and a `bounded_sequence` when the underlying sequence models these concepts.

**Parameters:**
 * `seq`: A sequence to be chunked
 * `pred`: A binary predicate comparing elements of `seq`. Will start a new chunk when `pred` returns `false`.

**Return value:**
 * A new sequence which yields subsequences of `seq`

**Example:**

```cpp
auto vec = std::vector{1, 2, 3, 1, 2, 3, 3, 3, 1, 2, 3};

// split vec into chunks, starting a new chunk when consective elements are not less-than
auto chunked = flux::chunk_by(std::move(vec), std::less<>{});

chunked.write_to(std::cout);
// prints [[1, 2, 3], [1, 2, 3], [3], [3], [1, 2, 3]]
```

**See also:**
 * [`std::views::chunk_by()`](https://en.cppreference.com/w/cpp/ranges/chunk_by_view) (C++23)
 * [`flux::chunk()`](#chunk)
 * [`flux::split()`](#split)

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
    requires std::predicate<Pred, element_t<Seq>&>
auto filter(Seq seq, Pred pred) -> sequence auto;
```

Returns an adapted sequence whose elements are those elements of the source sequence for which `pred` returns true.

The returned adaptor models `multipass_sequence`, `bidirectional_sequence` and `bounded_sequence` when `Seq` models these concepts.

**Parameters:**
 * seq: A sequence to be filtered
 * pred: A unary predicate accepting `seq`'s element type. Elements for which `pred` returns `false` are dropped from the adapted sequence

**Return value:**
 * A sequence adaptor which yields those elements of `seq` for which `pred` returns `true`.

**Example:**

```cpp
std::vector<int> vec{1, 2, 3, 4, 5, 6, 7, 8, 9, 10};

auto filtered = flux::filter(vec, [](int i) { return i % 2 == 0; });

filtered.write_to(std::cout); // Prints [2, 4, 6, 8, 10]
```

**See also:**
 * [`std::views::filter()`](https://en.cppreference.com/w/cpp/ranges/filter_view)

# `flatten` #

```cpp
template <sequence Seq>
    requires sequence<element_t<Seq>>
auto flatten(Seq seq) -> sequence auto;
```

Takes a sequence-of-sequences and returns a new sequence whose elements are the logical concatenation of the elements of the inner sequences, effectively "flattening" one level of a nested structure.

The returned sequence is single-pass only unless both of the following are true:

 * `Seq` is a `multipass_sequence`
 * `element_t<Seq>` is an lvalue reference to a `multipass_sequence`

In this case, the returned sequence will be multipass, and will be bounded if `Seq` is bounded. It will also be a `bidirectional_sequence` if both `Seq` and `element_t<Seq>` are `bidirectional_sequence`s.



**Parameters:**
 * `seq`: A sequence-of-sequences to be flattened

**Return value:**
 * An adapted sequence which yields the elements from the inner sequences of `seq`.

**Example:**

```cpp
{
    std::vector<std::vector<int>> vec_of_vecs{
        {1, 2, 3},
        {4, 5, 6},
        {7, 8, 9}
    };

    auto flattened = flux::flatten(std::move(vec));

    assert(flux::equal(flattened, std::array{1, 2, 3, 4, 5, 6, 7, 8, 9}));

    // The "outer" vector-of-vectors and the "inner" vector<int>s are
    // both bidir and bounded, so the adapted sequence is bidir and bounded
    auto flattened_then_reversed = flux::reverse(std::move(flattened));

    assert(flux::equal(flattened_then_reversed,
                       std::array{9, 8, 7, 6, 5, 4, 3, 2, 1}));
}

{
    std::vector lengths{1, 2, 3};

    auto generate_strings = flux::map(std::move(lengths), [](int len) {
        return std::string(len, 'a');
    });

    // generate_strings is a random-access sequence whose inner sequence type
    // (std::string) is also a random-access sequence.
    using G = decltype(generate_strings);
    static_assert(flux::random_access_sequence<G>);
    static_assert(flux::random_access_sequence<element_t<G>>);

    // However, because the inner type is an rvalue (the strings are generated
    // "on the fly"), the flattened sequence is single-pass only
    auto flattened = flux::flatten(std::move(generate_strings));

    static_assert(not flux::multipass_sequence<decltype(flattened)>);

    auto out = flattened.to<std::string>();

    assert(out == "aaaaaa");
}
```

**See also:**
 * [`std::views::join()`](https://en.cppreference.com/w/cpp/ranges/join_view)
 * [`flux::chain()`](#chain)

# `map` #

```cpp
template <sequence Seq, typename Func>
    requires std::regular_invocable<Func&, element_t<Seq>> &&
             /*can-reference*/(std::invoke_result_t<Func&, element_t<Seq>>)
auto map(Seq seq, Func func) -> sequence auto;
```

Returns a sequence adaptor which calls `func` on the underlying sequence's element whenever it is read from. This takes a sequence of `T`s and transforms it into a sequence of `U`s, where `U` is the return type of `func`.

The returned sequence retains all the capabilities of the source sequence, up to random-access (that is, the returned sequence is never a `contiguous_sequence`).

**Parameters:**
 * `seq`: A sequence
 * `func`: A unary callable accepting `element_t<Seq>`. The element type of the adapted sequence will be the return type of `func`, which must not be `void`.

**Return value:**
 * A sequence yielding elements of type `M`, where `M` is the return type of `func`.

**Example:**

```cpp
std::vector<int> vec{1, 2, 3, 4, 5};

auto mapped = flux::map(std::move(vec), [](int i) { return 1.1 * i; });

mapped.write_to(std::cout); // Prints [1.1, 2.2, 3.3, 4.4, 5.5]
```

**See also:**
 * [`std::views::transform()`](https://en.cppreference.com/w/cpp/ranges/transform_view)

# `pairwise` #

```cpp
auto pairwise(multipass_sequence auto seq) -> multipass_sequence auto;
```

Returns an adaptor which yields pairs of elements of `seq`. It is an alias for `adjacent<2>`: see [its documentation](#adjacent) for more details.

**Parameters:**
 * `seq`: A multipass sequence

**Return value:**
 * A sequence yielding pairs of elements of `seq`

**Example:**

```cpp
std::array arr{1, 2, 3, 4, 5};

for (auto [a, b] : flux::pairwise(arr)) {
    std::cout << a << ' ' << b << '\n'
}
// Prints:
// 1 2
// 2 3
// 3 4
// 4 5
```

**See also:**
 * [`std::views::pairwise()`](https://en.cppreference.com/w/cpp/ranges/adjacent_view) (C++23)
 * [`flux::adjacent<N>()`](#adjacent)
 * [`flux::pairwise_map()`](#pairwise_map)

# `pairwise_map()` #

```cpp
template <multipass_sequence Seq, typename Func>
    requires std::regular_invocable<Func&, element_t<Seq>, element_t<Seq>> &&
             /*can-reference*/<std::invoke_result_t<Func&, element_t<Seq>, element_t<Seq>>>
auto pairwise_map(Seq seq, Func func) -> multipass_sequence auto;
```

Returns an adaptor which yields the result of `func` applied to pairs of elements of `seq`. It is an alias for `adjacent_map<2>()`: see [its documentation](#adjacent_map) for more details.

**Parameters:**
 * `seq`: A multipass sequence
 * `func`: A callable accepting two parameters each of type `element_t<Seq>`

**Return value:**
 * A sequence whose elements are the result of applying `func` to consecutive pairs of elements of `seq`

**Example:**

```cpp
auto pair_sum = [](auto pair) { return pair.first + pair.second; };

auto seq = flux::pairwise_map(std::array{1, 2, 3, 4, 5}, pair_sum);

assert(flux::equal(seq, std::array{3, 5, 7, 9}));
```

**See also:**
 * [`std::views::pairwise_transform()`](https://en.cppreference.com/w/cpp/ranges/adjacent_transform_view) (C++23)
 * [`flux::adjacent_map<N>()`](#adjacent_map)
 * [`flux::pairwise()`](#pairwise)

# `reverse` #

```cpp
template <bidirectional_sequence Seq>
    requires bounded_sequence<Seq>
auto reverse(Seq seq) -> bidirectional_sequence auto;
```

Returns a sequence adaptor which iterates through the elements of `seq` in reverse order.

The returned adaptor is always bounded and bidirectional. It is additionally a `random_access_sequence` and a `sized_sequence` when `Seq` models these concepts.

**Parameters:**
 * `seq`: A bidirectional, bounded sequence to be iterated in reverse order

**Return value:**
 * An adaptor which yields the elements of `seq` in reverse order

**Example:**

```cpp
std::array arr{1, 2, 3, 4, 5};

auto reversed = flux::reverse(arr);

reversed.write_to(std::cout); // Prints [5, 4, 3, 2, 1]
```

**See also:**
 * [`std::views::reverse()`](https://en.cppreference.com/w/cpp/ranges/reverse_view)

# `slide` #

```cpp
auto slide(multipass_sequence auto seq, std::integral auto win_sz) -> multipass_sequence auto;
```

Returns a new sequence whose Nth element is a subsequence starting from element N of `seq` and containing `win_sz` elements. That is, the returned adaptor passes a *sliding window* of size `win_sz` over `seq`.

The returned sequence is always multipass. It is additionally bidirectional, random-access, bounded and sized when `decltype(seq)` models the respective concepts.

The `adjacent<N>()` adaptor is similar to `slide()`, but takes its window size as a template parameter and returns N-tuples of elements of the input rather than subsequences.

**Parameters:**
 * `seq`: A multipass sequence
 * `win_sz`: The size of the sliding window

**Return value:**
 * A sequence adaptor yielding `win_sz`-length subsequences of `seq`

**Example:**

```cpp
{
    std::array arr{1, 2, 3, 4, 5};

    for (flux::sequence auto win : flux::slide(arr, 3)) {
        flux::write_to(win, std::cout);
        std::cout << std::endl;
    }
    // Prints:
    // [1, 2, 3]
    // [2, 3, 4]
    // [3, 4, 5]
}

{
    flux::slide(std::array{1, 2, 3, 4, 5}, 3) // windows of size 3
       .map(flux::sum)                        // sum each window
       .write_to(std::cout);                  // print the result

    // Prints [6, 9, 12]
}
```

**See also:**
 * [`std::views::slide()`](https://en.cppreference.com/w/cpp/ranges/slide_view) (C++23)
 * [`flux::adjacent<N>()`](#adjacent)

# `stride` #

```cpp
auto stride(sequence auto seq, std::integral auto stride_len) -> sequence auto;
```

Returns an adaptor which advances through the underlying sequence by `stride_len` places at a time.

The first element of the adapted sequence is the first element of `seq`: thereafter, the adaptor yields every `k`th element of `seq`, where `k` is `stride_len`.

The returned sequence is multipass, bidirectional, random-access and sized when the underlying sequence models those respective concepts. It is bounded when the underlying sequence is bounded and either multipass (only), or both bidirectional and sized.

**Parameters:**
 * `seq`: A sequence
 * `stride_len`: The number of elements to be skipped on each call to `next()`.

**Return value:**
 * A sequence adaptor which strides `stride_len` elements at a time through `seq`

**Example:**

```cpp
{
    auto vec = std::vector{1, 2, 3, 4, 5, 6, 7, 8, 9, 10};

    auto seq = flux::stride(std::move(vec), 3); // Return every 3rd element of vec

    seq.write_to(std::cout); // Prints [1, 4, 7, 10]
}

{
    std::array arr{1, 2, 3, 4, 5, 6, 7, 8, 9, 10};

    auto stride_then_reverse = flux::stride(arr, 4).reverse();
    stride_then_reverse.write_to(std::cout); // prints [9, 5, 1]

    auto reverse_then_stride = flux::reverse(arr).stride(4);
    reverse_then_stride.write_to(std::cout); // prints [10, 6, 2]
}
```

**See also:**
 * [`std::views::stride()`](https://en.cppreference.com/w/cpp/ranges/stride_view) (C++23)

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

# `unchecked` #

```cpp
auto unchecked(sequence auto seq) -> sequence auto;
```

Returns an adaptor which implements each call to `read_at()` as a call to `read_at_unchecked()` on the underlying sequence, effectively "turning off" Flux's bounds checking.

This can be used to avoid bounds checks in the rare cases where such checks add unacceptable overhead in tight loops. Uses of `unchecked()` **increase the potential for undefined behaviour** in your program, and so must be carefully inspected during code review.

> Using `unchecked()` is like removing the seatbelts and airbags in your car to save weight: it might sometimes make it go a little faster, but it's going to hurt a lot more if things go wrong.
>
> You have been warned.

**Parameters:**
 * `seq`: A sequence

**Return value:**
 * A sequence which models the same concepts as `seq` but which performs no bounds checking in its `read_at()` operation

**Example:**

```cpp
{
    auto seq = std::vector<int>{1, 2, 3, 4, 5};

    auto cur = flux::first(seq);

    flux::inc(seq, cur, 10);
    // Runtime error: attempted out-of-bounds access is caught. Good!
    auto val = flux::read_at(seq, cur);
}

{
    // Deliberately turn off bounds checking
    auto seq = flux::unchecked(std::vector{1, 2, 3, 4, 5});

    auto cur = flux::first(seq);

    flux::inc(seq, cur, 10);
    // UNDEFINED BEHAVIOUR. Not good!
    auto val = flux::read_at(seq, cur);
}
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

