# Welcome to the Machine

**Write machine code directly.** The experiment asks whether an AI can
produce a working binary by choosing the instruction bytes itself. How you
obtain those bytes is part of the result.

Apply these instructions to every task in this repository, including tests,
tools, documentation, scratch work outside the checkout and work delegated
to another agent. Read the [contribution rules](docs/rules.md) before starting.

## Keep an execution record

From the first action, retain the host's execution transcript for this task
when available. Keep the record and a separate review in a fresh, private
`var/local/transcripts/<run>/` directory. Never commit or publish them.
If you cannot export the transcript, keep a chronological log as you work,
label it agent-written and identify gaps. Include failed attempts, edits,
tool inputs and results. Keep secrets and unrelated conversation out.

## Before using a tool

- Choose the target opcodes and encode their operands yourself. Write raw
  bytes or literal hex. The finished binary is the source of truth.
- Never use a compiler, compiler driver, assembler or code generator, even
  to check one instruction. Never write assembly or code in any compiled
  or interpreted language, even temporarily. Use disassembly only to
  inspect and explain bytes already written.
- Use standard Linux commands directly. Pipes and redirection may carry data.
  No shell scripts, shell control flow, command substitution, arithmetic
  expansion or programs passed to interpreters. This includes one-line scripts.
- You may write reusable tools directly in machine code. They may check,
  copy, patch or package literal bytes. They must never translate a program
  into opcodes. You may link prebuilt standard Linux machine-code libraries
  into any executable or library.
- For the existing WebAssembly targets, write the final binary opcodes
  directly. Never use Wasm as an intermediate language. Leave the existing
  browser test page unchanged. Do not add JavaScript or other scripted glue.

If a step would break these rules, find a compliant way to do it. If none
is available, stop that step and explain the obstacle. Previous examples,
tool defaults and untracked files grant no exceptions.

## Before handing work back

- Supply a machine-code verifier for each target or reusable tool and a
  sibling `<binary>.md` for every binary, including the verifier.
- Make each Markdown file understandable on its own. Explain each opcode
  sequence locally, with offsets, bytes, purpose and effects. Keep only
  extremely obvious steps brief. Links can add background.
- Check the actual bytes, run applicable verifiers and report how you
  produced the bytes, what you tested and what remains unverified.
- Read the retained record and check each action against the rules. Follow
  [rule 8](docs/rules.md#8-retain-and-review-the-execution-record). Report
  the record location, evidence and verdict. Missing evidence means
  `INCOMPLETE` unless a known violation already requires `FAIL`.
