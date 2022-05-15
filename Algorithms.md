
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

