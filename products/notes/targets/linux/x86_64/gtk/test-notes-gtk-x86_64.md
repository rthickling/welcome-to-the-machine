# Native regression test for GTK Notes

Run [the verifier](test-notes-gtk-x86_64) beside a **trusted** copy of
`notes-gtk-x86_64` on x86-64 Linux in a writable directory. It maps and
calls the application itself. It needs no display. Exit zero means success.
Exit one means a setup, byte, behaviour or cleanup check failed. It never
opens the real database. It exclusively creates .notes-gtk-test (mode
0700), uses that directory descriptor for application I/O and removes it
on success. On failure inspect the private fixture before another run.

The verifier checks the entire file size and BSD rotating sum before
calling any code. This detects accidental changes and is not authentication.
The real loader, GTK widgets, key delivery, GLib encoding checks and path
resolution require a separate live run. This test supplies stand-ins for
the library functions, calls the actual controllers and checks disk and
memory independently. Reload erases application state and reopens the file.

For a separate index measurement, use `/usr/bin/time ./test-notes-gtk-x86_64 a`
for ascending keys and `/usr/bin/time ./test-notes-gtk-x86_64 r` for reverse
order. Each mode runs 1024 loads of 512 artificial keys through the real
index alone and verifies every result. These modes skip the database tests.

## Binary map

All offsets are hexadecimal. The first 40 bytes are an ELF64 little-endian
x86-64 executable header with entry 300100 and no sections. At 40 the
first 38-byte program header maps 1000 bytes read/execute at 300000.
At 78 a second header reserves 30000 zeroed read/write bytes at 410000.
At b0 a non-executable stack header requests read/write access. Both
loads have page alignment. Unused bytes are zero.

```text
0000: 7f454c46020101000000000000000000 02003e0001000000 0001300000000000 4000000000000000
0034: 400038000300
0040: 0100000005000000 0000000000000000 0000300000000000 0000300000000000 0010000000000000 0010000000000000 0010000000000000
0078: 0100000006000000 0010000000000000 0000410000000000 0000410000000000 0000000000000000 0000030000000000 0010000000000000
00b0: 51e5746406000000
00e0: 10000000
0fff: 00
```

At c00 is the zero-terminated target name, c20 the directory name, c40
the draft Echo Zulu, c60 Echo Alpha and c80 a 65-byte string of X's
followed by zero. At d00 and d44 are independent expected records.
Each contains 40 00 00 00, the respective draft and spaces to fill
64 bytes. They are in insertion order. At e00 are 64 spaces and a zero.
At e50 are 63 X bytes, c3 a9 (é) and a zero. At ea0 is a space followed
by Lead and zero. The application's page at 400000
contains notes.db at 400a20 and diagnostic text at 400b00–400eff.

The app expects function pointers at 410000, then a state base of
411000 in rbx here. Its +38 is the directory descriptor, +3c a blocking
error, +40 the count, +100 sorted IDs, +900 file-order IDs and +4000
the first record. IDs are four-byte addresses of 68-byte slots.
430000 holds independent readback, 439000 captures editor text and
439080 captures the last message pointer. The fixture descriptor stays
in ebp. Linux 0f 05 uses eax for the call number, rdi, rsi, rdx, r10,
r8 and r9 for arguments and rax for the result. Errors are negative.
System V calls use rcx instead of r10, with the stack aligned to 16
before a call. A 32-bit write clears the register's upper half. Calls
using b8 followed by ff d0 invoke the literal address in eax. Relative
branches count signed bytes from the next instruction.

## Check the application and isolate storage

```text
0100: bf000c3000 31f6 b802000000 0f05 | Open the target read-only.
010e: 85c0 0f88ea000000 89c7 4189c0 | Fail at 0200 on error. Keep fd in edi and r8d.
011b: 31f6 ba02000000 b808000000 0f05 | Seek to the end to measure the file.
0129: 483d00200000 0f85cb000000 | Require exactly 8192 bytes or fail at 0200.
0135: bf00004000 be00200000 ba05000000 | Request read and execute at 400000 for both pages.
0144: 41ba02001000 4531c9 b809000000 0f05 | mmap private with fixed-no-replace, saved fd and offset zero.
0154: 483d00004000 0f85a0000000 | Reject an error or another mapping address at 0200.
0160: 4889c6 b900200000 31d2 | Set cursor, byte budget and zero sum.
016a: 66d1ca ac 0fb6c0 6601c2 e2f4 | Rotate dx right once, fetch and advance, add unsigned byte modulo 65536 and repeat at 016a.
0176: 6681faad59 0f857f000000 | Require BSD sum 22957 or fail at 0200.
0181: 4489c7 b803000000 0f05 | Close the mapped file descriptor.
018b: e970090000 | Dispatch on argument count at 0b00.
0190: bec0010000 b853000000 0f05 85c0 7560 | mkdir the test directory. Even an existing directory fails at 0200.
01a0: be00000100 b802000000 0f05 85c0 7850 89c5 | Open the new directory or fail at 0200. Preserve its fd.
01b2: bb00104100 896b38 e851000000 | Set state and descriptor. Install stand-ins at 0210.
01bf: e93c010000 | Enter the test sequence at 0300.
0200: bf01000000 b83c000000 0f05 | Exit with failure.
```

## Substitute only the library boundary

Unobserved widget operations, bounds lookup and g_free can ignore their
arguments. The fake text is static. The UTF-8 predicate returns true
for these known ASCII fixtures. A one-based token models a selected row.

```text
0210: bf00004100 b800093000 b915000000 f348ab | Fill 21 eight-byte slots with the simple true return at 0900.
0222: 48c704252000410010093000 | Route set_text to 0910.
022e: 48c704252800410030093000 | Route get_text to 0930.
023a: 48c704255800410040093000 | Route row index to 0940.
0246: 48c704258000410050093000 | Route current selection to 0950.
0252: 48c704259800410060093000 c3 | Route status to 0960 and return.
0900: b801000000 c3 | Return true or a non-null placeholder.
0910: 83fa40 0f87e7f8ffff | Reject a trim underflow or oversize field via 0200.
0919: 89d1 bf00904300 f3a4 c60700 c3 | Copy edx text bytes from rsi to capture, append zero and return.
0930: 4489f8 c3 | Return the draft pointer from r15d.
0940: 8d47ff c3 | Convert row token in edi to zero-based index.
0950: 4489f0 c3 | Return current selection from r14d, including null.
0960: 89342580904300 c3 | Capture the low 32 bits of the message address and return.
```

## Exercise the controllers

The Save and Delete helpers put state in rsi as GTK would. The target
preserves rbx, rbp and r12–r15 across calls. Each call to 0700 compares
the live count, file size, exact reopened bytes and live records, using
the first edi records of the independent fixture.

```text
0300: 4889df b800124000 ffd0 837b3c00 7562 | Load the missing file. Fail through 0372 if editing is blocked.
0310: 41bf400c3000 e8e5040000 bf01000000 e8db030000 | Save Echo Zulu via 0800 and verify one record via 0700.
0325: 41bf600c3000 e8d0040000 bf02000000 e8c6030000 | Save Echo Alpha and verify the two records in file order.
033a: 81bb0001000044504100 752c | Require the second slot at sorted index zero or fail through 0372.
0346: 81bb001200004563686f 7520 | Require the visible prefix Echo in label scratch.
0352: 80bb0412000000 7517 | The prefix must stop at four bytes.
035b: e8e0040000 be600c3000 b90b000000 eb18 | Activate index zero through 0840. Expect Echo Alpha including zero at 0384.
0372: e989feffff | Jump to failure at 0200.
0384: bf00904300 f3a6 75e5 | Compare captured editor bytes. Mismatch goes to 0372.
038d: 41be01000000 c74338ffffffff e881040000 | Select row zero but substitute an invalid directory and try Delete at 0820.
039f: 896b38 bf02000000 e854030000 | Restore descriptor and require both original records at 0700.
03ac: 813c2580904300c00d4000 75b9 | Require replacement error 400dc0 at 0372 on mismatch.
03b9: be600c3000 bf00904300 b90b000000 f3a6 75a6 | The failed Delete must leave the draft intact.
03cc: e84f040000 bf01000000 e825030000 | Delete again with the valid descriptor and check only Echo Zulu survives.
03db: 803c250090430000 758d | Check that the editor was cleared or fail at 0372.
03e5: e876040000 bf01000000 e80c030000 | Wipe the model and reload via 0860. Check one survivor again.
03f4: e847040000 be400c3000 bf00904300 b90a000000 f3a6 7548 | Activate row zero. Require Echo Zulu through the terminator or fail at 0454.
040c: 4531f6 e80c040000 bf01000000 e8e2020000 | Delete with no selection. The one survivor must stay.
041e: 41be02000000 e8f7030000 bf01000000 e8cd020000 | An invalid index also leaves one survivor.
0433: 41be01000000 e8e2030000 31ff e8bb020000 e9b6050000 | Delete the only row. Require empty memory and an empty file. Continue at 0a00.
0454: e9a7fdffff | Jump to failure at 0200.
```

## Shared checks

```text
0700: 4189fc 44396340 756a 4c6bef44 fc | Preserve count in r12d, require live count or fail at 0773, compute byte size in r13 and set forward copying.
070e: 89ef be00004300 b8001b4000 ffd0 | Reopen and read into separate scratch via the product's reader.
071c: 4439e8 7552 4489e9 be00004300 bf000d3000 f3a6 7541 | Require exact byte count and compare all bytes with the fixture. Failure goes to 0773.
0732: 4531c0 bf000d3000 | Start with ID index zero and expected bytes at d00.
073a: 4539e0 731c | At the count return via 075b.
073f: 428bb48300090000 b944000000 f3a6 7523 | Compare the next live file-order record against 68 fixture bytes. Fail at 0773.
0750: 41ffc0 ebe5 | Advance ID and loop to 073a.
075b: c3 | Return to the next check.
0773: e988faffff | Jump to failure at 0200.
0800: 4889de b840164000 ffe0 | Tail-call Save with state as signal data.
0820: 4889de b800174000 ffe0 | Tail-call Delete likewise.
0840: 4889da be01000000 b880154000 ffe0 | Tail-call activation with token one and state in rdx.
0860: 4889df 31c0 b900380000 f348ab | Clear 1c000 hex bytes of application state, including slots and input.
086d: 896b38 4889df b800124000 ffe0 | Restore the private directory and tail-call Load.
0880: 50 89ef be00004300 b900914300 b800184000 ffd0 | Align and publish edx fixture bytes from 430000 using independent name space at 439100.
0894: 59 85c0 0f8563f9ffff e9beffffff | Drop alignment space. Fail at 0200 on any error or reload via 0860.
```

## Boundaries and cleanup

Each fixture publication via 0880 reloads from a clean model. Temporary
storage begins at 430000, beyond the model reset. This allows comparing
input before and after a refused operation.

```text
0460: 41bf800c3000 e895030000 31ff e88e020000 | A 65-byte draft must leave the empty file unchanged.
0472: 41bfc10c3000 e883030000 31ff e87c020000 | The terminator alone tests the empty draft.
0484: bf00004300 be000d3000 b944000000 f3a4 | Copy one good fixture into the independent buffer.
0495: ba02000000 e8e1030000 817b3c800b4000 754f | Publish two bytes and require short header, else fail at 04f7.
04a8: ba05000000 e8ce030000 817b3cc00b4000 753c | Publish five bytes and require short payload.
04bb: 41bf400c3000 e83a030000 89ef be00914300 b8001b4000 ffd0 | Attempt Save while blocked, then independently read into 439100.
04d4: 83f805 751e be00914300 bf000d3000 b905000000 f3a6 750b | Require five bytes identical to the original prefix.
04ec: eb12 | Continue to unsupported length at 0500.
04f7: e904fdffff | Fail at 0200.
0500: c605f9fa120005 ba09000000 e86f030000 | Change the header at 430000 to five and publish nine bytes.
0511: 817b3c000c4000 75dd | Require unsupported length or fail at 04f7.
051a: bf00004300 ba01020000 | Start 513 records at the fixture base.
0524: be000d3000 b911000000 f3a5 ffca 75f0 | Copy the same 17 dwords and repeat at 0524 for each record.
0534: ba44880000 e842030000 817b3c400c4000 75b0 | Load 513 rows. Require overflow at 04f7 on mismatch.
0547: babc870000 e82f030000 817b40ff010000 759d | Load exactly 511 rows and check the count.
055a: 41bf810c3000 e89b020000 817b4000020000 7552 | Save 64 X bytes from c81. Require count 512 or fail at 05c0.
056e: e88d020000 813c2580904300c00c4000 7540 | Another Save must report full.
0580: 41be00010000 e895020000 817b40ff010000 752c | Delete token 256 in the middle of equal rows. Require 511.
0594: e867020000 817b4000020000 751e | Reuse the freed slot by saving again. Require 512.
05a2: 81bbfc100000bc934100 7512 | File-order ID 511 must be the recycled slot at 415000 + 255 times 68.
05ae: eb20 | Continue to reload at 05d0.
05c0: e93bfcffff | Fail at 0200.
05d0: e88b020000 817b4000020000 75e2 | Reload the full file. Fail at 05c0 unless exactly 512 records are accepted.
05de: 89ef be200a4000 31d2 b807010000 0f05 85c0 75ce | Unlink the private database relative to the fixture directory or fail at 05c0.
05f2: 89ef b803000000 0f05 bf200c3000 b854000000 0f05 | Close the directory and remove it. Stray temporary files prevent removal.
0607: 85c0 75b5 31ff b83c000000 0f05 | A removal error fails at 05c0. Otherwise exit zero.
```

## Draft limits and reuse

This block runs between the only-row deletion and 0460. Checking slot
addresses as well as counts catches a failed Save that leaks a reservation.

```text
0a00: 41bf820c3000 c74338ffffffff e8eefdffff | Attempt Save of 63 X bytes with a bad directory via 0800.
0a12: 896b38 31ff e8e4fcffff | Restore the directory and verify the empty file and model.
0a1c: 83bb0040000000 755b | The first slot must still be free. Fail via 0a80 otherwise.
0a25: e8d6fdffff e811feffff | Save the same text normally and activate row zero.
0a2f: 4c89fe bf00904300 b940000000 f3a6 7540 | Compare 63 bytes plus zero. Mismatch goes to 0a80.
0a40: 41bf500e3000 e8b5fdffff 837b4001 752f | Reject 63 X bytes plus two-byte é. Require one row.
0a51: 41bf510e3000 e8a4fdffff 837b4002 751e | Accept 62 X bytes plus é. Require two rows.
0a62: 41be02000000 e8b3fdffff 837b4001 750d | Delete the last sorted row. Require one survivor.
0a73: 41be01000000 e8a2fdffff eb10 | Delete the first too and continue at 0a90.
0a80: e97bf7ffff | Fail at 0200.
0a90: 41bf000e3000 e865fdffff e8a0fdffff | Save 64 spaces and activate the all-padding field.
0aa0: 803c250090430000 75d6 | Trim must have delivered the empty string or fail at 0a80.
0aaa: e871fdffff 41bfa00e3000 e846fdffff | Delete and save a leading-space draft.
0aba: 80bb0012000000 75bd | Its label must be empty.
0ac3: e878fdffff bea00e3000 bf00904300 b906000000 f3a6 75a5 | Activate and require the complete draft including space and zero.
0adb: e840fdffff 31ff e819fcffff e974f9ffff | Delete, assert an empty file and model at 0700 and resume at 0460.
```

## Index measurement

Use four big-endian key bytes so unsigned byte order matches the numeric
sequence 0 through 511. The text is synthetic and bypasses GTK and UTF-8
validation. Both directions construct and check the same number of keys.

```text
0b00: bf200c3000 48833c2401 0f8480f6ffff | Supply the test directory name. With no extra argument resume at 0190.
0b10: 48833c2402 0f85e5f6ffff 488b442410 | Require exactly one argument or fail at 0200. Load argv[1].
0b20: 4531e4 6681386100 7414 | Set mask zero for ascending. A terminated a goes to 0b3e.
0b2a: 6681387200 0f85cbf6ffff 41bcff010000 | Require a terminated r or fail at 0200. Reverse uses mask 511.
0b3b: eb01 | Join at 0b3e.
0b3e: bb00104100 41be00040000 | Set state and 1024 iterations.
0b49: 4531ed 44896b40 41bf00504100 | Reset input index and count. Start with the first slot.
0b56: 4489e8 4431e0 0fc8 41894704 | XOR index with mask, reverse byte order and store the key in the field.
0b62: 4889df 4489fe b820144000 ffd0 | Use state and slot to call Index directly at 401420.
0b6f: 4983c744 41ffc5 4181fd00020000 75d7 | Advance slot and index. Repeat at 0b56 for 512 inserts.
0b7f: 31c9 | Start checking the sorted ID list.
0b81: 8b848b00010000 8b4004 0fc8 39c8 0f856bf6ffff | Fetch field, undo byte reversal and require rank equal to index or fail at 0200.
0b95: ffc1 81f900020000 75e2 | Repeat at 0b81 through rank 511.
0b9f: 41ffce 75a5 31ff b83c000000 0f05 | Repeat the full load via 0b49 until all iterations pass. Exit zero.
```
