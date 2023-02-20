
> Note that the declarations below have been simplified for documentation purposes.
>
> * Except where noted, algorithms are implemented using function objects, not function templates. This means that you cannot explicitly specify template parameters: they must be deduced.
> * Except where noted, all functions are `constexpr`.
> * Where a function is marked **takes projection(s)**, the function takes an optional extra projection argument for each corresponding sequence argument, defaulting to `std::identity{}`.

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

# `all` #

```cpp
template <sequence Seq, predicate_for<Seq> Pred>
auto all(Seq&& seq, Pred pred) -> bool; // takes projection
```

Takes a `sequence` and a predicate, and returns `true` if every element of the sequence satisfies the predicate. This algorithm is short-circuiting: it will stop iterating (returning `false`) as soon as it finds an element which does not satisfy the predicate.

Returns `true` for an empty sequence.

Equivalent to `is_last(seq, find_if_not(seq, pred))`.

**Parameters:**
 * `seq` : A sequence
 * `pred`: A callable which accepts a single argument of `seq`'s (projected) element type and returns `bool`.

**Return value:**
 * `true` if `pred` returns `true` for every element of `seq`

**Example:**

```cpp
auto is_small = [](int i) { return i < 10; };

std::vector<int> vec{1, 2, 3, 4, 5};

// Check whether every element is small
bool all_small = flux::all(vec, is_small);
assert(all_small);
```

**See also:**
 * [`std::ranges::all_of`](https://en.cppreference.com/w/cpp/algorithm/ranges/all_any_none_of)
 * [`flux::any()`](#any)
 * [`flux::none()`](#none)

# `any` #

```cpp
template <sequence Seq, predicate_for<Seq> Pred>
auto any(Seq&& seq, Pred pred) -> bool; // takes projection
```

Takes a `sequence` and a predicate, and returns `true` if any element in the sequence satifies the predicate. This algorithm is short-circuiting: it will stop iterating (returning `true`) as soon as it has found a satisfactory element.

Returns `false` for an empty sequence.

Equivalent to `!is_last(seq, find_if(seq, pred))`.

**Parameters:**
 * `seq` : A sequence
 * `pred`: A callable which accepts a single argument of `seq`'s (projected) element type and returns `bool`.

**Return value:**
 * `true` if `pred` returns `true` for any element of `seq`

**Example:**

```cpp
auto is_even = [](int i) { return i % 2 == 0; };

std::vector<int> vec{1, 3, 4, 5, 7, 9};

bool b = flux::any(vec, is_even);
assert(b == true); // There is an even element
```

**See also:**
 * [`std::ranges::any_of`](https://en.cppreference.com/w/cpp/algorithm/ranges/all_any_none_of)
 * [`flux::all()`](#all)
 * [`flux::none()`](#none)

# `compare` #

```cpp
template <sequence Seq1, sequence Seq2,
          typename Cmp = std::compare_three_way>
    requires /*see below*/
auto compare(Seq1&& seq1, Seq2&& seq2, Cmp cmp = {}); // takes projections
```

Performs a lexicographical three-way comparison between the elements of `seq1` and `seq2`.

> If you just want to know whether two sequences have the same elements, you should prefer [`equal()`](#equal).

This function iterates over both sequences in lock-step, and compares each respective pair of elements using `cmp`. If the elements are not equivalent, then the result of the comparison is returned. Otherwise, the next pair of elements is compared, and so on.

If the end of one of the sequences is reached, then:
 * `less` is returned if the first sequence had fewer elements (was "less than") the second
 * `greater` is returned if the second sequence had fewer elements (so the first sequence was "greater")
 * Otherwise, all elements of both sequences were equivalent and so `equivalent` is returned

**Requires:**

The comparator `cmp` must return a value of one of the standard comparison categories, that is
 * `std::strong_ordering`, or
 * `std::weak_ordering`, or
 * `std::partial_ordering`


**Parameters:**
 * `seq1`: The first sequence to compare
 * `seq2`: The second sequence to compare
 * `cmp`: A callable accepting two parameters of the respective (projected) element types of `seq1` and `seq2`, and returning a value of one of the standard comparison categories

**Return value:**
 * A value of the same comparison category as returned by `cmp`, indicating whether the first sequence is lexicographically *less than*, *greater than* or *equivalent to* the first, or if they are *unordered*.

**Example:**

```cpp
std::vector<int> v1{1, 2, 3, 4, 5};
std::vector<int> v2{1, 4, 9, 16, 25};

// Result is std::strong_ordering because ints have a total order,
// and less because 2 < 4
assert(flux::compare(v1, v2) == std::strong_ordering::less);

std::vector<int> v3{1, 2, 3, 4, 5};
std::vector<int> v4{1, 2, 3};

// All elements compare equal, but v3 has more elements and so
// is greater than v4
assert(flux::compare(v3, v4) == std::strong_ordering::greater);

// Note that sequences containing NaNs are unordered
std::vector<double> v5{1.0, 2.0, NAN, 4.0, 5.0};
std::vector<double> v6{1,0, 2.0, 3.0, 4.0, 5.0};
assert(flux::compare(v5, v6) == std::partial_ordering::unordered);
```

**See also:**
 * [`std::lexicographical_compare_three_way()`](https://en.cppreference.com/w/cpp/algorithm/lexicographical_compare_three_way)
 * [`flux::equal()`](#equal)

# `contains` #

```cpp
template <sequence Seq, typename Value>
    requires std::equality_comparable_with<element_t<Seq>, Value const&>
auto contains(Seq&& seq, Value const& value) -> bool; // takes projection
```

Returns `true` if any element in `seq` compares equal to `value`. This algorithm is short-circuiting: it will stop iterating as soon as it has found an equal element.

Equivalent to `!is_last(seq, find(seq, value))`.

**Parameters:**
 * `seq`: A sequence
 * `value`: A value to search for

**Return value:**
 * `true` if any element in `seq` compares equal to `value`.

**Example:**

```cpp
std::vector<std::string> simpsons{
    "Homer", "Marge", "Bart", "Lisa", "Maggie"
};

// Bart is a Simpson
assert(flux::contains(simpsons, "Bart"));

// Mr Burns is not a Simpson
assert(not flux::contains(simpsons, "Mr Burns"));
```

**See also:**
 * [`std::ranges::contains()`](https://en.cppreference.com/w/cpp/algorithm/ranges/contains)
 * [`flux::find()`](#find)


# `count` #

```cpp
template <sequence Seq>
auto count(Seq&& seq) -> distance_t;
```

Returns the number of elements in the sequence. If `seq` is a `sized_sequence` then this is equivalent to `flux::size()`. Otherwise, `count()` will iterate over the sequence, "using up" single-pass sequences.

Equivalent to

```cpp
if constexpr (sized_sequence<Seq>) {
    return size(seq);
} else {
    return count_if(seq, pred::true_);
}
```

**Parameters:**
 * `seq`: A sequence

**Return value:**
 * The number of elements in `seq`

**Example:**

```cpp
std::vector<int> vec{1, 2, 3};

// std::vector is a sized_sequence, so this call is
// equivalent to `flux::size(vec)` (and so constant time)
assert(flux::count(vec) == 3);

// A filtered sequence is never sized, so this call will
// iterate over each element
auto filtered = flux::filter(std::move(vec), flux::pred::odd);
assert(flux::count(filtered) == 2);

// An istream sequence is single-pass and not sized, so counting
// the elements will "use up" the sequence
std::istringstream iss = "1 2 3";
auto seq = flux::from_istream<int>(iss);
assert(flux::count(seq) == 3);
assert(flux::is_empty(seq)); // no more elements!
```

**See also:**
 * [`std::ranges::distance()`](https://en.cppreference.com/w/cpp/iterator/ranges/distance)
 * [`flux::count_eq()`](#count_eq)
 * [`flux::count_if()`](#count_if)

# `count_eq` #

```cpp
template <sequence Seq, typename Value>
    requires std::equality_comparable_with<element_t<Seq>, Value const&>
auto count_eq(Seq&& seq, Value const& value) -> distance_t; // takes projection
```

Returns the number of elements in `seq` which compare equal to `value`.

Equivalent to `count_if(seq, pred::eq(value))`.

**Parameters:**
 * `seq`: A sequence
 * `value`: A value which is equality comparable with `Seq`'s (projected) element type

**Return value:**
 * The number of elements of `seq` which compared equal to `value`.

**Example:**

```cpp
std::vector<int> vec{1, 2, 2, 2, 3, 4, 5};
assert(flux::count_eq(vec, 2) == 3);
```

**See also:**
 * [`std::ranges::count()`](https://en.cppreference.com/w/cpp/algorithm/ranges/count)
 * [`flux::count()`](#count)
 * [`flux::count_if()`](#count_if)

# `count_if` #

```cpp
template <sequence Seq, typename Pred>
    requires predicate_for<Pred, Seq>
auto count_if(Seq&& seq, Pred pred) -> distance_t; // takes projection
```

Returns the number of elements in the sequence for which the predicate returned `true`.

**Parameters:**
 * `seq`: A sequence
 * `pred`: A predicate accepting `seq`'s projected element type, indicating whether the element should be counted

**Return value:**
 * The number of elements for which `pred` returned `true`.

**Example:**

```cpp
std::vector<int> vec{1, 2, 3, 4, 5, 6, 7, 8, 9, 10};

auto is_odd = [](int i) { return i % 2 != 0; }

assert(flux::count_if(vec, is_odd) == 5);
```

**See also:**
 * [`std::ranges::count_if()`](https://en.cppreference.com/w/cpp/algorithm/ranges/count)
 * [`flux::count()`](#count)
 * [`flux::count_eq()`](#count_eq)
 * [`flux::fold()`](#fold)


# `equal` #

```cpp
template <sequence Seq1, sequence Seq2, typename Cmp = std::equal_to<>>
    requires std::predicate<Cmp&, element_t<Seq1>, element_t<Seq2>>
auto equal(Seq1&& seq1, Seq2&& seq2, Cmp cmp = {}) -> bool; // takes projections
```

Returns `true` if `seq1` and `seq2` have the same number of elements and each corresponding pair of elements compares equal according to `cmp`.

If `seq1` and `seq2` are both `sized_sequence`s and their sizes differ, then `equal()` immediately returns `false` and no comparisons are performed.

Returns the same answer as `std::is_eq(flux::compare(seq1, seq2))`, but may be more efficient.

**Parameters:**
 * `seq1`: A sequence
 * `seq2`: Another sequence
 * `cmp`: An optional comparator, defaulting to `std::equal_to<>`

**Return value:**
 * `true` if `seq1` and `seq2` have the same number of elements, and each corresponding pair of elements compares equal according to `cmp`.

**Example:**

```cpp
std::vector<int> vec1{1, 2, 3, 4, 5};
std::list<int> list{1, 2, 3, 4, 5};
assert(flux::equal(vec1, list));

std::vector<int> vec2{1, 2, 3};
// vec1 and vec2 are both sized_sequences with differing numbers of
// elements, so equal() exits early with no comparisons perfomed
assert(not flux::equal(vec1, vec2));

auto filtered = flux::filter(std::move(vec2), flux::pred::true_);
// A filtered sequence is never sized, so this time we need to perform
// the comparisons. The second sequence runs out of elements before
// the first, so they are not equal
assert(not flux::equal(vec1, filtered));

std::vector<float> vec3{1.f, 2.f, 3.f, 4.f, 5.f};
// int and float are comparable using std::equal_to<>, so this call works fine
assert(flux::equal(vec1, vec2));
```

**See also:**
 * [`std::ranges::equal()`](https://en.cppreference.com/w/cpp/algorithm/ranges/equal)
 * [`flux::compare()`](#compare)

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

**Parameters:**
 * `seq`: A mutable sequence whose element type is assignable from `Value const&`
 * `value`: A value to assign to each element of `seq`.

**Example:**

```cpp
// Create a vector of size 5, each element value-initialised to 0
std::vector<int> vec(5);

flux::fill(vec, 99); // set each element to 99

assert(flux::equal(vec, std::array{99, 99, 99, 99, 99}));
```

**See also:**
 * [`std::ranges::fill()`](https://en.cppreference.com/w/cpp/algorithm/ranges/fill)

# `find` #

```cpp
template <sequence Seq, typename Value>
    requires std::equality_comparable_with<element_t<Seq>, Value const&>
auto find(Seq&& seq, Value const& value) -> cursor_t<Seq>; // takes projection
```

Performs a linear search over `seq` and returns a cursor to the first element which compares equal to `value`. If no element compares equal, returns a past-the-end cursor. This algorithm is short-circuiting: it will stop iterating as soon as it finds a matching element.

Equivalent to `find_if(seq, pred::eq(value))`.

**Parameters:**
 * `seq`: A sequence
 * `more`: A value which is equality comparable with `Seq`'s (projected) element type

**Return value:**
 * Description goes here

**Example:**

```cpp
auto seq = std::vector{1, 2, 3, 4, 5};

auto cursor = flux::find(seq);

assert(not flux::is_last(seq, cursor)); // We found an element
assert(flux::read_at(seq, cursor) == 3);

cursor = flux::find(seq, 99);
assert(flux::is_last(seq, cursor)); // No element is equal to 99
```

**See also:**
 * [`std::ranges::find()`](https://en.cppreference.com/w/cpp/algorithm/ranges/find)
 * [`flux::find_if()`](#find_if)

# `find_if` #

```cpp
template <sequence Seq, typename Pred>
    requires predicate_for<Pred, Seq>
auto find_if(Seq&& seq, Pred pred) -> cursor_t<Seq>; // takes projection
```

Performs a linear search over the elements of `seq` and returns a cursor to the first element for which `pred` returns true. Returns the past-the-end cursor if no element of `seq` satisfies the predicate.



**Parameters:**
 * `seq`: A sequence
 * `pred`: Unary predicate accepting `seq`'s projected element type

**Return value:**
 * A cursor pointing to the first element of `seq` which satifies the predicate, or a past-the-end cursor

**Example:**

```cpp
auto seq = std::vector{2, 3, 5, 7, 11};

// Find the first odd number
auto cur = flux::find_if(seq, flux::pred::odd);

assert(not flux::is_last(seq, cur));
assert(flux::read_at(seq, cur) == 3);

// Find the first element greater than 100
cur = flux::find_if(seq, flux::pred::gt(100));

assert(flux::is_last(seq, cur)); // No such element, returns the past-the-end cursor
```

**See also:**
 * [`std::ranges::find()`](https://en.cppreference.com/w/cpp/algorithm/ranges/find)
 * [`flux::find()`](#find)
 * [`flux::find_if_not()`](#find_if_not)

# `fold` #

```cpp
template <typename Seq, typename Func, typename Init>
using fold_result_t = std::decay_t<std::invoke_result_t<Func&, Init, element_t<Seq>>>;

template <sequence Seq, typename Func, typename Init = value_t<Seq>>
    requires /*see below*/
auto fold(Seq&& seq, Func func, Init init = {}) -> fold_result_t<Seq, Func, Init>
```

**Requires:**
 * Let `R` be `fold_result_t<Seq, Func, Init>`. The `requires` clause is equivalent to
   ```cpp
    std::invocable<Func&, R, element_t<Seq>> &&
    std::convertible_to<Init, R> &&
    std::assignable_from<R&, std::invoke_result_t<Func&, R, element_t<Seq>>>;
   ```

**Parameters:**
 * `seq`:
 * `func`:
 * `init`:

**Return value:**

**Example:**

**See also:**

# `fold_first` #

```cpp
template <sequence Seq, typename Func>
    requires std::regular_invocable<Func&, value_t<Seq>, element_t<Seq>> &&
             std::assignable_from<value_t<Seq>&,
                                  std::invoke_result_t<Func&, value_t<Seq>, element_t<Seq>>>
auto fold_first(Seq&& seq, Func func) -> optional<value_t<Seq>>;
```

# `for_each` #

```cpp
template <sequence Seq, typename Func>
    requires std::invocable<Func&, element_t<Seq>>
auto for_each(Seq&& seq, Func func) -> Func; // takes projection
```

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

**Example:**

```cpp
auto seq = flux::from(std::vector{1, 2, 3, 4, 5});

seq.inplace_reverse();

assert(vec == std::vector{5, 4, 3, 2, 1});
```

# `max` #

```cpp
template <sequence Seq, typename Cmp = std::ranges::less>
    requires std::predicate<Cmp, value_t<Seq>, element_t<Seq>>
auto max(Seq&& seq, Cmp cmp = {}) -> optional<value_t<Seq>>; // takes projection
```

# `min` #

```cpp
template <sequence Seq, typename Cmp = std::ranges::less>
    requires std::predicate<Cmp, value_t<Seq>, element_t<Seq>>
auto min(Seq&& seq, Cmp cmp = {}) -> optional<value_t<Seq>>; // takes projection
```

# `minmax` #

```cpp
template <sequence Seq>
struct minmax_result {
    value_t<Seq> min;
    value_t<Seq> max;
};

template <sequence Seq, typename Cmp = std::ranges::less>
    requires std::predicate<Cmp, value_t<Seq>, element_t<Seq>>
auto minmax(Seq&& seq, Cmp cmp = {}) -> optional<minmax_result<Seq>>; // takes projection
```

# `none` #

```cpp
template <sequence Seq, typename Pred>
    requires predicate_for<Pred, Seq>
auto none(Seq&& seq, Pred pred) -> bool; // takes projection
```

Takes a `sequence` and a predicate, and returns `true` if no element of the sequence satisfies the predicate. This algorithm is short-circuiting: it will stop iterating (returning `false`) as soon as it finds an element which *does* satisfy the predicate.

**Example:**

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

**Example:**

```cpp
auto seq = flux::from(std::vector{1, 2, 3, 4, 5})
                .map([](int i) { return i * 2; })

std::vector<int> out;

seq.output_to(std::back_inserter(out));

assert(out == std::vector{2, 4, 6, 8, 10});
```

# `product` #

```cpp
template <sequence Seq>
    requires /*foldable*/<Seq, std::multiplies<>, value_t<Seq>> &&
             requires { value_t<Seq>(1); }
auto product(sequence auto&& seq) -> value_t<Seq>;
```

# `search` #

```cpp
template <multipass_sequence Haystack, multipass_sequence Needle,
          typename Cmp = std::ranges::equal_to>
    requires std::predicate<Cmp&, element_t<Haystack>, element_t<Needle>>
auto search(Haystack&& h, Needle&& n, Cmp cmp = {}) -> bounds_t<Haystack>;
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


**Example:**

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

**See also:**
 * [`std::ranges::sort()`](https://en.cppreference.com/w/cpp/algorithm/ranges/sort)

# `sum` #

```cpp
template <sequence Seq>
    requires /*foldable*/<Seq, std::plus<>, value_t<Seq>> &&
             requires { value_t<Seq>(0); }
auto sum(Seq&& seq) -> value_t<Seq>;
```

# `swap_elements` #

```cpp
template <sequence Seq1, sequence Seq2>
    requires element_swappable_with<Seq1, Seq2>
auto swap_elements(Seq1&& seq1, Seq2&& seq2) -> void;
```

Swaps the first `N` elements of `seq1` and `seq2`, where `N` is `min(count(seq1), count(seq2))` (except that it does only a single pass over the sequences).

**Example:**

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

**Example:**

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

**Example:**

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

