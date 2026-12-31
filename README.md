# Hi, I'm Lalit Naidu 👋

### C++ Developer | Systems Programming | Open-Source Contributor

Building reliable software through C++, testing, debugging and open-source contributions.

**Languages & Tools:** C++ · Python · C · CMake · Linux · Git

I'm passionate about software development, problem-solving, and contributing to real-world open-source projects. I enjoy exploring codebases, fixing bugs, writing tests, and building reliable software.

## 🚀 Currently Working On

- Sparse matrix algorithms and validation.
- C++ testing and reliability.
- RISC-V verification.
- Open-source contributions.

 🛠️ Technologies & Tools

- **Languages:** C++, Python
- **Build Tools:** CMake
- **Testing:** pytest, C++ testing
- **Tools:** Git, GitHub
- **Interests:** Open Source, Software Engineering, Debugging, Testing

 ## 🌍 Open-Source Work

Contributing bug fixes, validation, testing, memory safety and developer tooling to open-source projects.

### 1. Testing, Validation & Input Handling

- [rv-sparse #75 — Add CSR validation tests](https://github.com/merledu/rv-sparse/pull/75)
  Added regression tests for valid and invalid CSR inputs, including zero-NNZ cases and pointer validation.

- [rv-sparse #85 — Fix invalid CSR datatype validation](https://github.com/merledu/rv-sparse/pull/85)
  Added datatype range checks and regression tests for invalid CSR datatype values.

- [argparse #456 — Reject empty floating-point arguments](https://github.com/p-ranav/argparse/pull/456)
  Improved floating-point input validation and added regression tests for float, double and long double.

- [FissionRV #13 — Test unsigned LSQ load forwarding](https://github.com/merledu/FissionRV/pull/13)
  Added SystemVerilog testbench coverage for unsigned byte and halfword forwarding and zero extension.

### 2. Bug Fixes & Error-Handling Reliability

- [rv-sparse #95 — Fix vector allocation failure handling](https://github.com/merledu/rv-sparse/pull/95)
  Improved malloc/realloc failure handling, overflow checks and cleanup, with failure-path regression tests.

- [rv-sparse #96 — Fix CSR validation in SpGEMM work estimation](https://github.com/merledu/rv-sparse/pull/96)
  Added CSR validation for both input matrices and regression tests for invalid column indices.

- [SmaxKernels #57 — Handle unsupported MKL status](https://github.com/DanecLacey/SmaxKernels/pull/57)
  Improved MKL status handling without exiting on unsupported status values.

### 3. Memory Management & Sparse Matrix Logic

- [rv-sparse #92 — Fix memory leak when reusing SpGEMM output](https://github.com/merledu/rv-sparse/pull/92)
  Improved output ownership and cleanup when reusing SpGEMM results, with repeated-call regression tests.

### 4. Compatibility, Test Infrastructure & Developer Tooling

- [neural-sparse-cpp #64 — Add historical disk-seismic v1 compatibility fixture](https://github.com/opensearch-project/neural-sparse-cpp/pull/64)
  Added historical fixtures and regression coverage for disk-seismic compatibility.

- [neural-sparse-cpp #65 — Add Seismic fixture generator](https://github.com/opensearch-project/neural-sparse-cpp/pull/65)
  Added an optional CMake target to generate Seismic fixtures and expected search results.

### Python

- [pytest #15595 — Subtest skip reporting clarification](https://github.com/pytest-dev/pytest/issues/15595)
  Proposed a documentation clarification about skipped subtests. PR not submitted yet.

📫 Connect With Me

- **GitHub:** [@naidulalit97-alt](https://github.com/naidulalit97-alt)

---

*Learning continuously. Building consistently. Contributing to open source.*
