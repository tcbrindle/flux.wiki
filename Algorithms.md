
> Note that the declarations below have been simplified for documentation purposes.
>
> * Except where noted, algorithms are implemented using function objects, not function templates. This means that you cannot explicitly specify template parameters: they must be deduced.
> * Except where noted, all functions are `constexpr`.
> * Where a function is marked **takes projection(s)**, the function takes an optional extra projection argument for each corresponding sequence argument, defaulting to `std::identity{}`.

# `all` #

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

# `any` #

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

# `contains` #

```cpp
template <sequence Seq, typename Value>
    requires std::equality_comparable_with<element_t<Seq>, Value const&>
auto contains(Seq&& seq, Value const& value) -> bool; // takes projection
```

Returns `true` if any element in `seq` compares equal to `value`. This algorithm is short-circuiting: it will stop iterating as soon as it has found an equal element.

Equivalent to `std::ranges::contains()`.

```cpp
std::vector<int> vec{1, 2, 3, 4, 5};

assert(flux::contains(vec, 3));
assert(not flux::from(vec).contains(99));
```

# `count` #

```cpp
template <sequence Seq>
auto count(Seq&& seq) -> distance_t<Seq>;
```

Returns the number of elements in the sequence. For a `sized_sequence`, equivalent to `flux::size(seq)`; otherwise, `count()` will iterate over the sequence, "using up" single-pass sequences.

Equivalent to `std::ranges::distance()`.

```cpp
template <sequence Seq, typename Value>
    requires std::equality_comparable_with<element_t<Seq>, Value const&>
auto count(Seq&& seq, Value const& value) -> distance_t<Seq>; // takes projection
```

Returns the number of elements in `seq` which compare equal to `value`.

Equivalent to `std::count()`

```cpp
// Overload 1
std::istringstream iss = "1 2 3";
assert(flux::from_istream(iss).count() == 3);

// Overload 2
std::vector<int> vec{1, 2, 2, 2, 3, 4, 5};
assert(flux::count(vec, 2) == 3);
```

# `count_if` #

```cpp
template <sequence Seq, typename Pred>
    requires predicate_for<Pred, Seq>
auto count_if(Seq&& seq, Pred pred) -> distance_t<Seq>; // takes projection
```

Returns the number of elements in the sequence for which the predicate returned `true`.

Equivalent to `std::count_if()`.

```cpp
std::vector<int> vec{1, 2, 3, 4, 5, 6, 7, 8, 9, 10};

auto less_than_five = [](int i) { return i < 5; };

assert(flux::count_if(vec, less_than_five) == 4);
```

# `equal` #

```cpp
template <sequence Seq1, sequence Seq2, typename Cmp = std::equal_to<>>
    requires std::predicate<Cmp&, element_t<Seq1>, element_t<Seq2>>
auto equal(Seq1&& seq1, Seq2&& seq2, Cmp cmp = {}) -> bool; // takes projections
```

Returns `true` if `seq1` and `seq2` have the same number of elements and each corresponding pair of elements compares equal according to `cmp`.

Equivalent to `std::equal()`.

```cpp
std::vector<int> vec1{1, 2, 3, 4, 5};
std::vector<float> vec2{1.f, 2.f, 3.f, 4.f, 5.f};

assert(flux::equal(vec1, vec2)); // int and float are comparable
```


# `find` #

```cpp
template <sequence Seq, typename Value>
    requires std::equality_comparable_with<element_t<Seq>, Value const&>
auto find(Seq&& seq, Value const& value) -> cursor_t<Seq>; // takes projection
```

Returns a cursor to the first element of `seq` which compares equal to `value`. If no element compares equal, returns a past-the-end cursor. This algorithm is short-circuiting: it will stop iterating as soon as it finds a matching element.

Equivalent to `std::find()`.

```cpp
auto seq = flux::from(std::vector{1, 2, 3, 4, 5});

auto cursor = seq.find(3);

assert(not seq.is_last(cursor)); // We found an element
assert(seq[cursor] == 3);

cursor = seq.find(99);
assert(seq.is_last(cursor)); // No element is equal to 99
```

# `find_if` #

```cpp
template <sequence Seq, typename Pred>
    requires predicate_for<Pred, Seq>
auto find_if(Seq&& seq, Pred pred) -> cursor_t<Seq>; // takes projection
```

Equivalent to `std::find_if()`.

# `find_if_not` #

```cpp
template <sequence Seq, typename Pred>
    requires predicate_for<Pred, Seq>
auto find_if_not(Seq&& seq, Pred pred) -> cursor_t<Seq>; // takes projection
```

Equivalent to `std::find_if_not()`.

# `for_each` #

```cpp
template <sequence Seq, typename Func>
    requires std::invocable<Func&, element_t<Seq>>
auto for_each(Seq&& seq, Func func) -> Func; // takes projection
```

Equivalent to `std::for_each()`.

# `for_each_while` #

```cpp
template <sequence Seq, typename Pred>
    requires std::invocable<Pred&, element_t<Seq>> &&
             /*boolean-testable*/<std::invoke_result_t<Pred&, element_t<Seq>>>
auto for_each_while(Seq&& seq, Pred pred) -> cursor_t<Seq>;
```

# `inplace_reverse` #

```cpp
template <bidirectional_sequence Seq>
    requires bounded_sequence<Seq> &&
             element_swappable_with<Seq, Seq>
auto inplace_reverse(Seq&& seq) -> void;
```

Equivalent to `std::reverse()`.

```cpp
auto seq = flux::from(std::vector{1, 2, 3, 4, 5});

seq.inplace_reverse();

assert(vec == std::vector{5, 4, 3, 2, 1});
```

# `none` #

```cpp
template <sequence Seq, typename Pred>
    requires predicate_for<Pred, Seq>
auto none(Seq&& seq, Pred pred) -> bool; // takes projection
```

Takes a `sequence` and a predicate, and returns `true` if no element of the sequence satisfies the predicate. This algorithm is short-circuiting: it will stop iterating (returning `false`) as soon as it finds an element which *does* satisfy the predicate.

Equivalent to `std::none_of()`.

```cpp
std::vector<int> vec{1, 2, 3, 4, 5};

bool b = flux::none(vec, [](int i) { return i > 6; });
assert(b == true);
```

# `output_to` #

```cpp
template <sequence Seq, std::weakly_incrementable Iter>
    requires std::indirectly_writable<Iter, element_t<Seq>>
auto output_to(Seq&& seq, Iter iter) -> Iter;
```

Writes every element of `seq` to the output iterator `iter`, as if by

```cpp
for_each(seq, [&iter](auto&& elem) {
    *iter = std::forward(elem);
    ++iter;
});
```

Equivalent to `std::copy()`.

```cpp
auto seq = flux::from(std::vector{1, 2, 3, 4, 5})
                .map([](int i) { return i * 2; })

std::vector<int> out;

seq.write_to(std::back_inserter(out));

assert(out == std::vector{2, 4, 6, 8, 10});
```

# `swap_elements` #

```cpp
template <sequence Seq1, sequence Seq2>
    requires element_swappable_with<Seq1, Seq2>
auto swap_elements(Seq1&& seq1, Seq2&& seq2) -> void;
```

Swaps the first `N` elements of `seq1` and `seq2`, where `N` is `min(count(seq1), count(seq2))` (except that it does only a single pass over the sequences).

Equivalent to `std::swap_ranges()`.

```cpp
auto vec1 = std::vector{1, 2, 3, 4, 5};
auto vec2 = std::vector{6, 7, 8};

flux::swap_elements(vec1, vec2);

assert(vec1 == std::vector{6, 7, 8, 4, 5});
assert(vec2 == std::vector{1, 2, 3});
```

# `write_to` #

```cpp
/*not constexpr*/
auto write_to(sequence auto&& seq, std::ostream& os) -> std::ostream&;
```

Pretty-prints the elements of `seq` to the output stream `os`. If the element type of `seq` is itself a sequence, recursively calls `write_to` on the inner sequences.

> Note: This function is intended as an aid to debugging. If you require more fine-grained control over the format of the output, use a `for_each` loop or `output_to` with an `ostream_iterator`.

Returns a reference to the given `ostream`.

```cpp
std::vector<std::vector<int>> vec_of_vecs{
    {1, 2, 3},
    {4, 5, 6},
    {7, 8, 9}
};

flux::write_to(vec_of_vecs, std::cout);
/* Prints
[[1, 2, 3], [4, 5, 6], [7, 8, 9]]
*/
```

