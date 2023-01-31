
*For the following definitions, assume the exposition-only alias*

```cpp
template <typename Seq>
using Traits = sequence_traits<std::remove_cvref_t<Seq>>;
```

*is in scope.*

```mermaid
graph BT
    multipass_sequence --> sequence
    bidirectional_sequence --> multipass_sequence
    random_access_sequence --> bidirectional_sequence
    contiguous_sequence --> random_access_sequence

    bounded_sequence --> sequence
    contiguous_sequence --> bounded_sequence

    sized_sequence --> sequence
    contiguous_sequence --> sized_sequence

    infinite_sequence --> sequence
```


# Type aliases #

## `cursor_t` ##

```cpp
template <typename Seq>
using cursor_t = decltype(Traits<Seq>::first(std::declval<Seq&>()));
```

The sequence's associated cursor type, used for iteration and element access. Note that if `Seq` and `Seq const` are both iterable, then they must have the same cursor type.

## `element_t` ##

```cpp
template <typename Seq>
using element_t =
    decltype(Traits<Seq>::read_at(std::declval<Seq&>(),
                                  std::declval<cursor_t<Seq> const&>()));
```

The element type of the sequence. This must be "referenceable", i.e. not `void`, but otherwise may be a reference type or an object type. The element types of `Seq` and `Seq const` will often differ.

## `rvalue_element_t` ##

```cpp
template <typename Seq>
using rvalue_element_t = /*see below*/
```

 * If a sequence provides a custom implementation of `move_at()`, then its rvalue element type is the return type of `move_at()`.
 * Otherwise, if `element_t<Seq>` names an lvalue reference type `T&`, then `rvalue_reference_t<Seq>` is `T&&`.
 * Otherwise, `rvalue_reference_t<Seq>` is the same as `element_t<Seq>`

The *rvalue element type* of a sequence is the type that is used when we want to *move* an element out of the sequence. Sequence implementations can customise this providing their own `move_at()` specialisation; otherwise, the default is equivalent to `std::move(read_at(seq, cur))`.

The `sequence` concept requires that a sequence's element type and rvalue element type satisfy `std::common_reference_with`.

## `value_t` ##

```cpp
template <typename Seq>
using value_t = /*see below*/
```

The type alias `value_t<Seq>` is

 * `sequence_traits<Seq>::value_type` if that is well-formed and names a type
 * Otherwise, `std::remove_cvref_t<Seq>::value_type` if that is well-formed and names a type
 * Otherwise, `std::remove_cvref_t<element_t<Seq>>` if that is well-formed
 * Otherwise, `value_t<Seq>` is ill-formed

 The *value type* of a sequence is that type that is used to "save" an element for later re-use. For example, if a sequence has element type `int const&`, then its corresponding value type would normally be `int`. The value type should be an object type, not a reference.

Flux provides the ability to customise the value type, but this is normally only needed for specialised adaptors like `zip`. Most sequence implementations do not need to provide this themselves.

## `distance_t` ##

```cpp
using distance_t = flux::config::int_type; // usually std::ptrdiff_t
```
Flux uses a single signed integer type, aliased as `distance_t`, to represent all distances, sizes, offsets and so on in the library. This will usually be machine word sized i.e. `int64_t` on a 64-bit machine or `int32_t` on a 32-bit machine. It can optionally be configured to be a larger signed int type: see [library configuration].

# Concepts #

## `cursor` ##

```cpp
template <typename Cur>
concept cursor = std::movable<Cur>;
```

In Flux, a *cursor* is an object that represents a position of an element in a sequence (or, more precisely, a position *between* two elements in a sequence, or at the beginning or end). Flux requires only that basic cursors are *movable* (that is, move-constructible, move-assignable and destructible), but it is assumed that these operations are "cheap".

## `regular_cursor` ##

```cpp
template <typename Cur>
concept regular_cursor = cursor<Cur> && std::regular<Cur>;
```

A *regular cursor* is a cursor that is additionally a *regular type* -- that is, it is default constructible, copy-constructible, copy-assignable and equality-comparable. Regular cursors may be copied within algorithm implementations, so copying should be "cheap".

The equality operator for `regular_cursor`s belonging to the same sequence should return `true` if the cursors represent the same position, and `false` otherwise.

A sequence whose cursor type satisfies `regular_cursor` is assumed to be a *multipass sequence* unless specifically disabled with `disable_multipass`.

## `ordered_cursor` ##

```cpp
template <typename Cur>
concept ordered_cursor =
    multipass_cursor<Cur> &&
    std::three_way_comparable<Cur, std::strong_ordering>;
```

An *ordered cursor* is a regular cursor which is additionally *totally ordered* and may be compared using the "spaceship" operator `<=>`. For two `ordered_cursor`s `a` and `b` belonging to the same sequence, `a <=> b` should return `std::strong_ordering::less` if `a` represents a position earlier in the sequence, `greater` if `b` represents a position earlier in the sequence, and `equal` otherwise.

# `sequence` #

```cpp
template <typename Seq>
concept sequence =
    requires (Seq& seq) {
        { Traits<Seq>::first() } -> cursor;
    } &&
    requires (Seq& seq, cursor_t<Seq> const& cur) {
        { Traits<Seq>::is_last(seq, cur) } -> std::same_as<bool>;
        { Traits<Seq>::read_at(seq, cur) } -> /*can-reference*/
    } &&
    requires (Seq& seq, cursor_t<Seq>& cur) {
        { Traits<Seq>::inc(seq, cur) };
    } &&
    std::signed_integral<distance_t<Seq>> &&
    std::common_reference_with<element_t<Seq>&&,
                               rvalue_element_t<Seq>&&>;
```

# `multipass_sequence` #

* ```cpp
  template <typename Seq>
  concept multipass_sequence =
     sequence<Seq> &&
     regular_cursor<cursor_t<Seq>> &&
     not /*disable-multipass<Seq>*/
  ```

A *multipass sequence* is a sequence which supports separate iteration by two or more cursors independently. A container is typically a multipass sequence; a `std::istream` is a non-multipass sequence, also known as a *single-pass* sequence.

By default, Flux assumes that a sequence is multipass if its cursor satisfies `regular_cursor` (that is, it is default-constructible, copyable and equality-comparable). It is recommended that single-pass sequences make their cursors move-only.

Sometimes a sequence's cursor type may satisfy `regular_cursor`, even though the sequence itself is semantically only single-pass. In this case, the sequence can explicitly opt-out of multipass behaviour either by

 * providing a variable template specialisation
    ```cpp
    template <>
    inline constexpr bool flux::disable_multipass<SeqType> = true;
    ```

 * or, providing a `static constexpr bool` member variable `Traits<Seq>::disable_multipass = true`.

# `bidirectional_sequence`

```cpp
template <typename Seq>
bidirectional_sequence =
    multipass_sequence<Seq> &&
    requires (Seq& seq, cursor_t<Seq>& cur) {
        { Traits<Seq>::dec(seq, cur); }
    }
```

A *bidirectional sequence* is a multipass sequence which allows cursors to be *decremented* as well as *incremented* -- that is, one which allows backwards iteration.

# `random_access_sequence` #

```cpp
template <typename Seq>
concept random_access_sequence =
    bidirectional_sequence<Seq> &&
    requires (Seq& seq, cursor_t<Seq>& cur, distance_t const& offset) {
        { Traits<Seq>::inc(seq, cur, offset) }
    } &&
    requires (Seq& seq, cursor_t<Seq> const& cur) {
        { Traits<Seq>::distance(seq, cur, cur) } -> std::same_as<distance_t>;
    };
```

# `contiguous_sequence` #

```cpp
template <typename Seq>
concept contiguous_sequence =
    random_access_sequence<Seq> &&
    std::is_lvalue_reference_v<element_t<Seq>> &&
    std::same_as<value_t<Seq>, std::remove_cvref_t<element_t<Seq>>> &&
    requires (Seq& seq) {
        { Traits<Seq>::data() } -> std::same_as<std::add_pointer_t<element_t<Seq>>>;
    };
```

# `bounded_sequence` #

```cpp
template <typename Seq>
concept bounded_sequence =
    sequence<Seq> &&
    requires (Seq& seq) {
        { Traits<Seq>::last(seq) } -> std::same_as<cursor_t<Seq>>;
    };
```

# `sized_sequence` #

```cpp
template <typename Seq>
concept has-custom-size = // Exposition-only
    requires (Seq& seq) {
        { Traits<Seq>::size(seq) } -> std::convertible_to<distance_t>;
      };

template <typename Seq>
concept sized_sequence =
    sequence<Seq> &&
    (
        has-custom-size<Seq> ||
        (random_access_sequence<Seq> && bounded_sequence)
    );
```

# `writable_sequence_of` #

```cpp
template <typename Seq, typename T>
concept writable_sequence_of =
    sequence<Seq> &&
    requires (element_t<Seq> elem, T&& item) {
        { elem = std::forward<T>(item) } -> std::same_as<element_t<Seq>&>;
    };
```

# `infinite_sequence` #

# `adaptable_sequence` #

