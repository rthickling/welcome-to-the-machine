# Compare a native program's files in a fresh directory

Use `./binrun NEW INPUT EXPECT SECONDS STATUS /absolute/target [args...]`.
NEW must not exist. INPUT and EXPECT are existing flat directories of
regular files, including empty files. Use separate, disjoint paths.
The runner creates NEW with mode 0700, copies INPUT there, runs the
target there and compares **all** remaining files to EXPECT. Include
unchanged inputs in EXPECT. NEW remains available for inspection.

Use trusted programs. The working directory is private, not a system
sandbox. Standard streams and the environment pass through. The target
must finish its own children. The timeout applies to the child, in
approximately one-second units from 1 to 3600. Status is decimal 0–255.
The runner accepts no shell commands. A relative executable name is
resolved after changing directory, so prefer an absolute path.

| Exit | Meaning |
| --- | --- |
| 0 | Exit status, names, contents and lengths matched. |
| 1 | Invocation, setup or file I/O error. |
| 2 | Child timed out. The runner kills its process group and reaps it. |
| 3 | Child failed to start, died by signal or returned a different status. |
| 4, 5 | Missing or unexpected file, named on standard error. |
| 6 | First differing file and zero-based hexadecimal offset on standard error. A length mismatch points at the first absent byte. |

## Layout

Hex offsets below are relative to 300000. ELF64 x86-64 executable
header 00–3f gives entry 300100. Three 38-byte program headers at 40,
78 and b0 map file 0–fff read/execute, reserve 3000000 zero bytes at
410000 read/write and request a non-executable stack. No libraries.
Unused gaps are zero. The static strings at e00 onward are listed below.
Registers written at 32 bits clear their upper halves. e8 and e9 add
signed offsets to the next instruction, as do conditional branches.
Linux 0f05 takes eax for the operation and rdi, rsi, rdx, r10 for the
first four arguments. It clobbers rcx and r11 and returns negative
errors in rax. Internal helpers preserve the outer directory cursors.

rbx holds 410000. Dword fields +0, +4, +8 are work, input and expected
descriptors, +c the tick budget, +10 expected exit, +14 wait status,
+18 child PID, +20 an eight-byte comparison offset and +28 a block
length. At +100 is a stat buffer. Directory entries occupy 420000,
source and destination blocks 430000 and 440000, each 64 KiB.

## Setup

```text
0100: bb00004100 48833c2407 0f82f0000000 | Set state. Require six positional arguments or fail at 0200.
0110: 488b7c2428 e8e6020000 85c0 0f84de000000 | Parse seconds via 0400. Reject zero.
0122: 6bc064 89430c 488b7c2430 e8ce020000 | Convert to hundredths. Parse expected status.
0132: 3dff000000 0f87c3000000 894310 | Refuse values above 255. Save expectation.
0140: 488b7c2418 e816030000 894304 | Open input at 0460 and retain descriptor.
014d: 488b7c2420 e809030000 894308 | Likewise for expected files.
015a: 488b7c2410 bec0010000 b853000000 0f05 85c0 0f858d000000 | Create NEW privately. Any failure including EEXIST goes to 0200.
0173: e8e8020000 8903 | Open the directory at 0460 and keep it.
017a: 448b6b04 448b33 31ed e878030000 | Scan input into work at 0500 in copy mode zero.
0188: b839000000 0f05 85c0 786d 0f8487000000 | Fork. Failure goes to 0200. Child starts at 0220.
0199: 894318 89c7 89c6 b86d000000 0f05 | Save PID. Also attempt setpgid(child, child) to close the scheduling race.
01a7: e954010000 | Wait at 0300.
0200: bf01000000 be000e3000 ba06000000 e9ec080000 | Setup failure. Print error through 0b00.
```

The child changes only its own current directory and process group.
All directory descriptors have close-on-exec set. Fatal setup errors
terminate the child with a signal, distinct from any expected exit.

```text
0220: 31ff 31f6 b86d000000 0f05 85c0 752f | Make this child a process group leader, else trap at 025e.
022f: 8b3b b851000000 0f05 85c0 7522 | fchdir to NEW, trapping on error.
023c: 488b7c2438 488d742438 488b0424 488d54c410 | Pass target path, argv beginning with target and envp after the original argv terminator.
024f: b83b000000 0f05 eb06 | execve replaces the child. Failure goes to 025e.
025e: b827000000 0f05 89c7 be09000000 b83e000000 0f05 0f0b | Get own PID and send SIGKILL to that PID to report failed setup without a core file. Trap if the signal is denied.
```

## Deadline and result

```text
0300: 8b7b18 488d7314 ba01000000 4531d2 b83d000000 0f05 | wait4 on this PID, status at +14, WNOHANG and no resource usage.
0316: 83f8fc 74e5 85c0 0f88ddfeffff 755b | Retry interruption at 0300, fail on error or inspect a completed child at 0380.
0325: ff4b0c 7819 bf800e3000 31f6 b823000000 0f05 ebc6 | Until budget expires at 0343, sleep 10 ms and poll at 0300.
0343: 8b7b18 f7df be09000000 b83e000000 0f05 | SIGKILL the child's process group.
0354: 8b7b18 31f6 31d2 4531d2 b83d000000 0f05 | Reap the child with a blocking wait.
0365: bf02000000 be100e3000 ba08000000 e987070000 | Print timeout and exit two via 0b00.
0380: 8b4310 c1e008 394314 7525 | Wait status must equal expected shifted eight, excluding signal deaths. Otherwise go to 03b0.
038b: 448b6b08 448b33 bd01000000 e864010000 | Compare from EXPECT to NEW via 0500 in mode one.
039c: 448b2b 448b7308 bd02000000 e853010000 eb18 | Scan NEW for extra names in mode two. Continue at 03c7.
03b0: bf03000000 be200e3000 ba07000000 e93c070000 | Print status and exit three via 0b00.
03c7: 31ff b83c000000 0f05 | Exit zero.
```

## Arguments

```text
0400: 31c0 803f00 7428 | Begin at zero. Reject an empty argument via 042f.
0407: 0fb617 83ea30 83fa09 771d | Require digit zero through nine.
0412: 6bc00a 01d0 3d100e0000 7711 | Accumulate decimal. Reject above 3600 before overflow.
041e: 48ffc7 803f00 75e1 c3 | Advance and repeat at 0407 through the terminator.
042f: e9ccfdffff | Fail at 0200.
0460: be00000900 b802000000 0f05 85c0 0f888cfdffff c3 | Open read-only with O_DIRECTORY and O_CLOEXEC. Report error at 0200 or return fd.
```

## Walk one directory

r13d is source fd, r14d peer, ebp mode. Linux getdents64 supplies a
two-byte entry stride at +10 and a terminated filename at +13. Each
directory is enumerated once. Looking up names by descriptor leaves
the enumeration position untouched.

```text
0500: 4489ef be00004200 ba00000100 b8d9000000 0f05 | Read a batch of directory entries.
0514: 83f8fc 74e7 85c0 0f88dffcffff 7451 | Retry EINTR, fail at 0200 or finish at 0574 on EOF.
0523: 41bc00004200 4d8d3c04 | Set r12 cursor and r15 exclusive end.
052d: 41807c24132e 7519 41807c241400 741c | Dispatch non-dot prefixes to 054e. Skip exactly dot.
053d: 6641817c24142e00 7412 | Also skip exactly double dot.
0547: eb05 | Other hidden names are real files.
054e: e8ad060000 eb04 | Process this name via 0c00. Continue at 0559.
0559: 410fb7442410 4901c4 4d39fc 72c6 eb97 | Advance by stride, loop within batch at 052d or refill at 0500.
0574: c3 | Return after all entries.
```

## Open one pair

All names come from kernel directory records, so they are single path
components. Reads use O_NOFOLLOW and O_NONBLOCK and require regular
files. The copy destination must be new. r8d and r9d hold the pair.

```text
0600: 4489ef e8f8010000 85c0 0f88f0fbffff 4189c0 | Open source through 0800, fail at 0200 or retain fd.
0613: 4489f7 85ed 7427 e8e1010000 85c0 782d | For copy mode go to 0641. Otherwise open peer and handle absence at 0650.
0623: 4189c1 eb58 000000000000000000 | Retain the peer and compare at 0680. The rest is padding.
0641: e86a000000 4189c1 eb35 | Create at 06b0 and continue at 0680.
0650: eb03 000000 bf04000000 be300e3000 ba08000000 e997030000 | Skip three padding bytes. Missing expected output. Pass class four and prefix to 0a00.
0669: bf05000000 be400e3000 ba0b000000 e983030000 | Unexpected output. Print name via 0a00.
0680: 48c7432000000000 eb36 | Reset absolute position and enter block loop at 06c0.
06b0: e8ab010000 c3 | Invoke exclusive create at 0860 and return fd.
06c0: 4489c7 be00004300 e833020000 894328 | Fill the first block via 0900. Preserve count.
06d0: 85ed 752c 85c0 7468 | Comparison goes to 0700. Copy EOF goes to 0740.
06d8: 89c2 be00004300 4489cf | Pass count, source bytes and new file.
06e2: b801000000 0f05 83f8fc 74f4 | Write and retry EINTR at 06e2.
06ee: 85c0 0f8e0afbffff 4801c6 29c2 75e5 ebc1 | Reject no progress at 0200. Complete short writes then repeat at 06c0.
0700: 4489cf be00004400 e8f3010000 8b4b28 | Read the second block. Put first length in ecx.
0710: 39c1 0f47c8 be00004300 bf00004400 | Compare only the common prefix, selecting the smaller count.
071f: 85c9 7406 f3a6 7539 eb00 | Empty or equal prefixes go to 0729. Difference goes to 0760.
0729: 3b4328 7535 85c0 740e 48014320 eb88 | Unequal lengths go to 0763. Equal EOF closes. Otherwise advance the absolute offset and repeat at 06c0.
0760: 48ffce | Back up to the actual mismatch. For unequal lengths rsi already points at the first absent byte.
0763: e918020000 | Report at 0980.
0740: 4489c7 e858010000 4489cf e950010000 | Close source and tail-close destination via 08a0.
```

## Descriptor helpers

```text
0800: 498d742413 ba00080200 b801010000 0f05 | openat directory and name with nonblocking, no-follow flags.
0811: 83f8fc 74ea 85c0 7823 | Retry EINTR at 0800 or return open failure at 083d.
081a: 89c7 be00014100 b805000000 0f05 85c0 7817 | fstat the open descriptor. Fail at 0843 on error.
082c: 8b4618 2500f00000 3d00800000 7508 89f8 | Check file type in st_mode. Require regular file at 0843. Return fd.
083d: c3 | Return result.
0843: e9b8f9ffff | Go to 0200.
0860: 498d742413 bac1000000 41ba80010000 b801010000 0f05 | Create one output using openat, O_WRONLY, O_CREAT, O_EXCL and 0600.
0877: 83f8fc 74e4 85c0 78c3 c3 | Retry interruption at 0860, otherwise reject errors via 0843 or return fd.
08a0: b803000000 0f05 85c0 0f8551f9ffff c3 | Close once and fail at 0200 if needed.
0900: 4531d2 | Clear r10d, total read into this block.
0903: ba00000100 4429d2 7417 31c0 0f05 | Read remaining bytes or finish at 0924 after 65536.
0911: 83f8fc 74ed 85c0 7811 7408 4101c2 4801c6 ebdf | Retry interrupt, reject errors at 092b, finish at EOF or advance count and destination then repeat.
0924: 4489d0 c3 | Return bytes read.
092b: e9d0f8ffff | Fail at 0200.
```

## Diagnostics

The first write helper takes a status in edi and a prefix in rsi, edx.
Diagnostic writes are best effort. A failed write cannot turn an error
into success.

```text
0980: 4881ee00004300 48037320 4889f0 | Convert the first buffer pointer to its absolute byte offset.
098e: bf0f034100 b910000000 | Address last output digit and set sixteen nibbles.
0998: 89c2 83e20f 8a92a00e3000 8817 48ffcf 48c1e804 e2ea | Translate via hex alphabet, move backwards, shift and repeat at 0998.
09ae: bf06000000 be500e3000 ba0a000000 eb41 | Select difference prefix and class six at 0a00.
0a00: 4189fd e878000000 498d742413 31d2 | Save status in r13d, write prefix at 0a80, locate current filename.
0a0f: 803c1600 7404 ffc2 ebf6 | Count filename bytes through the first zero.
0a19: e862000000 4183fd06 751e | Print the name. Only differences include a byte position.
0a24: be600e3000 ba03000000 e84d000000 | Write the separator.
0a33: be00034100 ba10000000 e83e000000 | Write sixteen digits.
0a42: 4489ef be700e3000 ba01000000 e9ac000000 | End the diagnostic with newline via 0b00.
0a80: bf02000000 b801000000 0f05 c3 | Write the supplied span to standard error.
0b00: 57 e87affffff 5f b83c000000 0f05 | Save status across write, restore it and exit.
0c00: 83fd02 0f85f7f9ffff | Copy or compare mode goes directly to 0600.
0c09: 4489f7 498d742413 ba00014100 41ba00010000 b806010000 0f05 | In the final scan use newfstatat without following links to check this name in EXPECT. Even extra directories and symlinks get named.
0c23: 83f8fe 0f843dfaffff 85c0 0f85ccf5ffff c3 | Report absence via 0669, other errors via 0200. An existing expected entry passes.
0e00: 6572726f720a | error and newline.
0e10: 74696d656f75740a | timeout and newline.
0e20: 7374617475730a | status and newline.
0e30: 6d697373696e6720 | missing and space.
0e40: 756e657870656374656420 | unexpected and space.
0e50: 646966666572656e7420 | different and space.
0e60: 204020 | Space, at sign, space.
0e70: 0a | Newline.
0e80: 00000000000000008096980000000000 | Linux timespec, zero seconds and ten million nanoseconds.
0ea0: 30313233343536373839616263646566 | Hex digits.
0fff: 00 | Last padding byte.
```
