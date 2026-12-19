# Read-only layout check for Linux x86-64

Run `./elfcheck FILE`. The checker reads at most 8 MiB plus one probe
byte through a read-only descriptor. It never executes or changes FILE.
Success is silent. Failure prints a hexadecimal file offset on standard
error. For a collision this is the first shared byte. For a bad reference
it is the referring entry or its table. Checks run in dependency order.

| Exit | First failed check |
| --- | --- |
| 1 | Arguments, I/O, size or ELF header |
| 2 | Program headers, mapping or entry point |
| 3 | Dynamic directory, required sizes or alignment |
| 4 | Overlapping file regions or duplicate relocation destination |
| 5 | System V hash, symbol or string reference |
| 6 | RELA record, symbol index or writable destination |

This is a layout checker for small fixed-address ELF64 executables,
including static ones. It requires little endian, program headers at 40
hex, page-aligned loads in ascending order, one initial file-backed
mapping covering metadata and at most one writable load. Dynamic images
use a System V hash, 24-byte symbols and explicit-addend GLOB_DAT imports.
The checker is intentionally strict about this profile. It does not
resolve libraries, interpret section headers or prove instruction safety.

## Machine map

All offsets in the walkthrough are hex. The executable is its own source
of truth. Header 00–3f is ELF64 ET_EXEC for x86-64, entry 300100.
The three 38-byte program headers at 40, 78 and b0 map file 0–fff at
300000 read/execute, reserve 3000000 zeroed bytes at 410000 read/write,
and request a non-executable stack. No libraries. Unused gaps are zero.
Linux 0f05 takes eax as call number, rdi, rsi, rdx as the first arguments
and returns a signed result in rax. A 32-bit write zeroes the upper half.
Local e8 calls and e9 jumps use signed displacements from the next
instruction, as do conditional branches. ff d0 calls the address in rax.

rbx anchors the file at 500000, r12 holds its size, rbp anchors scratch
at 410000. The first 100 bytes there index dynamic values by tag times
eight. At +100 and +108 are the first load address and size. +110 to
+128 describe the writable range, end, file offset and file length.
+130 and +138 hold the dynamic pointer and length. +140 and +148 are
previous memory and file ends. +150 and +158 indicate interpreter and
executable entry. +160 holds the diagnostic class. +168 is the symbol
count, +170, +178 and +180 are resolved symbols, relocations and strings.
One byte per file byte at 1000000 records claimed ranges.

## Input and header

```text
0100: bb00005000 bd00004100 c7856001000001000000 4889df | Set file, state, failure class one and default offset zero.
0117: 48833c2402 7572 488b7c2410 31f6 b802000000 0f05 | Require one filename or go to 0190. Open read-only.
012c: 85c0 7860 89c7 4531e4 | Fail at 0190 on open error. Keep fd and zero total.
0135: 4a8d3423 ba01008000 4429e2 744d | Read into the unused suffix, rejecting a filled probe at 0190.
0143: 31c0 0f05 83f8fc 74e9 85c0 7840 7405 | Retry interruption at 0135. On error go to 0190, on EOF to 0157.
0152: 4901c4 ebde | Accumulate bytes and repeat at 0135.
0157: 4889df 4983fc40 7230 | Require a complete header.
0160: 813b7f454c46 7528 817b0402010100 751f | Require ELF magic, class, data, version and System V ABI.
0171: 817b1002003e00 7516 837b1401 7510 | Require ET_EXEC, x86-64 and version one.
0180: 48837b2040 7509 eb17 | Require program headers at 40 and continue at 01a0.
0190: 4889df b8000f3000 ffe0 | Report offset zero via 0f00.
01a0: 488d7b34 813f40003800 75e4 | Check ELF header and program header strides, 64 and 56 bytes.
01ac: 440fb77338 4585f6 74da | Require nonzero program count in r14d.
01b6: 416bce38 83c140 4889df e87b0b0000 | Claim header plus all entries via 0d40.
01c5: 4c8d6b40 4c8b7b18 ff8560010000 eb2b | Start r13 at first header, keep entry in r15, select class two and go to 0200.
```

## Segments

Each 56-byte header contains type, flags, file offset, virtual and
physical addresses, file and memory lengths and alignment. The file
span check subtracts from known size before comparing, avoiding wrap.

```text
0200: 4c89ef 498b4d20 498b5508 4c39e2 7750 | Set diagnostic pointer. Reject file offset above size via 0260.
0210: 4c89e0 4829d0 4839c1 7745 | Require file length within remaining bytes.
021b: 418b4500 83f801 746c 83f802 0f84e3000000 | Dispatch LOAD to 0290 or DYNAMIC to 0310.
022d: 83f803 7423 | Dispatch INTERP through 0255. Other types consume no region here.
0232: eb00 | Advance at 0234.
0234: 4983c538 41ffce 75c3 | Step 56 and loop at 0200.
023d: 4889df 4883bd0801000000 7416 83bd5801000000 740d | Require an initial file mapping and an executable entry via 0260.
0253: eb05 | Continue at 025a.
0255: e9f6000000 | Go to 0350.
025a: e921070000 | Verify interpreter mapping at 0980 before dynamic checks.
0260: b8000f3000 ffe0 | Report current program header via 0f00.
0290: 498b4510 498b7528 4839ce 72c3 | Get virtual base and memory size. Reject a short memory mapping.
029d: 49817d3000100000 75b9 4989c0 4909d0 41f7c0ff0f0000 75aa | Require 4096 alignment and page-aligned address and offset.
02b6: 483b8540010000 72a1 483b9548010000 7298 | Reject descending or overlapping memory or file spans.
02c8: 4801c6 7293 4889b540010000 4c8d040a 4c898548010000 | Store checked memory end and bounded file end.
02df: 4883bd0801000000 7517 4885d2 0f856effffff | First mapping must begin at file byte zero.
02f2: 48898500010000 e802060000 eb00 | Save virtual base. Validate the first load at 0900 then join 0300.
0300: e97b000000 | Continue at 0380.
0310: 4883bd3001000000 0f8542ffffff 4885c9 0f8439ffffff | Reject duplicate or empty dynamic directory at 0260.
0327: 488d3c13 4889bd30010000 48898d38010000 | Save its file pointer and length.
0339: 498b4510 48898588010000 e8f7050000 e9e6feffff | Retain virtual address at +188. Check and claim at 0940 and resume at 0234.
0350: 4885c9 0f8407ffffff ff8550010000 | Reject empty interpreter and count this segment.
035f: 488d3c13 807c0fff00 0f85f2feffff | Require a terminating zero.
036e: e8ed050000 e9bcfeffff | Check and claim the interpreter at 0960 and resume at 0234.
0380: 41f6450401 7414 4939c7 720f 4c8d0408 4d39c7 7306 ff8558010000 | For executable file bytes, mark an entry between base inclusive and end exclusive.
039b: 41f6450402 0f848efeffff | Skip nonwritable mappings via 0234.
03a6: 4883bd1801000000 0f85acfeffff | Reject a second writable mapping at 0260.
03b4: 48898510010000 4889b518010000 48899520010000 48898d28010000 | Record writable base, end, file position and backed size.
03d0: e95ffeffff | Resume at 0234.
```

## Dynamic directory

Only the import metadata used by the repository is accepted. Repeated
NEEDED entries are checked individually once the string table is known.

```text
03e0: ff8560010000 488bbd30010000 4885ff 752e | Class three. A dynamic pointer continues at 0420.
03f2: 4889df 83bd5001000000 7544 e91d0b0000 | Static case. Reject a lone interpreter via 0442 or succeed at 0f20.
0420: 83bd5001000001 7519 488b8d38010000 f6c10f 750d | Require one interpreter and whole 16-byte entries.
0435: 4989fd 4c8d340f eb0d | r13 walks entries to exclusive end r14 at 044b.
0442: b8000f3000 ffe0 | Report the current offset at 0f00.
044b: 4889f8 4829d8 4801c8 483b8508010000 77e5 | Require the entire directory in the first mapping.
045d: 4829c8 48038500010000 483b8588010000 75d2 | Verify the recorded virtual address against its file offset.
0470: 4c89ef 4d39f5 73ca 488b07 4885c0 743d | Require an in-bounds entry. NULL ends the scan at 04bd.
0480: e91b040000 000000000000000000000000 | Dispatch full-width tags via 08a0. The trailing zeros are padding.
0491: 4883f804 72ab 4883f80b 77a5 | Reject other tags outside 4 through 11.
049d: 48837cc50000 759d 498b5508 4885d2 7494 | Reject duplicate tags or zero values.
04ae: e94d030000 | Save the value and its source at 0800.
04b3: 4983c510 ebb7 | Advance one entry and repeat at 0470.
04bd: e89e030000 0f857affffff 48837d4818 0f856fffffff | Check required tags and SYMENT at 0860, then require RELAENT of 24.
04d3: e848030000 90 b918000000 48f7f1 4885d2 0f8558ffffff | Fetch RELASZ at 0820, skip one padding byte, divide by 24 and reject a remainder.
04ea: 4885c0 0f844fffffff 48898590010000 eb04 | Keep nonzero relocation count at +190 and proceed to 0500.
```

## Hash and referenced tables

Resolve translates an address in rax with length rcx, checking the
alignment mask in edx. Claim marks each file byte once, so even partial
overlaps fail regardless of table order.

```text
0500: c7856001000005000000 488b4520 b908000000 ba03000000 e8a3080000 | Class five. Resolve eight hash header bytes at 0dc0.
051d: 448b37 448b7f04 4585f6 7457 4585ff 7452 | Require positive bucket and chain counts or go to 0580.
052e: 4c89bd68010000 4b8d0c3e 48c1e102 4883c708 | Store symbol count. Size the two arrays in bytes and skip the header.
0541: 4889f8 4829d8 4801c8 483b8508010000 772d | Require both arrays in the mapping.
0553: e8e8070000 4d01fe | Claim arrays. r14 counts index words.
055b: 44393f 7320 4883c704 49ffce 75f2 | Reject any bucket or chain index at least the symbol count. Repeat at 055b.
0569: 488bbd30030000 488b4530 496bcf18 eb16 | Point at SYMTAB. Prepare the full symbol table and continue at 0590.
0580: b8000f3000 ffe0 | Report bad hash or sizes.
0590: ba07000000 e826080000 4889bd70010000 | Resolve and claim the 8-aligned symbol table via 0dc0.
05a1: 488bbd28030000 488b4528 488b4d50 31d2 e809080000 | Resolve the byte-aligned string table with STRTAB as diagnostic.
05b7: 4889bd80010000 803f00 75bd | Remember strings and require the empty initial name.
05c3: 807c0fff00 75b6 | Require the table to end with zero so each bounded name terminates.
05ca: 488bbd30010000 4989fd eb2a | Revisit NEEDED names at 0600.
0600: 49837d0000 7429 49837d0001 7517 | At NULL go to 0630. Skip other non-NEEDED entries via 0625.
060e: 4c89ef 498b4508 e866080000 eb09 | Validate this library string at 0e80.
0625: 4983c510 ebd5 | Repeat at 0600.
0630: 488bbd70010000 488b07 480b4708 480b4710 754c | Require all 24 bytes of symbol zero to be zero.
0644: 4883c718 4989fd 49ffcf 7425 | Skip the null symbol. No imports left goes to 0675.
0650: 4c89ef 8b07 e826080000 66837f0600 752f | Bound the name. Imported symbols must be undefined.
0661: 4983c518 49ffcf 75e6 eb09 | Step 24 and loop at 0650, then go to 0675.
0675: 488bbd30010000 c7856001000003000000 40f6c707 7504 | Select directory errors and require eight-byte alignment.
068c: eb12 | Continue at 06a0.
0690: b8000f3000 ffe0 | Report the current error.
06a0: e89b010000 0f1f00 ba07000000 e80e070000 | Get references via 0840. After three padding bytes resolve and claim the relocation array.
06b2: 4889bd78010000 4989fd 4c8bb590010000 c7856001000006000000 eb11 | Keep its base and count, select class six and continue to 06e0.
```

## Relocations

Slot offsets below 128 MiB within the writable load get a separate
one-byte occupancy map per eight bytes at 1800000. File-backed slots
must also avoid every claimed metadata byte. Pure zero-fill slots have
no corresponding file bytes.

```text
06e0: 4c89ef 837f0806 7567 48837f1000 7560 | Require type 6 and addend zero. Failure goes to 0750.
06f0: 8b470c 85c0 7459 483b8568010000 7350 | Require a nonzero symbol index below the chain count.
0700: 488b17 f6c207 7548 4889d0 4883c008 723f | Require an aligned target with a nonwrapping eight-byte end.
0711: 483b8518010000 7736 482b9510010000 722d | Require end within writable memory and address at or above its base.
0723: 4881fa00000008 7324 4889d0 48c1e803 | Bound the relative address and form the slot index.
0733: 80b80000800100 751b c6800000800101 eb27 | Duplicate goes to 0757. Mark slot and continue at 076c.
0750: b8000f3000 ffe0 | Report the relocation entry.
0757: c7856001000004000000 ebed | Select collision class and go to 0750.
076c: 483b9528010000 7315 48039520010000 488d3c13 b908000000 e8b6050000 | If file-backed, claim eight bytes via 0d40. Otherwise skip to 078a.
078a: 4983c518 49ffce 0f8549ffffff e984070000 | Step 24 bytes and loop to 06e0. All passed goes to 0f20.
0800: 488954c500 4889bcc500030000 e9a1fcffff | Cache the value and source entry at +300 indexed by tag. Continue at 04b3.
0820: 488bbd40030000 488b4540 31d2 c3 | Make RELASZ the reported entry, load the size and clear the dividend high half.
0840: 488bbd38030000 488b4538 488b4d40 c3 | Point at RELA and load its virtual address and byte size.
0860: b804000000 48837cc50000 7420 ffc0 83f80c 72f1 | Require all eight cached tags from four through eleven. Failure goes to 088d.
0874: 488bbd58030000 48837d5818 7507 488bbd48030000 c3 | Compare symbol stride with 24. On equality set the diagnostic pointer to RELAENT. Return flags intact.
088d: b8000f3000 ffe0 | Missing tag. Report at the terminating entry.
08a0: 4883f801 7411 4883f818 740b 4883f81e 7405 e9dafbffff | Recognise NEEDED, BIND_NOW and FLAGS. Other tags go to 0491.
08b7: e9f7fbffff | Skip these special entries at 04b3.
0900: 56 0fb77338 6bf638 83c640 4839f1 7210 | Save the memory end. Compute program table end from the header count. Fail at 0920 unless the first load covers it.
0910: 5e 48898d08010000 c3 | Restore the end for writable ranges. Remember file-backed length and return to the segment scan.
0920: b8000f3000 ffe0 | Report the offending mapping or table.
0940: 49394d28 75da 49837d3008 75d3 e9ee030000 | Require equal file and memory sizes and eight-byte dynamic alignment, then tail-claim via 0d40.
0960: 4c89ad98010000 49394d28 75b3 803f00 74ae e9c9030000 | Save interpreter header at +198. Require equal sizes and a nonempty name before claiming at 0d40.
0980: 488bbd98010000 4885ff 7425 | Static files skip to 09b1.
098c: 488b4708 4889c2 48035720 483b9508010000 7780 | Require the interpreter file end inside the first load or report failure.
09a0: 48038500010000 483b4710 0f856fffffff | Require the corresponding virtual address or fail at 0920.
09b1: e92afaffff | Continue at 03e0.
```

## Shared checks and result

```text
0d40: 4889f8 4829d8 4c39e0 7745 4d89e0 4929c0 4c39c1 773a | Compute offset and require length within file remainder or fail at 0d90.
0d56: 4c8d8000000001 4531c9 | r8 addresses claim bytes, r9 starts at zero.
0d60: 4939c9 7315 43803c0800 7516 43c6040801 49ffc1 ebea | For each byte stop at 0d7a on completion or 0d82 on collision. Mark and repeat at 0d60.
0d7a: c3 | Return with pointer and length intact.
0d82: 4c01cf c7856001000004000000 90 | Point at first shared byte and set collision status.
0d90: b8000f3000 ffe0 | Report at 0f00.
0dc0: 4885c9 74cb 4885d0 75c6 482b8500010000 72bd | Reject zero length, misalignment or address below base.
0dd3: 4c8b8508010000 4929c0 72b1 4c39c1 77ac | Require address and length within the first load.
0de4: 488d3c03 e953ffffff | Translate to file pointer and tail-enter Claim at 0d40.
0e80: 483b4550 737a 488b9580010000 803c0200 746d c3 | Require a bounded, nonempty name or report at 0f00.
0f00: 4829df 89f8 be0b024100 b908000000 eb2f | Turn the diagnostic pointer into an offset. Start at the last of eight digits at 0f40.
0f20: 31ff b83c000000 0f05 | Exit zero.
0f40: 89c2 83e20f 8a92a00f3000 8816 48ffce c1e804 e2eb | Translate the low nibble via the alphabet, store backwards and shift. Repeat at 0f40.
0f55: c604250c0241000a eb01 | Append a newline and continue at 0f60.
0f60: b801000000 bf02000000 be04024100 ba09000000 0f05 | Write the eight digits and newline to standard error.
0f76: 8bbd60010000 b83c000000 0f05 | Exit with the diagnostic class.
0fa0: 30313233343536373839616263646566 | ASCII hex alphabet.
```
