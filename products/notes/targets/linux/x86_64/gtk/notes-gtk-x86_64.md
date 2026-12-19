# Notes on Linux x86-64 with GTK 3

[Notes](notes-gtk-x86_64) opens a text editor beside a sorted list. Put
[notes-gtk.ui](notes-gtk.ui) next to it and run `./notes-gtk-x86_64` with
GTK 3 and a display. **Use one writer per directory.** Save and Enter
append even after editing a selection. Shift+Enter inserts a newline.
Delete acts on the selected row. A successful change clears the editor.
The status line reports errors and distinguishes a failed replacement
from a replacement whose directory sync failed.

For example, save Echo Zulu and then Echo Alpha. Both labels say Echo.
The first row loads Echo Alpha because the unsigned comparison includes
all 64 bytes. Delete it and only Echo Zulu survives a restart. Equal
fields keep insertion order. Leading spaces give an empty label.

This implementation of the [contract](../../../../contract.md) accepts
up to 512 records, each a little-endian 32-bit length of 64 and 64 bytes
of UTF-8 without embedded zeros. Padding uses ASCII spaces. Activation
trims all trailing spaces, so an all-space field opens empty. Empty
drafts and drafts over 64 bytes are refused. A malformed, unsupported
or unreadable database locks out both operations for this session.
Fix the file and restart. No conversion or partial import takes place.

The single-writer assumption includes other programs modifying notes.db.
Replacement creates a private file (mode 0600 subject to umask), changing
the inode and discarding old permissions, hard link associations and
extended attributes. A crash before rename can leave a .notes- file.

## Reading the binary

File offsets and addresses below are hexadecimal. Add 400000 to a file
offset for the mapped address. The binary is authoritative. The code
tables give the literal bytes in execution order. Unlisted gaps between
routines are unreachable zero padding. Short branches count signed bytes
from the following instruction. The same rule applies to the four-byte
little-endian displacement after e8 (call), e9 (jump) and 0f 8x (condition).

System V AMD64 passes arguments in rdi, rsi, rdx, rcx, r8 and r9. The
return value is in rax. Writing a 32-bit register clears its upper half.
Calls start with a 16-byte aligned stack and push an eight-byte return
address. Pushes preserve nonvolatile registers or reserve alignment space.
An indirect ff 14 25 call or ff 24 25 tail jump uses the pointer at the
following absolute address. Linux 0f 05 takes the call number in eax,
uses r10 for argument four, overwrites rcx and r11, and returns negative
errors. Linux close is never retried because the descriptor may be reused.

### Loader and imports

The 8192-byte ELF64 little-endian x86-64 executable has no sections.
Header 000–03f gives entry 401000 and six 56-byte program headers.

| Offset | Mapping or table |
| --- | --- |
| 040 | Interpreter path at 190–1ab, /lib64/ld-linux-x86-64.so.2 including zero. |
| 078 | Read-only page 000–fff at 400000. |
| 0b0 | Read/execute page 1000–1fff at 401000. |
| 0e8 | Zero-filled read/write region 410000–43ffff, file offset 2000, no file bytes. |
| 120 | Read-only dynamic table 900–9cf, eight-byte aligned. |
| 158 | Non-executable read/write stack, alignment 16. |
| 200–40f | Null symbol then 21 undefined global function symbols of 24 bytes each. |
| 410–473 | System V hash, one empty bucket and 22 zero chains. No exports. |
| 480–69f | Zero-terminated symbol and library names. |
| 700–8f7 | 21 aligned RELA entries of 24 bytes. Each gives the next eight-byte destination below, type 6 (GLOB_DAT), symbol number 1 through 21 and zero addend. |
| 900–9cf | 16-byte tag/value pairs. Three needed names at string offsets 12f, 13d, 200. Hash, string and symbol addresses, string size 220, symbol stride 18, relocation address, size 1f8 and stride 18, immediate binding and null terminator. |

GTK functions come from libgtk-3.so.0, the signal connector from
libgobject-2.0.so.0 and the last two g_ helpers from libglib-2.0.so.0.
The loader writes pointers at 410000 plus the slot offset.

| Slot | Function | Inputs and result |
| --- | --- | --- |
| 00 | gtk_init | Null argc and argv. |
| 08 | gtk_builder_new_from_file | UI path to builder. GTK aborts on a missing or malformed file. |
| 10 | gtk_builder_get_object | Builder and name to borrowed object. |
| 18 | gtk_text_view_get_buffer | Editor to buffer. |
| 20 | gtk_text_buffer_set_text | Buffer, bytes and length. |
| 28 | gtk_text_buffer_get_text | Buffer, start, end and include-hidden flag to owned string. |
| 30 | gtk_text_buffer_get_bounds | Buffer and two output iterators. |
| 38 | gtk_list_box_insert | List, child and index. |
| 40 | gtk_label_new | Zero-terminated prefix to label. |
| 48 | gtk_widget_show | Show a widget. |
| 50 | gtk_widget_show_all | Show a widget tree. |
| 58 | gtk_list_box_row_get_index | Row to signed index. |
| 60 | g_signal_connect_data | Object, signal, callback, state, null cleanup and zero flags to handler ID. |
| 68, 70 | gtk_main, gtk_main_quit | Run and stop the event loop. |
| 78 | gtk_widget_destroy | Destroy a row. |
| 80 | gtk_list_box_get_selected_row | List to row or null. |
| 88 | g_free | Release the owned string. |
| 90 | g_utf8_validate | Bytes, explicit length and null end pointer to boolean. |
| 98 | gtk_label_set_text | Status widget and text. |
| a0 | gtk_widget_grab_focus | Focus the editor. |

At a00, sixteen 16-byte fields hold /proc/self/exe, notes-gtk.ui,
notes.db, .notes-, win, editor, list, savebtn, delbtn, status, destroy,
clicked, row-activated, row-selected, key-press-event and the hexadecimal
alphabet. Only the alphabet lacks a terminator. At b00–eff, 64-byte
fields hold startup, read, header, payload, length, capacity, encoding,
full, empty, excess, selection, replacement, durability, saved, deleted
and file-type messages in that order.

### State passed to handlers

The state base is 411000. Slots are owned records. Their stable addresses
fit in four bytes in this fixed image. The two ID sequences give different
orders over the same slots. Neither owns a second copy of the text.

| Relative offset | Contents |
| --- | --- |
| 00, 08, 10, 18, 20, 28, 30 | Window, editor, list, Save, Delete, status and text buffer pointers. |
| 38, 3c, 40, 44 | Directory descriptor, blocking error string address or zero, live count and Delete sync result, each four bytes. |
| 100, 900 | 512 four-byte slot addresses in sorted and file order respectively. |
| 1100, 1180, 1200 | Two opaque text iterators with 128 bytes each, then 65 bytes for the label. |
| 1300, 2000 | Temporary name space and executable path with room to append the UI name. |
| 4000–c7ff | 512 slots of 68 bytes. A zero header means free. |
| d000 | Proposed database image or bounded input, 34816 bytes and one overflow probe. |

## Startup and GTK adapter

At process entry the stack is aligned. The builder stays alive for the
window lifetime. Every lookup must succeed before any widget is used.

```text
1000: bb00104100 4889df e8f3000000 | Keep state in rbx and resolve paths at 1100.
100d: 85c0 0f88cb000000 | A negative result goes to the startup diagnostic at 10e0.
1015: 31ff 31f6 ff142500004100 | Initialise GTK with null arguments.
1020: 488dbb00200000 ff142508004100 | Load the UI from the resolved path.
102e: 4989c4 4531ed | Preserve builder in r12 and start widget index r13 at zero.
1034: 4489ee c1e604 81c6400a4000 4c89e7 | Form a40 + 16 times the index and pass the builder.
1043: ff142510004100 4885c0 0f848d000000 | Look up the object. Null goes to 10e0.
1053: 4a8904eb 41ffc5 4183fd06 75d4 | Store at state + 8 times index and repeat at 1034 for six IDs.
1060: 488b7b08 ff142518004100 48894330 | Obtain and retain the editor buffer.
106f: 4889df e809010000 | Bind signals at 1180.
1077: 4889df e881010000 | Load at 1200. Errors are displayed there.
107f: 488b3b ff142550004100 | Reveal the complete window.
1089: 488b7b08 ff1425a0004100 ff142568004100 | Focus the editor and run GTK until destruction.
109b: 31ff b8e7000000 0f05 | Exit the process group successfully.
10e0: bf02000000 be000b4000 ba3b000000 b801000000 0f05 | Write the startup diagnostic to standard error.
10f6: 6a01 5f eba2 | Set status one and jump to the exit call at 109d.
```

Resolve uses a single directory descriptor for every database operation.
It preserves the final slash so a binary directly under / also works.

```text
1100: 53 4889fb 488db300200000 ba00100000 bf000a4000 | Save rbx, retain state and prepare a 4096-byte readlink buffer.
1115: b859000000 0f05 83f8fc 74f4 | Read /proc/self/exe, retrying interruption at 1115.
1121: 3d00100000 734d | Reject errors and a full buffer at 1175.
1128: 85c0 7449 ffc8 803c062f 75f4 | Reject exhaustion at 1175. Scan backwards to the last slash via 1128.
1134: 4c8d440601 41c60000 4889f7 be00000100 | Mark the end in r8, terminate and request a directory-only open.
1145: b802000000 0f05 83f8fc 74f4 | Open the directory, retrying EINTR at 1145.
1151: 85c0 7820 894338 | Reject failure at 1175 or save the descriptor.
1158: 4c89c7 be100a4000 b90d000000 f3a4 | Copy notes-gtk.ui and its zero immediately after the slash.
1167: 31c0 5b c3 | Return success and restore rbx.
1175: 83c8ff 5b c3 | Return minus one and restore rbx.
```

Bind receives state in rdi. The helper at 11e0 tail-calls GObject, so
the handler ID returns directly to the next registration.

```text
1180: 53 4889fb 488b3b bea00a4000 488b142570004100 e847000000 | Preserve state and connect window destruction to gtk_main_quit via 11e0.
1199: 488b7b18 beb00a4000 ba40164000 e834000000 | Save click to 1640.
11ac: 488b7b20 beb00a4000 ba00174000 e821000000 | Delete click to 1700.
11bf: 488b7b08 bee00a4000 ba00164000 e80e000000 | Editor key press to 1600.
11d2: e829080000 5b c3 | Bind both list signals at 1a00, restore rbx and return.
11e0: 4889d9 4531c0 4531c9 ff242560004100 | Pass state as user data, no destructor and default flags.
1a00: 50 488b7b10 bec00a4000 ba80154000 e8ccf7ffff | Align and connect row activation to 1580 through 11e0.
1a14: 58 488b7b10 bed00a4000 ba80154000 e9b8f7ffff | Drop alignment word and tail-connect selection changes to the same handler.
```

## Load an empty state

Read into staging first. No slot or widget is published until the
entire input passes validation. The error pointer at +3c makes every
later Save or Delete repeat the original error.

```text
1200: 53 4154 4155 4889fb 8b7b38 488db300d00000 | Save rbx, r12 and r13. Pass directory and staging area.
1212: e8e9080000 85c0 7845 | Read at 1b00. A negative result goes to 1260.
121b: 89c6 488dbb00d00000 ba00020000 | Pass byte count, base and 512-slot capacity.
1229: e892000000 85c0 753f | Validate at 12c0. Branch to 1271 on an error message.
1232: 4189d4 4531ed | Save validated byte count from edx in r12d and zero offset r13d.
1238: 4539e5 7343 | At end go to 1280.
123d: 4a8dbc2b00400000 4a8db42b00d00000 | Address corresponding slot and input record.
124d: e80e010000 4183c544 ebe0 | Copy and add at 1360. Advance by 68 and repeat at 1238.
1260: 83f8fe b8400b4000 ba c00e4000 0f44c2 | Select file-type message for minus two, read error otherwise.
1270: 90 | Alignment byte on the read-error path.
1271: 89433c 89c6 4889df e802080000 | Block edits and display the reason via 1a80.
127e: eb00 | Join the success return at 1280.
1280: 415d 415c 5b c3 | Restore r13, r12 and rbx.
```

Read accepts a directory and a buffer of at least 8801 hex bytes.
Opening without following symlinks and checking the file type avoids
replacing a symlink or blocking on a FIFO. Only ENOENT means a new file.

```text
1b00: 4989f0 be200a4000 ba00080200 | Keep destination in r8. Request notes.db with O_NONBLOCK and O_NOFOLLOW.
1b0d: b801010000 0f05 83f8fc 74f4 | Open relative to the directory (257). Retry EINTR at 1b0d.
1b19: 83f8fe 7462 85c0 7862 | Missing goes to 1b80, other errors to 1b84.
1b22: 89c7 4c89c6 | Pass the file and temporarily use the destination for stat.
1b27: b805000000 0f05 83f8fc 74f4 | fstat with retry at 1b27.
1b33: 85c0 7859 8b4618 2500f00000 3d00800000 7552 | On error go to 1b90. Test the file type in st_mode and reject non-regular at 1b98.
1b46: 4531c9 | Zero bytes received in r9d.
1b49: ba01880000 4429ca 741c | Request remaining bytes including one beyond capacity. Full goes to 1b6f.
1b53: 4b8d3408 31c0 0f05 83f8fc 74e9 | Read at base plus received. Retry interruption at 1b49.
1b60: 85c0 782c 7409 4101c1 ebde | Fail at 1b90, finish at 1b6f on EOF or add progress and repeat at 1b49.
1b6b: 00000000 | Unreachable padding.
1b6f: b803000000 0f05 85c0 750a 4489c8 c3 | Close. Return bytes read or fail at 1b84.
1b80: 31c0 c3 | Return zero for a missing file.
1b84: 83c8ff c3 | Return minus one.
1b90: 41b9ffffffff ebd7 | Arrange a read failure result through close at 1b6f.
1b98: 41b9feffffff ebcf | Arrange a type failure result through the same close.
```

The record reader takes a span (rdi, esi) and capacity in edx. It
returns a message pointer or zero in eax and the byte offset of the
first rejected record or the validated length in edx.

```text
12c0: 53 4154 4155 4156 4157 | Preserve rbx and r12 through r15 for GLib calls.
12c9: 4989fc 4189f5 4189d6 31db | Save span base, remaining bytes and slots. Start offset at zero.
12d4: 31c0 4585ed 743f | At end return success through 131a.
12db: b8400c4000 4585f6 7435 | If no slots remain reject overflow at 131a.
12e5: b8800b4000 4183fd04 722a | Fewer than four bytes means a short header.
12f0: b8000c4000 41833c1c40 751e | Require length 64 before considering the payload.
12fc: b8c00b4000 4183fd44 7213 | Fewer than 68 bytes means short text.
1307: 498d7c1c04 be40000000 31d2 eb11 | Pass the exact field to validation at 1326.
131a: 89da 415f 415e 415d 415c 5b c3 | Return offset, restore registers and return the result.
1326: ff142590004100 85c0 b8800c4000 74e4 | Invalid UTF-8 or a zero within 64 bytes returns an encoding error via 131a.
1336: 83c344 4183ed44 41ffce eb92 | Consume 68 bytes and a slot and loop to 12d4.
1360: 4889fa b911000000 f3a5 | Remember destination and copy 17 four-byte units.
136a: 4889df 89d6 e98c000000 | With Load's state in rbx, tail-enter Add at 1400 using the new slot.
```

## Two orders, one set of records

Add takes state and a slot after a capacity check. Index at 1420 is
independent of GTK. It walks backwards, shifting each greater ID once.
An already sorted load needs just one comparison per additional item.
Reverse order still needs 130816 comparisons and moves for 512 rows.

```text
1400: 53 4889fb e817000000 | Preserve state and insert at 1420.
1409: 4889df 89c6 5b e9ec000000 | Pass state and returned index to the label adapter at 1500.
1420: 8b4740 89b48700090000 | Fetch old count as candidate index and append the ID in file order.
142a: 4c8d8700010000 4189f1 ff4740 | Set r8 to sorted base, r9d to slot and increment count.
1437: 85c0 741f | No predecessor means insert at 145a.
143b: 418b5480fc 8d7204 418d7904 | Get previous ID in edx and compare previous text against incoming text.
1447: b940000000 f3a6 760a | Compare up to 64 unsigned bytes. Stop at 145a for smaller or equal.
1450: 41891480 ffc8 ebdf | Move predecessor up one and continue at 1437.
145a: 45890c80 c3 | Store the new ID and return its index in eax.
```

Remove receives state and a live slot ID. In both arrays it finds that
exact ID, slides successors left and leaves the unused tail outside the
new count. Clearing the header allows immediate reuse.

```text
14a0: 8b5740 ff4f40 4989f8 89f0 | Keep old count in edx, decrement live count, save state in r8 and ID in eax.
14ab: c70600000000 488dbf00010000 | Free the slot and address the sorted array.
14b8: 89d1 f2af 488d37 4883ef04 f3a5 | Search old count dwords for the ID. Copy the remaining ecx IDs from the next element into the gap.
14c5: 498db800090000 89d1 f2af | Find the same ID in the file-order array.
14d0: 4889fe 4883ef04 f3a5 c3 | Shift that suffix left too and return.
```

Label creation uses the sorted position. The fixed-length field need
never be zero terminated in storage.

```text
1500: 53 4154 4155 4889fb 4189f4 | Save registers. Keep state and index in rbx and r12d.
150b: 8bb4b300010000 4883c604 4c8dab00120000 | Look up the slot, skip the header and point r13 at scratch.
151d: 4c89ef b940000000 | Set destination and a 64-byte limit.
1525: ac 3c20 7403 aa e2f8 | Fetch and advance. Stop at 152d on space or copy the byte and loop to 1525 while budget remains.
152d: c60700 4c89ef ff142540004100 | Terminate the prefix and create a GTK label.
153a: 4989c5 4889c6 488b7b10 4489e2 ff142538004100 | Keep the label in r13 and insert into the list at the sorted index.
154e: 488b7b10 ff142550004100 415d 415c 5b c3 | Show the list including the new row wrapper and restore registers.
```

## Selection and keyboard

Activation and selection take the list, row and state. A null selection
or an index outside the current count leaves the editor alone.

```text
1580: 53 4889d3 4885f6 743a | Preserve state in rbx. Null goes to 15c3.
1589: 4889f7 ff142558004100 3b4340 732b | Get the row index. Unsigned comparison rejects negative and high indices at 15c3.
1598: 8bb48300010000 4883c604 ba40000000 | Resolve the ID, skip the header and start with all 64 bytes.
15a8: 85d2 740b 807c16ff20 7504 ffca | Check for zero before looking back. A non-space ends trimming at 15b7.
15b5: ebf1 | Recheck the reduced length at 15a8.
15b7: 488b7b30 5b ff242520004100 | Tail-call set_text with the exact trimmed length.
15c3: 5b c3 | Restore and return for an invalid row.
```

GTK passes a GdkEventKey in rsi. Its 32-bit modifier mask and key value
are at offsets 18 and 1c. A true result consumes the event.

```text
1600: 31c0 f6461801 7528 | Default to false. Leave shifted keys to GTK via 1630.
1608: 8b4e1c 81f90dff0000 7408 81f98dff0000 7515 | Return and keypad Enter go to 161b. Other keys return false at 1630.
161b: 50 4889d6 e81c000000 58 b801000000 c3 | Align, forward state as argument two to Save at 1640, restore stack and consume the key even on failure.
1630: c3 | Let GTK handle the event.
```

## Save and Delete

Save checks the read-only latch and capacity before acquiring any text.
The preparation helper reserves an unused slot only after the length
check. The only path out after acquiring text runs through g_free.

```text
1640: 53 4154 4155 4889f3 8b733c 85f6 7571 | Save rbx, r12, r13 and hold signal state in rbx. Report a load error at 16c0.
164f: bec00c4000 817b4000020000 7363 | At 512 rows report full through 16c0.
165d: 488b7b30 488db300110000 488d9380110000 ff142530004100 | Get the editor bounds in two iterators.
1676: 488b7b30 488db300110000 488d9380110000 b901000000 ff142528004100 | Get the complete owned text including hidden characters.
1694: 4989c4 4889c6 4889df e85e050000 | Keep ownership in r12. Prepare at 1c00 using state and text.
16a2: 4989c5 4c89e7 ff142588004100 | Preserve result in r13 and free the GTK text.
16af: 4489ee 4181fd00104100 7205 | A result below the state base is an error string for 16c0.
16bb: e980050000 | Continue with the reserved slot at 1c40.
16c0: 4889df e8b8030000 | Display the supplied message through 1a80.
16c8: 415d 415c 5b c3 | Restore the shared three-register frame and return.
1c00: b8000d4000 803e00 7435 31c9 | Default to empty error at 1c3f. Otherwise begin counting bytes.
1c0c: ffc1 803c0e00 740b 83f940 72f3 | Count until a zero at or before byte 64, looping at 1c0c.
1c19: b8400d4000 c3 | Return excess length without cutting a character.
1c1f: 488d8700400000 | Begin the free-slot search at state + 4000.
1c26: 833800 7406 4883c044 ebf5 | Step by 68 until a zero header at 1c31. The capacity check guarantees one.
1c31: 4889c7 e9c7000000 | Pass the slot and counted input to the packer at 1d00.
1c3f: c3 | Return the empty error.
1d00: 4989c0 b840000000 ab f3a4 | Save slot in r8. Write the count header 64 and copy ecx bytes.
1d0b: 498d4844 4829f9 b020 f3aa 4c89c0 c3 | Compute remaining bytes from end minus cursor, fill with spaces and return slot.
1c40: 4889df 31f6 4489ea e853fbffff | Stage at 17a0 with nothing omitted and r13 appended.
1c4d: 85c0 781f 4189c4 4889df 4489ee e8a1f7ffff | Failure goes to 1c70. Otherwise save sync result in r12d and add the slot at 1400.
1c5f: be400e4000 e95bfeffff | Set saved message and finish at 1ac4.
1c70: 41c7450000000000 bec00d4000 e93efaffff | Release the reservation, report replacement failure at 16c0 and leave editor and list alone.
```

Delete uses the same saved registers and return sequence. The GTK row
and the slot are kept separately across the file operation.

```text
1700: 53 4154 4155 4889f3 8b733c 85f6 75b1 | Preserve state and reject read-only via 16c0.
170f: 488b7b10 ff142580004100 4989c4 | Query the list for its current selection and keep it in r12.
171d: 4885c0 745e 50 5f ff142558004100 | No selection goes to 1780. Otherwise transfer the row to rdi via the stack and resolve the current index.
172b: 3b4340 7350 448bac8300010000 | Reject out-of-range indices at 1780 or retain the sorted ID in r13d.
1738: 4889df 4489ee 31d2 e85b000000 | Stage at 17a0 with this ID omitted and no addition.
1745: 85c0 7847 894344 | On failure report at 1790. Otherwise retain sync status in state +44.
174c: 4889df 4489ee e849fdffff | Remove the exact ID at 14a0.
1757: 4c89e7 ff142578004100 | Destroy the selected widget only after replacement.
1761: 448b6344 be800e4000 e955030000 | Restore sync status to r12d, set deleted message and finish at 1ac4.
1780: be800d4000 e936ffffff | Report missing or invalid selection at 16c0.
1790: bec00d4000 e926ffffff | Report failed publication at 16c0.
1a80: 488b7f28 ff242598004100 | Replace state with its status label and tail-call gtk_label_set_text.
1ac4: 4585e4 b8000e4000 0f45f0 4889df e8a9ffffff | Substitute the durability warning on nonzero status. Show it or the success message at 1a80.
1ad7: 488b7b30 be0f0a4000 31d2 ff142520004100 | Clear the editor with a zero-length string.
1ae9: 488b7b08 ff1425a0004100 e9cffbffff | Focus the editor and restore through 16c8.
```

## Stage and publish

Stage receives state, an ID to omit and an ID to append. Zero disables
either option. The controller guarantees that the result fits.

```text
17a0: 4989f8 4189f1 4531d2 488dbf00d00000 | Retain state in r8 and exclusion in r9d. Start r10d at zero and point rdi at staging.
17b0: 453b5040 7319 | At the live count advance to 17cf.
17b6: 438bb49000090000 41ffc2 4439ce 74ea | Fetch the next file-order ID. Skip the excluded one via 17b0.
17c6: b911000000 f3a5 ebe1 | Copy 17 dwords and loop to 17b0.
17cf: 85d2 7409 89d6 b911000000 f3a5 | If supplied, copy the appended slot too. Both paths reach 17dc.
17dc: 498db000d00000 4889fa 4829f2 | Set source to staging and length to cursor minus base.
17e9: 418b7838 498d8800130000 eb0a | Pass the directory and name scratch and tail-enter Publish at 1800.
```

Publish takes a directory descriptor, byte span (rsi, edx) and temporary
name scratch in rcx. It returns −1 for unchanged, 0 for durable success
or 1 after rename when the directory sync failed. A random suffix and
exclusive creation prevent reuse of someone else's temporary file.

```text
1800: 53 4154 4155 4156 4157 | Save rbx and r12 through r15.
1809: 89fb 4989f4 4189d5 4989ce | Retain directory, data, length and name buffer respectively.
1814: 4889cf be300a4000 b907000000 f3a4 | Copy the seven bytes .notes- into scratch.
1823: 498d7e20 be08000000 31d2 b83e010000 e868010000 | Request eight random bytes at scratch +20 via retry helper 19a0.
1838: 83f808 0f85e2000000 | Reject a short or failed getrandom at 1923.
1841: 498b5620 498d7e07 b910000000 | Load the random word, point after prefix and count sixteen digits.
184e: 89d0 83e00f 8a80f00a4000 aa 48c1ea04 e2ee | Map low nibble to a hex digit, store, shift and repeat at 184e.
1860: 8917 89df 4c89f6 bac1000000 41ba80010000 | Terminate with the exhausted word, pass directory and name, request exclusive private creation.
1872: b801010000 e824010000 85c0 0f889f000000 | openat via 19a0. Failure goes directly to 1923 without unlink.
1884: 4189c7 89c7 4c89e6 4489ea e84c010000 | Save fd in r15d and write the full span at 19e0.
1894: 85c0 7548 4489ff b84a000000 e8fb000000 | On write error close at 18e0. Otherwise sync file via 19a0.
18a5: 85c0 7537 4489ff b803000000 0f05 | On sync error close at 18e0. Otherwise close once.
18b3: 85c0 7535 89df 4c89f6 89da 41ba200a4000 | On close error unlink at 18ec. Set both rename directories and names.
18c4: b808010000 e8d2000000 85c0 751a | renameat via 19a0. On error unlink at 18ec.
18d2: eb2c | After rename, only the directory sync at 1900 remains.
18e0: 4489ff b803000000 0f05 eb00 | Close the temp fd before cleanup at 18ec.
18ec: 89df 4c89f6 31d2 b807010000 e8a3000000 eb24 | Best effort unlinkat of our own temporary file via 19a0. Return failure at 1923.
1900: 89df b84a000000 e894000000 85c0 0f95c0 0fb6c0 eb10 | Sync directory. Convert any error to 1 and return through 1926.
1923: 83c8ff | Set unchanged result to minus one.
1926: 415f 415e 415d 415c 5b c3 | Restore registers and return.
19a0: 4189c1 4489c8 0f05 83f8fc 74f6 c3 | Save syscall number in r9d and retry at 19a3 only for EINTR.
19e0: 85d2 74ec b801000000 0f05 83f8fc 74f0 | With zero remaining finish at 19d0. Otherwise write and retry EINTR at 19e0.
19f0: 85c0 7e07 4801c6 29c2 ebe5 | Reject zero or negative progress at 19fb. Advance the source and subtract bytes written before looping to 19e0.
19fb: 83c8ff c3 | Return failure.
19d0: 31c0 c3 | Return success.
```
