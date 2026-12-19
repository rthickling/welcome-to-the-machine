# Wrap literal x86-64 bytes as a dynamically linked Linux executable

Run `./mkdyn imports code data > app`, check the exit status and use
`chmod +x app`. All three inputs are binary files. Output is exactly
131072 bytes on success. Failure exits one. Discard any partial output.
There is no instruction translation, patching or disassembly.

* The first two bytes of imports are the library count (1–4) and symbol
  count (1–24). Follow them with the library names in order and then the
  symbol names in order, each nonempty and zero terminated. The names
  including terminators may total 639 bytes. The loader searches the
  libraries by name, so use trusted dependencies.
* Data may contain 0–61440 bytes. Its first byte maps at 401000 hex.
* Code contains 1–65536 bytes starting at the ELF entry 410000. Supply
  final machine instructions with their final address operands. At
  entry the initial Linux stack contains argc, argv and environment.
  Use System V AMD64 library calls with the stack 16-byte aligned before
  calling. Imported pointers occupy consecutive eight-byte slots at
  420000 in symbol order. The rest of that 64 KiB page range is zeroed
  writable storage. No writable page is executable.

For example these commands import getpid from libc, call it and exit
zero. The code loads the pointer from 420000 with an indirect call,
clears edi and selects Linux exit number 60 in eax.

```text
printf '\001\001libc.so.6\0getpid\0' > imports
printf 'ff14250000420031ffb83c0000000f05' | xxd -r -p > code
./mkdyn imports code /dev/null > app
./elfcheck app
```

## Wrapper layout

All offsets are hexadecimal. This 4096-byte tool is a static ELF64
x86-64 executable. Its 40-byte header sets entry 300100. Three 38-byte
program headers at 40, 78, b0 map file 0–fff at 300000 read/execute,
reserve 3000000 zeroed bytes read/write at 410000, and request a
non-executable stack. Gaps are zero. Output is staged at 500000 in
rbx. Linux 0f05 uses eax for the number, rdi, rsi, rdx for arguments
and rax for a signed result. Writes to 32-bit registers zero-extend.
Calls and branches add signed displacements to the next address.

## Read the three spans

```text
0100: 48833c2404 0f85f5000000 bb00005000 | Require three paths or fail at 0200. Anchor output.
0110: be00083000 4889df b9b0010000 f3a4 | Copy the fixed ELF prefix at 0800 through the interpreter padding.
011f: 488b7c2410 be7f045000 ba81020000 e8cd030000 | Read up to 641 bytes of imports via 0500.
0133: 83f806 0f82c4000000 448d807f045000 | Require two counts and at least two nonempty names. Set the exclusive end in r8d.
0143: 440fb6a37f040000 440fb6ab80040000 | Preserve library count r12d and symbol count r13d.
0153: 418d4c24ff 83f903 0f879f000000 | Require one through four libraries.
0161: 418d4dff 83f917 0f8792000000 | Require one through 24 symbols.
016e: c6838004000000 418d4501 8983b4010000 ff83b0010000 | Start strings with zero. Store chain count including null and increment the zero bucket count to one.
0185: be81045000 bf40095000 4531f6 | Start at first name and dynamic directory. Zero library index.
0192: c70701000000 89f0 2d80045000 894708 | Set NEEDED and its string offset.
01a2: e879030000 83c710 41ffc6 4539e6 72e0 | Consume a name via 0520, advance entry, repeat at 0192.
01b2: 56 be000a3000 b914000000 f348a5 5e | Preserve name cursor while copying ten dynamic pairs at 0a00.
01c1: 4489c0 2d80045000 48894798 | Store total string size, including initial zero, at STRSZ.
01cd: 496bc518 488947c8 | Place 24 times symbol count in RELASZ.
01d5: 4531f6 bf38025000 ba00075000 eb3c | Start symbol index zero, symbol after null, first relocation. Continue at 0220.
0200: bf01000000 b83c000000 0f05 | Exit one.
```

## Construct only loader data

```text
0220: 89f0 2d80045000 8907 c6470412 | Store symbol name offset and global function type. Value and section remain undefined.
022d: 428d04f500004200 8902 c7420806000000 | Destination is 420000 plus eight times index. Relocation type is GLOB_DAT.
023e: 41ffc6 4489720c e8d6020000 | Write one-based symbol index and consume the name via 0520.
024a: 4883c718 4883c218 4539ee 72c9 | Advance both tables by 24, looping at 0220.
0257: 4c39c6 75a4 | Fail at 0200 on trailing metadata.
025c: 488b7c2418 be00005100 ba00000100 e890020000 | Read code verbatim into the execute segment at output +10000 via 0500.
0270: 85c0 748c 488b7c2420 be00105000 ba00f00000 e878020000 | Reject empty code. Read passive data at output +1000.
0288: 4889de ba00000200 bf01000000 | Point to the entire zero-padded image for standard output.
0295: b801000000 0f05 83f8fc 74f4 | Write and retry EINTR at 0295.
02a1: 85c0 0f8e57ffffff 4801c6 29c2 75e5 | Fail at 0200 on nonprogress. Advance by bytes written and repeat at 0295 while bytes remain.
02b0: 31ff b83c000000 0f05 | Exit zero.
```

## Bounded input helpers

```text
0500: 4989f1 4189d2 31f6 b802000000 0f05 | Retain destination and capacity in r9 and r10d. Open path read-only.
050f: 83f8fc 74f4 85c0 0f88e4fcffff 89c7 eb20 | Retry interruption at 0508, reject errors at 0200 or continue at 0540 with the fd.
0520: 4c39c6 7315 803e00 7410 | Reject a missing or empty string at 053a.
052a: ac 84c0 7408 4c39c6 72f6 eb04 | Read and advance until zero. Repeat at 052a only below r8, otherwise fail.
0537: c3 | Return just past the terminator.
053a: e9c1fcffff | Go to failure at 0200.
0540: 4531db 4c89ce 4531c0 | Clear counters and set destination. r8d accumulates bytes across reads.
0549: 4489d2 ffc2 4429c2 74e7 | Request remaining capacity plus one. A filled probe fails at 053a.
0553: 31c0 0f05 83f8fc 74ed 85c0 78da 7408 | Read, retry interruption at 0549, fail at 053a or finish at 056a on EOF.
0562: 4101c0 4801c6 ebdf | Add progress, advance and repeat at 0549.
056a: b803000000 0f05 85c0 75c5 4489c0 c3 | Close once. On success return count, otherwise fail at 053a.
```

## Output metadata

The passive prefix at 0800–09af copies to file 0–1af. The ELF header
selects ET_EXEC, machine 62, entry 410000 and six program headers.
At 40 the interpreter points at /lib64/ld-linux-x86-64.so.2 at 190.
At 78 the initial mapping covers 10000 read-only bytes from 400000.
At b0 the next 10000 bytes map read/execute at 410000. At e8 zero
file bytes and 10000 bytes of read/write memory start at 420000.
At 120 the dynamic header describes e0 bytes at offset 940. The BSS
and file intervals are disjoint. At 158 the stack is read/write.

The hash begins at 1b0 with one empty bucket and up to 25 zero chains.
Symbols start at 220, strings at 480, relocations at 700 and dynamic
entries at 940. The ten little-endian tag/value pairs at 0a00–0a9f
follow the variable NEEDED list. They locate the hash, strings and
symbols, give the patched string length and 24-byte symbol stride,
locate RELA, give its patched size and stride, request immediate binding
and end with a null pair. Byte 47f retains the library count in padding.
```text
0a00: 0400000000000000b001400000000000 05000000000000008004400000000000 06000000000000002002400000000000
0a30: 0a000000000000000000000000000000 0b000000000000001800000000000000 07000000000000000007400000000000
0a60: 08000000000000000000000000000000 09000000000000001800000000000000 18000000000000000000000000000000
0fff: 00
```
