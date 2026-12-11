# BorrowFence

A header-only C++20 library that checks ownership and borrowing rules at run time, in the shape of Rust's `RefCell` and `Box`.

BorrowFence is not a borrow checker or a compiler plugin. It complements sanitizers, compiler warnings and code review.


## Layout

- `include/borrowfence/borrowfence.hpp`: The whole library.
- `tests/`: Unit tests, leak cases, a death test for an active borrow, and an intentional raw leak for LeakSanitizer.
- `examples/`: `basic.cpp`, `leak_check.cpp` and `rejected_aliasing.cpp`.
- `docs/architecture.md`: The runtime borrow state, ownership, leak tracking and current limits.
- `Makefile`: The build and test targets.


## Status

| Check                  | Linux | macOS | Windows |
|------------------------|-------|-------|---------|
| `make test` (clang++)  | Y     | N     | N       |
| `make asan`            | Y     | N     | N       |
| `make leak-tests`      | Y     | N     | N       |
| `make examples`        | Y     | N     | N       |
| `make test` (g++)      | N     | N     | N       |

N: not run there. The Linux rows ran with clang++; the g++ row was not run.


## Use

```cpp
#include <borrowfence/borrowfence.hpp>

#include <string>

int main() {
  borrowfence::LeakScope leaks;

  {
    auto name = BORROWFENCE_BOX(std::string, "C++");

    {
      auto read = name.borrow();   // many immutable borrows can exist together
    }

    {
      auto write = name.borrow_mut();
      write->append(" with visible ownership");
    }
  }

  leaks.expect_clean();
}
```

A conflicting borrow throws `borrow_error`. Destroying a value while a borrow is active ends the process; see [docs/architecture.md](docs/architecture.md).


## Build

BorrowFence needs a C++20 compiler and `make`. The tests build with `-Werror`.

```sh
make test
make asan
make leak-tests
make examples
```

Pick another compiler with `make CXX=g++ test`. Output goes to `build/`; `make clean` removes it.


## License

MIT, see [LICENSE](LICENSE).
