---
name: Bug report
about: Report a reproducible problem with the project on Linux
title: ""
labels: bug
assignees: ""
---

**Describe the bug**
A clear and concise description of what went wrong and what you observed.

**Environment**

- Linux distribution and version: [e.g. Ubuntu 24.04, Fedora 40, Arch Linux (rolling)]
- Kernel: [output of `uname -r`]
- Compiler and version: [output of `g++ --version` or `clang++ --version`]
- CMake version: [output of `cmake --version`]
- C++ standard used: [e.g. C++17, C++20]
- Project version or commit: [e.g. v2.1.0, or output of `git rev-parse --short HEAD`]

**Minimal reproduction**
Provide the smallest program that shows the problem.

1. Clone the repository and check out the version or commit above.
2. Configure and build with the commands below:

```bash
# Replace with the exact commands you ran
cmake -S . -B build -DCMAKE_BUILD_TYPE=Debug
cmake --build build
./build/your_binary
```

3. Describe what happened.

**Source code**
Paste a minimal, self-contained example, such as a `main.cpp` that does not depend on the rest of the project if possible.

```cpp
// minimal reproducer here
```

**Command output**
Paste the full build and run output, including compiler errors and warnings. For long logs, wrap them in `<details>` tags so the issue stays readable.

```text
paste output here
```

**Sanitizer or Valgrind output**
If the bug may involve undefined behavior, memory errors, or data races, run the program under AddressSanitizer, UndefinedBehaviorSanitizer, ThreadSanitizer, or Valgrind and paste the report. Delete this section if it does not apply.

**Expected behavior**
A clear and concise description of what you expected to happen.

**Additional context**
Add any other information, such as the GDB backtrace, relevant CMake options, or things you have already tried. You can attach files by dragging them into this box.

**Preconditions for fixing**
_This section is filled in by the maintainers._
