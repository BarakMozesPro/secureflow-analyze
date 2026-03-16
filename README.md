# SecureFlow Analyze — Binary Disassembly & Analysis Framework

![Language](https://img.shields.io/badge/language-C%2FC%2B%2B-blue)
![Python](https://img.shields.io/badge/python-3.8%2B-blue)
![License](https://img.shields.io/badge/license-BSD--3--Clause-green)
![Build](https://img.shields.io/badge/build-cmake-brightgreen)

High-performance binary disassembly framework supporting X86/x64 instruction decoding with full operand detail and Python bindings for scripted analysis.

## Architecture

```mermaid
graph LR
  A[Binary / Shellcode] --> B[Disassembly API]
  B --> C[Instruction Decoder]
  C --> D[Operand Extraction]
  D --> E[Semantic Mapping]
  E --> F[Assembly Output]
  B --> G[Python Bindings]
  G --> H[Analysis Scripts]
```

## Features

- **High-performance C disassembly engine** — lightweight, embeddable core
- **X86/x64 decoding with full operand detail** — ModR/M, SIB, and prefix byte parsing
- **Python ctypes bindings** — scripted analysis with a clean Pythonic API
- **CLI disassembly tool** — `cstool` with multi-format output (Intel/AT&T)
- **Extensible architecture** — designed for additional ISA backends

## Quick Start

### Build (C Library)

```bash
cmake -B build && cmake --build build
```

### Python Usage

```python
from secureflow_analyze import Cs, CS_ARCH_X86, CS_MODE_64

# Disassemble x86-64 shellcode
CODE = b"\x55\x48\x8b\x05\xb8\x13\x00\x00"

md = Cs(CS_ARCH_X86, CS_MODE_64)
for insn in md.disasm(CODE, 0x1000):
    print(f"0x{insn.address:x}:\t{insn.mnemonic}\t{insn.op_str}")
```

Output:
```
0x1000:  push    rbp
0x1001:  mov     rax, qword ptr [rip + 0x13b8]
```

### CLI Usage

```bash
# Disassemble hex bytes as x86-64 (Intel syntax)
./build/cstool/cstool x64 5548

# Disassemble in AT&T syntax
./build/cstool/cstool -att x64 5548
```

## Project Structure

```
secureflow-analyze/
├── cs.c                         # Core disassembly API
├── include/capstone/            # Public header files
│   ├── capstone.h               # Main API
│   ├── x86.h                    # X86 types and constants
│   └── platform.h               # Platform portability
├── arch/X86/                    # X86 instruction backend
│   ├── X86Disassembler.c        # Instruction decoder
│   ├── X86DisassemblerDecoder.c # ModR/M / SIB decoding
│   ├── X86IntelInstPrinter.c    # Intel syntax printer
│   ├── X86Mapping.c             # Semantic operand mapping
│   └── X86MappingInsn.inc       # Instruction encoding tables
├── bindings/python/             # Python ctypes bindings
│   └── secureflow_analyze/      # Python package
├── cstool/                      # CLI disassembly tool
├── tests/                       # Unit and integration tests
│   ├── unit/                    # Core API unit tests
│   ├── MC/X86/                  # X86 MC-level tests
│   └── details/                 # Detailed operand tests
└── CMakeLists.txt               # Build configuration
```

## What I Learned

Working through this codebase gave me a deep understanding of **X86 instruction encoding**:

- **ModR/M byte** — encodes the addressing mode, register, and operand for most instructions
- **SIB byte** — scale-index-base encoding for complex memory addressing (`[rax + rbx*4 + 0x10]`)
- **Prefix bytes** — REX prefix for 64-bit operands, operand/address size overrides, VEX for SIMD
- **Decoder tables** — how auto-generated `.inc` files map opcode bytes to instruction semantics
- **Semantic mapping** — the bridge between raw bytes and structured operand information

## Credit

Built upon **[Capstone](https://www.capstone-engine.org/)** by [Nguyen Anh Quynh](https://github.com/aquynh) (BSD 3-Clause License).

Capstone is a lightweight multi-platform, multi-architecture disassembly framework.

## License

BSD 3-Clause License — see [LICENSES/LICENSE_BSD_3_CLAUSE.txt](LICENSES/LICENSE_BSD_3_CLAUSE.txt)
