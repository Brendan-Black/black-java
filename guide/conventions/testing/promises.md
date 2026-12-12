# Java: test what you promise

- **Package-private is the [default](../design/restrictive-defaults.md)**, and a test in the same package can see it.
  Don't loosen a `private` member to package-private, or mark it `@VisibleForTesting`, so a test can call it: test
  through the member that uses it.
- **No reflection into private fields** (`setAccessible(true)`) to read or set state.
- **Sort an unordered result before comparing**: `assertEquals(List.of(a, b), actual.stream().sorted().toList())`.
  Copying it into a `Set` would hide a duplicate.
