# PCDRV host protocol

PCDRV lets a program running on a PlayStation 1 reach files and services on a host machine: an emulator, or a monitor driving a console over a link. The program executes `break` instructions; the host traps them, does the work, writes the results into the program's registers and memory, and resumes the program after the `break`. On a console with nothing serving the calls, a `break` is an ordinary exception handled by the BIOS.

This document describes the calls, how the host interprets the names a program passes, the names that do not refer to files (network streams, the program's command-line arguments, and information about the host), and how a program finds out whether a host or a debugger is there.

Hosts implementing it today: [PCSX-Redux](https://github.com/pcsx-redux/pcsx-redux) and [psxmon](https://github.com/pcsx-redux/psxmon). The guest-side wrappers are in nugget's [common/kernel/pcdrv.h](https://github.com/pcsx-redux/nugget/blob/main/common/kernel/pcdrv.h).

## Calls

A call is a `break 0, N` instruction, that is, a `break` whose 20-bit code field (bits 6 to 25 of the instruction) holds `N`. The BIOS documentation writes these as `BRK(N)`.

| Code | Call | Arguments | Result in `v1` on success |
|------|------|-----------|---------------------------|
| 0x101 | PCinit | none | none |
| 0x102 | PCcreat | `a0` name | handle |
| 0x103 | PCopen | `a0` name, `a2` mode | handle |
| 0x104 | PCclose | `a0` handle | none |
| 0x105 | PCread | `a1` handle, `a2` length, `a3` destination address | bytes read |
| 0x106 | PCwrite | `a1` handle, `a2` length, `a3` source address | bytes written |
| 0x107 | PClseek | `a0` handle, `a2` offset (signed), `a3` origin | new position |

On success `v0` is 0. On failure `v0` is -1, and so is `v1` for the calls that return a value in it.

The original devkit library passes the first argument of these calls in `a1`. Hosts read the name and the handle from `a0` for PCcreat, PCopen, PCclose and PClseek, so a caller puts it in both `a0` and `a1`; nugget's wrappers do. PCcreat also passes 0 in `a2`, where the devkit library passed file attributes; hosts ignore it.

A host only treats `break 0, 0x101` to `break 0, 0x107` as calls. Every other `break` reaches the BIOS as usual.

- **PCinit** may close every open handle. Call it once, before opening anything.
- **PCcreat** creates the named file, or empties it if it exists, and opens it for reading and writing. A program must not rely on it creating missing directories.
- **PCopen** opens an existing file. Mode 0 opens it read-only; mode 1 for reading and writing. Other modes are reserved.
- **PCclose** releases the handle. Closing a handle that is not open may succeed or fail.
- **PCread** copies up to `length` bytes from the current position to memory and advances the position. A read that reaches the end of the file returns fewer bytes than asked. A read starting at the end of a file returns 0 or fails, depending on the host. To learn a file's size, seek to its end.
- **PCwrite** writes `length` bytes from memory at the current position. Writing to a handle opened read-only writes nothing: the call fails or returns 0.
- **PClseek** moves the position to `offset` from the origin: 0 the start, 1 the current position, 2 the end. It returns the new position. Any other origin is reserved, as is a position before the start.

A handle is a non-negative number, and 0 is a valid handle. A host may cap the length of one read or write, the size of a file, or the number of files a program creates, and fails the call past its caps.

## Names

A name is a NUL-terminated string in the program's memory, at most 255 bytes long. Hosts treat it as bytes.

A name that starts with a scheme followed by `://` is a **scheme name**: it never refers to a file. The scheme is one or more of the characters `A`-`Z`, `a`-`z`, `0`-`9`, `+`, `-` and `.`. A scheme name the host does not serve fails to open. PCcreat on any scheme name fails. Names starting with `probe:` are reserved and are not files either.

Every other name is a **file name**, relative to a directory the host chooses. A program should use `/` to separate directories, and should not use absolute names or `..`: a host may refuse a name that leaves its directory.

## Network streams

A host may let the program open TCP connections. It is off unless the person running the host turns it on. The host may also restrict which destinations are allowed.

- **`tcp://HOST:PORT`** connects to `HOST` on the decimal `PORT` (1 to 65535) and returns a handle. The open fails if networking is off, the destination is not allowed, or no connection is made within a few seconds.
  - PCread never waits: it returns whatever has arrived, up to `length` bytes, and 0 if nothing has. It fails once the connection is closed and everything received has been read.
  - PCwrite sends the bytes. PClseek fails.
- **`probe:net`** opens only while networking is on, so a program can find out whether it may connect before trying. Reads return 0; PCwrite and PClseek fail. Close it like any handle.

An allowed-destination list matches the `HOST:PORT` text exactly as the program wrote it. PCSX-Redux only connects to IPv4 addresses; psxmon also accepts an IPv6 host in brackets.

## Program arguments

A program reads its command line by opening **`args://`** with PCopen, read-only. The host serves it from its own configuration (a command-line option of the emulator or the monitor), so the arguments belong to one run and no file is left behind for the next one.

The contents are the program's `argv`, `argv[0]` first, each argument followed by a NUL byte. There are `argc` arguments, at least one. The host picks `argv[0]`, normally the name of the executable it loaded. The bytes are passed as given; no encoding is implied.

The handle reads like a read-only file holding those bytes: PCread returns them and returns 0 at the end, PClseek works, PCwrite fails. Every open starts at the beginning and reads the same bytes. If the host has no arguments to give, the open fails.

The name is exactly `args://`. Anything after the `://` is reserved.

A program that cannot fit all of the arguments in the space it has must behave as if the open had failed.

## Detecting a host or a debugger

Any library can find out whether something services `break` instructions, a PCDRV host or a debugger, without risking a crash, and without depending on startup code. It needs the BIOS kernel to be running. Since PCinit may close every open handle, it runs before anything opens a PCDRV handle, normally once at startup; a library that comes later reuses that answer.

A `break` that nothing services goes to the BIOS, which delivers event class `F0000010h`, spec `1000h`, before calling `SystemError` (A(40h)). A callback on that event is the lowest-priority break handler: it only runs when nothing else took the `break`.

1. Open an event with OpenEvent (B(08h)) on class `F0000010h`, spec `1000h`, mode `1000h` (call a function), and enable it with EnableEvent (B(0Ch)). Do both in a critical section when an interrupt handler may open events too, and leave interrupts as they were afterwards. OpenEvent returns `FFFFFFFFh` when the event table is full; the program then stops here and treats the host as absent, since without the callback a `break` that nothing services ends in `SystemError`.
2. Set `v0` to -1, then call PCinit, so that a `break` resumed by a debugger that leaves the registers alone does not read as a host's 0.
3. If the callback runs, it sets a flag, adds 4 to the interrupted thread's saved program counter so it resumes after the `break`, and calls ReturnFromException (B(17h)), so `SystemError` is never reached. The saved program counter is the word at offset `88h` of the current thread control block; the word at `108h` points to the process control block, whose first word points to that thread control block.
4. Keep PCinit's `v0`, then close the event with CloseEvent (B(09h)), which overwrites the register.

If the callback ran, nothing serviced the `break`. If it did not, check the kept `v0`: 0 means a PCDRV host answered; anything else means something took the `break` without serving files, such as a monitor running without file service or a debugger stopping on it.

A program's startup code can do this before `main`, read `args://` if a host answered, and pass the arguments to `main`. Without a host, or when `args://` fails, it passes `argc` 1 with the program's built-in name as `argv[0]`.

## Host information

Opening **`about://`** with PCopen, read-only, describes the host, so one open tells a program everything the host serves. A host that predates this name fails the open; the program then falls back to trying the names it needs.

The handle reads like `args://`: a read-only file, read to 0 at the end, PClseek works, PCwrite fails, every open starts at the beginning. Its contents are ASCII lines, each ending with a line feed, of the form `key=value`. A key is made of lowercase letters, digits and `-`, and appears at most once. A reader ignores keys it does not know and lines it cannot parse.

| Key | Value |
|-----|-------|
| `host` | Name of the host program, for example `pcsx-redux` or `psxmon`. Always present. |
| `version` | Version of the host program, in the host's own format. Always present. |
| `files` | `1` if file names are served, `0` if not. |
| `schemes` | The schemes the host would open right now, separated by spaces, without `://`. `args` is only listed while the host has arguments to give, and `tcp` only while networking is on. `about` is always listed. |
| `probe` | The `probe:` names the host would open right now, separated by spaces, for example `net`. |

For example:

```
host=pcsx-redux
version=1.0.0
files=1
schemes=about args
probe=
```

The contents are fixed when the handle is opened and describe that moment: a host may change what it serves while the program runs, for example when networking is turned on, and a program that wants to know opens `about://` again.

The name is exactly `about://`. Anything after the `://` is reserved.

## Hosts

- **PCSX-Redux** serves the calls while its PCDRV setting is on (`-pcdrv`), from the directory set by `-pcdrvbase`. `-pcdrvnet` turns networking on and `-pcdrvnetallow HOST:PORT,...` restricts it. The web build fails every network name.
- **psxmon** serves the calls for a program it runs, from the directory given to `--pcdrv`. `--pcdrv-net` turns networking on and `--pcdrv-net-allow HOST:PORT`, repeatable, restricts it.
