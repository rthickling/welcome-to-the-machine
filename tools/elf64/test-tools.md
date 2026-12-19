# Native verification of elfcheck, mkdyn and binrun

From the directory containing all four executables, run
`./test-tools NEW` with a **new directory name** on a filesystem
permitting execution. The test creates it privately and leaves the
fixtures there for inspection. Success exits zero, any failure exits one.
It needs x86-64 Linux with execveat, the standard dynamic loader, libc,
/bin/true, /bin/false and /bin/sleep. It runs real child processes.

## Binary map

The static verifier has an ELF64 x86-64 header at 00–3f, entry 300100.
Its three 38-byte program headers at 40, 78 and b0 map file 0–fff
read/execute at 300000, reserve 3000000 zero bytes at 410000 read/write,
and request a non-executable stack. Gaps are zero. All offsets here are
hex. The original tools directory descriptor stays in r15d. Current
directory changes to NEW. The generated executable is read back at
500000. 410000 holds wait status and 420000 holds captured output.

Linux 0f05 takes the operation in eax, arguments in rdi, rsi, rdx, r10,
r8 and r9 and returns a signed result in rax. rcx and r11 are clobbered.
32-bit writes zero-extend. e8 calls, e9 jumps and conditional branches
use signed displacements from the following instruction. Internal calls
preserve r12–r15 and rbx unless explicitly described.

## Setup and wrapping test

```text
0100: 48833c2402 0f85f5000000 bf000c3000 be00000100 | Require NEW or fail at 0200. Request current directory.
0115: b802000000 0f05 85c0 0f88dc000000 4189c7 | Open and retain the tools directory.
0127: 488b7c2410 e8cf050000 b850000000 0f05 85c0 0f85c0000000 | Create NEW through 0700 and chdir into it.
0140: bf400c3000 be000d3000 ba19000000 e8ec050000 | Write the binary import manifest via 0740.
0154: bf500c3000 be200d3000 ba26000000 e8d8050000 | Write 38 bytes of literal test code.
0168: bf600c3000 be500d3000 ba03000000 e8c4050000 | Write three passive data bytes.
017c: bf000e3000 31f6 ba01000000 e873060000 | Run mkdyn through 0800 with stdout going to demo. Require exit zero.
018d: bf700c3000 be00005000 ba00000200 e8df070000 | Read exactly 20000 bytes via 0980.
01a1: be200d3000 bf00005100 b926000000 f3a6 754c | Compare the complete supplied code at file offset 10000.
01b4: be500d3000 bf00105000 b903000000 f3a6 7539 | Compare the passive data at file offset 1000.
01c7: bb00005000 817b1800004100 752b | Set image base in rbx. Require entry 410000.
01d5: 81bb0007000000004200 751f | Require first relocation destination 420000.
01e1: 81bb1807000008004200 7513 eb31 | Require second destination 420008. Continue at 0220.
0200: bf01000000 b83c000000 0f05 | Exit one.
0220: bf300e3000 31f6 31d2 e8d2050000 | Run elfcheck on demo. Require success.
022e: bf500e3000 31f6 ba02000000 e8c1050000 | Execute demo in NEW and capture stdout. Both imports must be callable.
023f: bf500d3000 e8b7070000 | Require exactly Hi and newline via 0a00.
0249: 41bc000f3000 eb0f | Address the malformed fixture table and continue at 0260.
```

## Independent mutations

Each 16-byte row at f00 gives a file offset, a replacement dword,
the expected exit and a pointer to the expected diagnostic. Saving
and restoring one original dword prevents errors masking one another.

```text
0260: 458b2c24 4585ed 744e | Load mutation offset in r13d. Zero ends the sequence at 02b7.
0269: 468b342b 418b442404 4289042b | Save old value in r14d and install the replacement at image plus offset.
0276: bf800c3000 4889de ba00000200 e8b8040000 | Write the altered image to bad.
0288: 4689342b bf600e3000 418b742408 31d2 e863050000 | Restore the in-memory image, run elfcheck on bad and require the designated exit.
029d: 418b7c240c e859070000 4983c410 ebb3 | Verify stderr at 0a00, advance and repeat at 0260.
02b7: e944020000 | Continue with the slot collision at 0500.
0500: c6437c06 c683ec00000004 | Move write permission from the zero-fill region to the initial file-backed load.
050b: c7830007000040094000 | Aim the first relocation at the dynamic directory itself.
0515: bf800c3000 4889de ba00000200 e819020000 | Save this last inconsistent fixture through 0740.
0527: bf600e3000 be04000000 31d2 e8c8020000 | Require a collision, distinct from an out-of-range destination.
0538: bfe00f3000 e8be040000 e9b9fdffff | Require the first shared byte 940 and begin runner tests at 0300.
```

## File and process helpers

```text
0700: bec0010000 b853000000 0f05 85c0 0f85ecfaffff c3 | Create the named directory with mode 0700. Any failure exits through 0200.
0740: 4989f0 4189d1 be41020000 ba80010000 b802000000 0f05 | Save source and size. Open the named private fixture for write/create/truncate with mode 0600.
0757: 85c0 0f88a1faffff 89c7 4c89c6 4489ca | Reject open failure. Set fd, source and requested length.
0767: b801000000 0f05 4439c8 0f8589faffff | Require the full write. A short write fails the test.
0777: b803000000 0f05 85c0 0f857afaffff c3 | Close and require success.
0800: 4989f8 4189f1 4189d2 b839000000 0f05 | Preserve argv, expected status and mode. Fork.
0810: 85c0 0f88e8f9ffff 7446 | Fail on fork error or branch to child at 0860.
081a: 89c7 be00004100 31d2 4531d2 b83d000000 0f05 | Parent waits for the exact PID and captures status.
082d: 85c0 0f88cbf9ffff 41c1e108 44390c2500004100 0f85b9f9ffff c3 | Require a normal exit with exactly the expected high byte. Fail via 0200.
0860: bf900c3000 4183fa01 7505 bf700c3000 | Use log except that mkdyn writes demo.
0870: be41020800 bac0010000 b802000000 0f05 85c0 786b | Create/truncate capture with close-on-exec and mode 0700, else fail at 08f0.
0885: 89c7 be02000000 4585d2 7405 be01000000 | Redirect stderr by default, stdout for wrapper and demo.
0896: b821000000 0f05 85c0 784f | dup2 must succeed.
08a1: 4489ff 4183fa02 7505 bf9cffffff | Resolve tool names against original directory or demo against current directory.
08af: 498b30 4c89c2 4531d2 4531c0 b842010000 0f05 | execveat with the vector, empty environment and no flags.
08c2: eb2c | Failed execution goes to 08f0.
08f0: bfff000000 b83c000000 0f05 | Exit 255, distinct from every expectation.
0980: 4989f0 4189d1 31f6 b802000000 0f05 | Keep buffer and required size. Open for reading.
098f: 85c0 0f8869f8ffff 89c7 4c89c6 418d5101 | Fail at 0200 or request one extra byte to detect excess.
09a0: 31c0 0f05 4439c8 0f8553f8ffff e9c5fdffff | Require exact size then tail-close at 0777.
0a00: 4889fd 31d2 | Keep expected string in rbp and zero its byte count.
0a05: 803c1700 7404 ffc2 ebf6 | Count expected bytes through the first terminator.
0a0f: 52 bf900c3000 be00004200 e861ffffff | Save length and read exactly that many log bytes via 0980.
0a1f: 59 4889ee bf00004200 f3a6 0f85d0f7ffff c3 | Restore count, compare bytes and fail at 0200 on any difference.
```

## Runner assertions

Use /bin/true to preserve the fixture unchanged. The expected directory
then changes independently. All filenames and vectors are given below.

```text
0300: bfa00c3000 e8f6030000 bfa40c3000 e8ec030000 bfa80c3000 e8e2030000 | Create i, e and z via 0700.
031e: bfb00c3000 be600d3000 ba03000000 e80e040000 | Write abc in i/x.
0332: bfb40c3000 be600d3000 ba03000000 e8fa030000 | Write identical e/x.
0346: be800e3000 bf00004500 b908000000 f348a5 | Copy eight pointers to writable space. The next zero ends argv.
0358: 31f6 e8a1020000 | Run in w0 via 0600. Require status zero.
035f: bfb40c3000 be640d3000 ba03000000 e8cd030000 | Change the middle byte to x.
0373: be06000000 e883020000 bf000b3000 e879060000 | w1 must report difference at byte one.
0387: bfb40c3000 be680d3000 ba04000000 e8a5030000 | Make the expected result one byte longer.
039b: be06000000 e85b020000 bf300b3000 e851060000 | w2 must report byte three.
03af: c7042510004500a80c3000 be04000000 e83c020000 | Use empty z as input. Require missing file in w3.
03c4: bf600b3000 e832060000 | Require the missing name.
03ce: c7042510004500a00c3000 c7042518004500a80c3000 | Switch to i and empty expected z.
03e4: be05000000 e812020000 bf700b3000 e808060000 | Require unexpected file x in w4.
03f8: c7042518004500a00c3000 c7042530004500d00c3000 | Compare i with itself and use /bin/false.
040e: be03000000 e8e8010000 bf800b3000 e8de050000 | Require the wrong-status diagnostic in w5.
0422: c7042530004500e00c3000 be02000000 e8c9010000 | Run /bin/sleep 2 with a one-second timeout in w6.
0437: bf900b3000 e8bf050000 31ff b83c000000 0f05 | Require timeout message, then exit zero.
0600: bf00004500 31d2 e8f4010000 8304250800450004 c3 | Run the mutable vector through 0800, advance work name by four and return.
```

## Embedded bytes

The test executable's payload at d20 is raw x86-64, placed at 410000
by mkdyn. At d20 the indirect call invokes getpid via the first slot.
At d27, d2c and d31 set descriptor one, data pointer 401000 and count
three. At d36 the second indirect call invokes libc write through 420008.
At d3d clear edi, put 60 in eax and enter Linux to exit zero. The
loader has to resolve both symbols. The captured bytes must equal the
original passive data.

```text
0b00: 646966666572656e742078204020 30303030303030303030303030303031 0a | different x at hex one.
0b30: 646966666572656e742078204020 30303030303030303030303030303033 0a | different x at hex three.
0b60: 6d697373696e6720780a | missing x.
0b70: 756e657870656374656420780a | unexpected x.
0b80: 7374617475730a | status.
0b90: 74696d656f75740a | timeout.
0c00: 2e | Current directory.
0c10: 6d6b64796e | mkdyn.
0c20: 656c66636865636b | elfcheck.
0c30: 62696e72756e | binrun.
0c40: 696d706f727473 | imports.
0c50: 636f6465 | code.
0c60: 64617461 | data.
0c70: 64656d6f | demo.
0c80: 626164 | bad.
0c90: 6c6f67 | log.
0ca0: 69000000650000007a000000 | i, e, z.
0cb0: 692f7800652f7800 | i/x and e/x.
0cc0: 2f62696e2f74727565 | /bin/true.
0cd0: 2f62696e2f66616c7365 | /bin/false.
0ce0: 2f62696e2f736c656570 | /bin/sleep.
0cf0: 31000000300000003200 | Timeout 1, status 0, sleep 2.
0d00: 01026c6962632e736f2e360067657470696400777269746500 | One library and two symbols.
0d20: ff142500004200 bf01000000 be00104000 ba03000000 ff142508004200 31ff b83c000000 0f05 | Complete code span described above.
0d50: 48690a | Hi and newline.
0d60: 61626300617863006162636400 | abc, axc, abcd.
0d70: 77300000773100007732000077330000773400007735000077360000 | w0 through w6.
0e00: 100c300000000000 400c300000000000 500c300000000000 600c300000000000 | mkdyn imports code data.
0e30: 200c300000000000 700c300000000000 | elfcheck demo.
0e50: 700c300000000000 | demo.
0e60: 200c300000000000 800c300000000000 | elfcheck bad.
0e80: 300c300000000000 700d300000000000 a00c300000000000 a40c300000000000 f00c300000000000 f40c300000000000 c00c300000000000 f80c300000000000 | binrun w0 i e 1 0 /bin/true 2.
0f00: b4010000 1a000000 04000000 800f3000 | Excess chains overlap symbol zero at 220.
0f10: 38020000 ffffffff 05000000 900f3000 | Out-of-table name in symbol one at 238.
0f20: 0c070000 03000000 06000000 a00f3000 | Symbol index three outside the three-entry table at relocation 700.
0f30: 00070000 00004100 06000000 a00f3000 | Relocation points into executable code.
0f40: 18070000 00004200 04000000 b00f3000 | Second relocation reuses slot zero at 718.
0f50: b8090000 2f000000 03000000 c00f3000 | RELASZ is no longer divisible by 24.
0f60: a8090000 01074000 03000000 d00f3000 | Misaligned relocation table.
0f80: 30303030303232300a | Offset 220.
0f90: 30303030303233380a | Offset 238.
0fa0: 30303030303730300a | Offset 700.
0fb0: 30303030303731380a | Offset 718.
0fc0: 30303030303962300a | Offset 9b0.
0fd0: 30303030303961300a | Offset 9a0.
0fe0: 30303030303934300a | Offset 940.
0fff: 00 | Last padding byte.
```
