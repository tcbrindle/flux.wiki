
# `bounds_checked` #

```cpp
template <adaptable_sequence Seq>
auto bounds_checked(Seq&& seq) -> lens auto;
```

Wraps the given sequence, returning a new adaptor which performs bounds checking when incrementing, decrementing or reading via a cursor. If a bounds check fails, throws an exception of type `std::out_of_bounds`. The returned sequence retains all the capabilities (random-access, sized etc) of the source sequence.

```cpp
std::vector<int> vec{1, 2, 3};

auto checked = flux::bounds_checked(vec);

auto cur = checked.first(); // Okay
int val = checked[cur]; // Okay, in-bounds

cur = checked.last(); // Okay, past-the-end cursor
try {
    val = checked[cur]; // Error, out of bounds
} catch(...) {}

cur = checked.first(); // Okay

try {
    checked.dec(cur); // Error, decrement causes out-of-bounds cursor
} catch(...) {}
```

# `cache_last` #

```cpp
template <adaptable_sequence Seq>
    requires bounded_sequence<Seq> ||
        (multipass_sequence<Seq> && not infinite_sequence<Seq>>)
auto cache_last(Seq&& seq) -> lens auto;
```

The `cache_last` function is used to turn a non-bounded sequence into a `bounded_sequence`. The first time `last()` is called on the returned adaptor, it iterates through the sequence until it finds the cursor for which `is_last()` is true and caches it. It then returns the cached cursor on each subsequent call to `last()`, fulfilling the amortised `O(1)` requirement of the `bounded_sequence` concept. The returned sequence retains all the capabilities of the source sequence (bidirectional, random-access etc) in addition to being bounded.

If passed a sequence which is already bounded, `cache_last(seq)` is equivalent to `from(seq)`.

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
template <adaptable_sequence Seq0, adaptable_sequence... Seqs>
    requires multipass_sequence<Seqs...>
auto cartesian_product(Seq0&& seq0, Seqs&&... seqs) -> lens auto;
```

Takes a pack of one or more sequences and returns a sequence whose element type is a tuple of the [*cartesian product*](https://en.wikipedia.org/wiki/Cartesian_product) of the elements of the source sequences. The total number of elements in the returned sequence is the product of the numbers of elements in the source sequences. All of the source sequences except the first must be multipass.

The returned sequence is:
 * multipass if the first source sequence is multipass
 * bidirectional if all source sequences are bidirectional and bounded
 * random-access if all source sequences are random-access and bounded
 * bounded if the *first* source sequence is bounded
 * sized if all source sequences are sized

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

# `cartesian_product_with` #

```cpp
template <typename Func, adaptable_sequence Seq0, adaptable_sequence... Seqs>
    requires regular_invocable<Func&, element_t<Seq0>, element_t<Seqs>...> &&
             multipass_sequence<Seqs...>
auto cartesian_product_with(Func func, Seq0&& seq0, Seqs&&... seqs) -> lens auto;
```

Takes `N` sequences and an `N`-ary function `func`, and returns the result of calling `func` with every combination of elements of the source sequences.

Equivalent to

```cpp
cartesian_product(seq0, seqs...).map([&func](auto tuple) {
    return std::apply(func, std::move(tuple));
});
```

but avoids forming the intermediate tuple.

```cpp
auto sum = [](auto... args) { return (args + ...); };

auto arr = std::array{100, 200};
auto vec = std::vector{1, 2, 3};

auto prod = flux::cartesian_product_with(sum, arr, vec);

prod.write_to(std::cout); // prints [101, 102, 103, 201, 202, 203]
```

# `chain` #

```cpp
template <adaptable_sequence... Seqs>
    requires /* see below */
auto chain(Seqs&&... seqs) -> lens auto;
```

Takes a pack of one or more sequences and returns a new sequence adaptor which acts as the concatenation of all of the source sequences.

Requires:
 * The source sequences have a common reference type to which all their element types are convertible. This is the element type of the returned adaptor
 * The source sequences have a common type to which all their value types are convertible. This is the value type of the returned adaptor.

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

# `drop` #

```cpp
template <adaptable_sequence Seq>
auto drop(Seq&& seq, distance_t<Seq> count) -> lens auto;
```

If `seq` is random-access, returns a subsequence starting `count` elements from the front. Otherwise, returns an adaptor which skips the first `count` elements of `seq`.

Equivalent to `std::views::drop`.

```cpp
std::vector<int> vec{1, 2, 3, 4, 5, 6, 7, 8, 9, 10};

auto dropped = flux::drop(vec, 3);

dropped.write_to(std::cout); // Prints [4, 5, 6, 7, 8, 9, 10]
```

# `drop_while` #

```cpp
template <adaptable_sequence Seq, typename Pred>
    requires std::predicate<Pred&, element_t<Seq>>
auto drop_while(Seq&& seq, Pred pred) -> lens auto;
```

Returns an adaptor which skips element from the front of the sequence as long as `pred` returns `true`. Once `pred` returns false, the adaptor has done its job and the rest of the elements will be returned as normal.

Equivalent to `std::views::drop`.

```cpp
std::vector<int> vec{1, 2, 3, 4, 5, 6, 7, 8, 9, 10};

auto dropped = flux::drop_while(vec, [](int i) { return i < 5; });

dropped.write_to(std::cout); // Skips 1, 2, 3, 4
                             // Prints [5, 6, 7, 8, 9, 10]
```


# `filter` #

```cpp
template <adaptable_sequence Seq, typename Pred>
    requires std::predicate<Pred&, element_t<Seq>&>
auto filter(Seq&& seq, Pred pred) -> lens auto;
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
template <adaptable_sequence Seq, typename Func>
    requires std::regular_invocable<Func&, element_t<Seq>>
auto map(Seq&& seq, Func func) -> lens auto;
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
template <adaptable_sequence Seq>
    requires bidirectional_sequence<Seq> &&
             bounded_sequence<Seq>
auto reverse(Seq&& seq) -> lens auto;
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
template <adaptable_sequence Seq, adaptable_sequence Pattern>
    requires multipass_sequence<Seq> &&
             multipass_sequence<Pattern> &&
             std::equality_comparable_with<element_t<Seq>, element_t<Pattern>>
auto split(Seq&& seq, Pattern&& pattern) -> lens auto;

template <adaptable_sequence Seq>
    requires multipass_sequence<Seq>
auto split(Seq&& seq, value_t<Seq> delim) -> lens auto;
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
template <adaptable_sequence Seq>
auto take(Seq&& seq, distance_t<Seq> count) -> lens auto;
```

Returns a sequence adaptor which returns at most `count` elements from the underlying sequence.

Equivalent to `std::views::take`;

```cpp
std::vector<int> vec{1, 2, 3, 4, 5};

flux::take(vec, 3).write_to(std::cout); // Prints [1, 2, 3]
```

# `take_while` #

```cpp
template <adaptable_sequence Seq, typename Pred>
    requires std::predicate<Pred&, element_t<Seq>>
auto take_while(Seq&& seq, Pred pred) -> lens auto;
```

Equivalent to `std::views::take_while`.

```cpp
std::vector<int> vec{1, 2, 3, 4, 5, 6, 7, 8, 9, 10};

auto taken = flux::take_while(vec, [](int i) { return i < 6; ));

taken.write_to(std::cout); // Prints [1, 2, 3, 4, 5]
```

# `zip` #

```cpp
template <adaptable_sequence... Seqs>
auto zip(Seqs&&... seqs) -> lens auto;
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

