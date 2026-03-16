# tree-sitter-masm

A [tree-sitter](https://tree-sitter.github.io/) grammar for Miden Assembly, the assembly language for the [Miden VM](https://github.com/0xMiden/miden-vm).

## Supported syntax

- Procedures (`pub proc`, `proc`), entrypoints (`begin ... end`)
- Imports (`use`), re-exports (`pub use`)
- Constants (`const NAME = expr`), including `event("...")` values
- Type declarations (`pub type name = struct { ... }`)
- Annotations (`@locals(N)`)
- Typed parameters and return types, including named tuples
- All Miden VM opcodes (arithmetic, boolean, comparison, stack, u32, hashing, memory, control flow, etc.)
- Control flow (`if.true ... else ... end`, `while.true ... end`, `repeat.N ... end`)
- Invocations (`exec.path`, `call.path`, `syscall.path`, `procref.path`)
- Doc comments (`#!`) and regular comments (`#`)

## Usage

```bash
npm install
npx tree-sitter generate
npx tree-sitter parse example.masm
```

Or with the Rust `tree-sitter` CLI:

```bash
tree-sitter generate
tree-sitter parse example.masm
```

## License

MIT
