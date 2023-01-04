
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

Returns `true` for an empty sequence.

Equivalent to [`std::ranges::all_of`](https://en.cppreference.com/w/cpp/algorithm/ranges/all_any_none_of).

**Parameters:**
 * `seq` : A sequence
 * `pred`: A callable which accepts a single argument of `seq`'s projected element type, and returns `bool`.

**Returns:**
 * `true` if `pred` returns true for every element of `seq`

**Example:**

```cpp
auto is_small = [](int i) { return i < 10; };

std::vector<int> vec{1, 2, 3, 4, 5};

// Check whether every element is small
bool all_small = flux::all(vec, is_small);
assert(all_small);
```

**See also:**

 * [`flux::any()`](#any)
 * [`flux::none()`](#none)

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

# `fill` #

```cpp
template <sequence Seq, typename Value>
    requires writable_sequence_of<Seq, Value const&>
auto fill(Seq&& seq, Value const& value) -> void;
```

Assigns `value` to every element of `seq`. Equivalent to

```cpp
for_each(seq, [&value](auto&& elem) {
    std::forward(elem) = value;
});
```

Equivalent to `std::fill()`.

```cpp
std::vector<int> vec(5); // vec of size 5

flux::fill(vec, 99); // fill vec with value 99

assert(flux::equal(vec, std::array{99, 99, 99, 99, 99}));
```


# `find` #

```cpp
template <sequence Seq, typename Value>
    requires std::equality_comparable_with<element_t<Seq>, Value const&>
auto find(Seq&& seq, Value const& value) -> cursor_t<Seq>; // takes projection
```

Returns a cursor to the first element of `seq` which compares equal to `value`. If no element compares equal, returns a past-the-end cursor. This algorithm is short-circuiting: it will stop iterating as soon as it finds a matching element.

Equivalent to `std::find()`.

### Examples ###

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

### Examples ###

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

### Examples ###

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

### Examples ###

```cpp
auto seq = flux::from(std::vector{1, 2, 3, 4, 5})
                .map([](int i) { return i * 2; })

std::vector<int> out;

seq.output_to(std::back_inserter(out));

assert(out == std::vector{2, 4, 6, 8, 10});
```

# `sort` #

```cpp
template <random_access_sequence Seq, typename Cmp = std::less<>>
    requires bounded_sequence<Seq> &&
             element_swappable_with<Seq, Seq> &&
             std::predicate<Cmp&, element_t<Seq>, element_t<Seq>>
auto sort(Seq&& seq, Cmp cmp = {}) -> void; // takes projection
```

Sorts the elements of `seq` in-place, using the comparator `cmp`.

> Note `flux::sort()` is *unstable*: if two or more elements compare equal according to `cmp`, their relative order in the sorted sequence is unspecified.

Equivalent to [`std::ranges::sort()`](https://en.cppreference.com/w/cpp/algorithm/ranges/sort).

### Examples: ###

```cpp
auto vec1 = std::vector{5, 3, 4, 2, 1};
flux::sort(vec1);
assert((vec1 == std::vector{1, 2, 3, 4, 5}));

struct CartoonCharacter { std::string first_name; std::string last_name; };
auto characters = flux::from(std::vector<CartoonCharacter>{
    { "Mickey", "Mouse" },
    { "Daffy", "Duck" },
    { "Bugs", "Bunny" }
});
// Sort using custom comparator:
characters.sort([](CartoonCharacter const& lhs, CartoonCharacter const& rhs) {
    return lhs.last_name < rhs.last_name;
});
// or with projection:
characters.sort({}, &CartoonCharacter::last_name)
```

# `swap_elements` #

```cpp
template <sequence Seq1, sequence Seq2>
    requires element_swappable_with<Seq1, Seq2>
auto swap_elements(Seq1&& seq1, Seq2&& seq2) -> void;
```

Swaps the first `N` elements of `seq1` and `seq2`, where `N` is `min(count(seq1), count(seq2))` (except that it does only a single pass over the sequences).

Equivalent to `std::swap_ranges()`.

### Examples ###

```cpp
auto vec1 = std::vector{1, 2, 3, 4, 5};
auto vec2 = std::vector{6, 7, 8};

flux::swap_elements(vec1, vec2);

assert(vec1 == std::vector{6, 7, 8, 4, 5});
assert(vec2 == std::vector{1, 2, 3});
```

# `to` #

```cpp
template <typename Container>
    requires /*see below*/
auto to(sequence auto&& seq, auto&&... args) -> Container;

template <template <typename...> typename Container>
    requires /*see below*/
auto to(sequence auto&& seq, auto&&... args);
```

Converts a Flux sequence to a container, for example a `std::vector`.

The first overload takes a "complete" container type name as its template argument, for example `std::vector<int>` or `std::list<std::string>`. The second overload takes a *template name* as its template argument, for example just `std::vector` or `std::map`, and will then use [CTAD](https://en.cppreference.com/w/cpp/language/class_template_argument_deduction) to deduce the appropriate template arguments.

The optional extra arguments provided to `flux::to()` will be forwarded on to the selected container constructor as detailed below. The intention is to allow using (for example) custom allocators with `to()`.



Let `C` be the target container type (either explicitly specified for the first overload, or deduced via CTAD). If the sequence's element type is convertible to `C::value_type`, then `flux::to()` will try to construct a `C` using the following methods, in order of priority:

 * Direct sequence construction using `C(std::forward(seq), std::forward(args)...)`
   > If `C` is the same type as `seq`, this allows it to be copy- or move-constructed
 * Tagged sequence construction using `C(flux::from_sequence, std::forward(seq), std::forward(args)...)`
 * Range construction using `C(flux::view(std::forward(seq)), std::forward(args)...)`
 * C++17 iterator pair construction, as if by
   ```cpp
   auto view = std::views::common(flux::view(std::forward(seq)));
   return C(view.begin(), view.end(), std::forward(args)...);
   ```
 * Inserting elements as if by
   ```cpp
   auto container = C(std::forward(args)...);
   flux::output_to(std::forward(seq), range_inserter);
   return container;
   ```
   where `range_inserter` is `std::back_inserter(container)` if the container has a `push_back()` function, or `std::inserter(container, container.end())` otherwise. Will also attempt to call `container.reserve()` if possible to avoid reallocations during construction.

If the sequence's element type is convertible to the container's value type but none of the above methods work, then compilation will fail.

If the sequence's element type is itself a `sequence`, but it is *not* convertible to the container value type, then `flux::to<C>(seq, args)` is equivalent to

```cpp
flux::to<C>(flux::map(std::forward(seq), [](auto&& elem) {
    flux::to<typename C::value_type>(std::forward(elem));
}), std::forward(args)...);
```

That is, it will attempt to first convert each *inner* sequence to the container value type using `flux::to()` before proceeding as above.

Equivalent to C++23 `std::ranges::to`.

### Examples ###

```cpp
auto seq = flux::filter(std::array{1, 2, 3, 4, 5, 6, 7, 8, 9, 10},
                        [](int i) { return i % 2 == 0; });

auto vec1 = flux::to<std::vector<int>>(seq); // Value type is given explicitly
auto vec2 = flux::to<std::vector>(seq); // Uses CTAD to deduce T = int;
static_assert(std::same_as<decltype(vec2), std::vector<int>>);


// split_adaptor's element type is not a std::string...
auto split_seq = flux::split("Chimes sing Sunday morn"sv, ' ');
// ...but we can use flux::to() to do the conversion for us
auto str_vec = split_seq.to<std::vector<std::string>>(split_seq);
```

# `write_to` #

```cpp
/*not constexpr*/
auto write_to(sequence auto&& seq, std::ostream& os) -> std::ostream&;
```

Pretty-prints the elements of `seq` to the output stream `os`. If the element type of `seq` is itself a sequence, recursively calls `write_to` on the inner sequences.

> Note: This function is intended as an aid to debugging. If you require more fine-grained control over the format of the output, use a `for_each` loop or `output_to` with an `ostream_iterator`.

Returns a reference to the given `ostream`.

### Examples ###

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

