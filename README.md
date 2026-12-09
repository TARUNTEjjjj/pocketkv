# PocketKV

[![C++ checks](https://github.com/TARUNTEjjjj/pocketkv/actions/workflows/ci.yml/badge.svg)](https://github.com/TARUNTEjjjj/pocketkv/actions/workflows/ci.yml)

A small persistent key-value database in C++20. PocketKV stores changes in an
append-only binary file, rebuilds an in-memory index when opened, and verifies
checksums before trusting records. Use it from the terminal or link its library
into a C++ application.

The project explores storage-engine fundamentals: binary formats, disk offsets,
resource ownership, file locking, failure handling, and recovery. Version 0.1.0
targets Linux and macOS, with no third-party runtime dependencies.

## Try it

Requires a C++20 compiler (GCC or Clang), CMake 3.20+, and a build tool such as Make
or Ninja. Python 3.9+ enables the additional CLI integration tests.
Creating a database requires a readable, writable parent directory on a local
filesystem that supports hard links, advisory locking, and directory synchronization.
Opening a database that still holds only its header also requires read permission
on its directory: the Store opens and syncs that directory, in case the database's
creator failed before syncing it.

```sh
git clone https://github.com/TARUNTEjjjj/pocketkv.git
cd pocketkv
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DPOCKETKV_WARNINGS_AS_ERRORS=ON
cmake --build build --parallel
ctest --test-dir build --output-on-failure

./build/pocketkv demo.db put theme dark
# Saved.
./build/pocketkv demo.db get theme
# dark
./build/pocketkv demo.db put theme light
# Saved.
./build/pocketkv demo.db stats
# keys: 1
# records: 2
# file_bytes: 83
# live_value_bytes: 5
./build/pocketkv demo.db delete theme
# Deleted.
./build/pocketkv demo.db verify
# OK: 3 records, 0 keys.
```

Each command is a new process, so `get` demonstrates reopening persisted data.
The displayed counts assume a new `demo.db`.

## Commands

Syntax: `pocketkv DATABASE COMMAND [ARGUMENTS]`.

| Command | Result |
| --- | --- |
| `init` | Create an empty database or validate an existing database |
| `put KEY VALUE` | Insert or replace a value; create the database if absent |
| `put-stdin KEY` | Read exact value bytes from standard input until EOF, then insert or replace; create the database if absent |
| `get KEY` | Print a value and a trailing newline |
| `get-raw KEY` | Write the exact value bytes without an added newline |
| `delete KEY` | Append a deletion record if the key exists |
| `keys` | List current keys in bytewise sorted order, escaping nonprintable bytes and backslashes |
| `keys-prefix PREFIX [LIMIT [AFTER]]` | List a bounded page of matching keys, strictly after an optional raw-key cursor; default 100, maximum 1,000 |
| `stats` | Show live keys, total log records, file size, and live value bytes |
| `snapshot NEW_PATH` | Write a compact, independently usable database containing current live keys; refuse an existing destination |
| `verify` | Scan and validate the complete database without changing it |
| `repair` | Explicitly discard a structurally incomplete final record |

Exit codes: **0** success, **1** missing key, **2** invalid input, database error,
or input/output failure. Key/value arguments are validated before the database is
opened, so an invalid `put` does not create an empty file. Each command closes the
database, releasing its lock, before it prints anything, so a pager or slow pipe
reading `keys`, `keys-prefix` or `get-raw` output never locks other commands out.
Every output command, including help and version, checks its final write. A mutation may already be
saved when printing its acknowledgement fails; an output error does not roll it back.
Writing to a closed pipe instead ends the command with SIGPIPE (shells report
status 141), and a mutation may already be saved in that case too.
Only `init`, `put`, and `put-stdin` create missing files. Keys are 1–4,096 bytes; values are
0–1,048,576 bytes. The library supports embedded NUL bytes. Command-line arguments
cannot carry NUL bytes and are subject to the operating system's argument-size
limits. Use `put-stdin` for binary data or large values; `get` and `get-raw` emit
stored bytes unchanged.

### Files and pipelines

```sh
./build/pocketkv assets.db put-stdin avatar < avatar.png
./build/pocketkv assets.db get-raw avatar > restored.png
cmp avatar.png restored.png

printf 'first line\nsecond line\n' | ./build/pocketkv notes.db put-stdin draft
./build/pocketkv notes.db get-raw draft
```

`put-stdin` preserves every byte, including NULs and trailing newlines. Empty input
stores an empty value. It validates the key before reading, then reads at most
1,048,577 bytes to detect an oversized value. Input errors and oversized values
return exit code 2 without creating or changing the database. The database is
opened only after valid input reaches EOF, so waiting for a producer does not
hold its lock. EOF ends the value; the CLI cannot detect whether an upstream
producer exited successfully before closing its pipe.

### Compact snapshots

```sh
./build/pocketkv notes.db snapshot notes-backup.db
./build/pocketkv notes-backup.db verify
```

The library exposes `db.snapshot("notes-backup.db")`. A snapshot preserves all
current key/value bytes, including binary data and empty values, while omitting
deleted keys and superseded records. It validates each live record, bounds payload
buffering by the maximum record size rather than the database size, and keeps the
source lock throughout.
The source is unchanged and subsequent source writes do not affect the copy.

The destination must not exist, including as a symlink. A private file in its
directory is synchronized before atomic publication, followed by directory
synchronization. Failures before publication leave no destination; a failure
after publication may leave a complete copy even though the command reports an
error. Inspect that copy before retrying. The destination filesystem needs the
same hard-link and synchronization support as ordinary database creation.
This is a logical snapshot of live data, not an archival copy of historical log
records. As with all Store operations, serialize calls from multiple threads.

## C++ API

```cpp
#include <pocketkv/store.hpp>
#include <iostream>

int main() {
    pocketkv::Store db("settings.db");
    db.put("theme", "dark");
    if (auto value = db.get("theme")) {
        std::cout << *value << '\n';
    }
    db.erase("theme");
}
```

The `Store` owns its file descriptor and exclusive advisory lock through RAII.
It is neither copyable nor movable. Methods throw `pocketkv::Error`, with a
structured `ErrorCode`; `get` returns `std::nullopt` for absent keys. When memory
runs out, a method throws `std::bad_alloc` instead. `put` and `erase` allocate all
they need before appending, so a mutation whose record was synced always returns
normally.

### Bounded key discovery

Use `keys_page` when copying every live key would use too much memory:

```cpp
std::optional<std::string> cursor;
for (;;) {
    auto page = db.keys_page("user/", 100,
        cursor ? std::optional<std::string_view>(*cursor) : std::nullopt);
    if (page.empty()) break;
    for (const auto& key : page) std::cout << key << '\n';
    cursor = page.back();
}
```

An empty prefix matches all keys. Prefixes may contain NUL bytes and are limited
to 4,096 bytes; a supplied cursor must be a valid nonempty key. Limits are
1–1,000 inclusive. The ordered index seeks to the prefix or exclusive cursor,
then copies at most the requested number of matching keys: O(log N + L) index
steps for N live keys and page limit L, plus string comparison/copying costs.
This bounds result memory, not the existing in-memory index or startup scan.
The file format is unchanged, and page reads append no records.

Pages reflect the current index, not a snapshot. Between calls, deleted cursor
keys remain valid positions; inserted keys before the cursor will not appear.
Continue using the last returned raw key until a page is empty. The CLI equivalent
is `pocketkv data.db keys-prefix 'user/' 100 'user/099'`. CLI output escapes keys
like `keys`; the `AFTER` argument is the original key, not its escaped display.

Install with `cmake --install build --prefix "$PWD/install"`. A consuming CMake
project uses:

```cmake
find_package(PocketKV CONFIG REQUIRED)
target_link_libraries(my_app PRIVATE PocketKV::pocketkv)
```

Configure that project with `-DCMAKE_PREFIX_PATH=/absolute/path/to/pocketkv/install`.
See [the example](examples/basic.cpp) and [external consumer test](tests/consumer).
Custom `CMAKE_INSTALL_BINDIR`, `CMAKE_INSTALL_LIBDIR` and
`CMAKE_INSTALL_INCLUDEDIR` values are supported. Keep them relative to move the
installation as a unit. Given only the prefix, CMake finds the package under
`lib` on every platform, but under other library directories only on some
platforms (Debian and Ubuntu skip `lib64`) or never (`tools/lib`). With any
library directory other than `lib`, also pass
`-DPocketKV_DIR=/absolute/path/to/pocketkv/install/<libdir>/cmake/PocketKV`.
Tests move the installation, run its CLI, and configure, build and run a
separate library consumer exactly this way, including with custom directories.

## Integrity and recovery

- File and record headers have independent CRC32 checksums; each record also has
  a payload checksum. Length limits are checked before allocating payload memory.
- Opening scans every record, including overwritten values and deletion records.
  A bad checksum or invalid format stops the scan and leaves the file unchanged.
- An incomplete final record is an error by default. `repair` validates all
  available header fields, then truncates only that incomplete suffix. It reports
  the number of removed bytes. Earlier records remain intact.
- Partial length fields must still admit a valid completion. If the bytes already
  imply an impossible key/value length or a value on a deletion record, repair
  reports corruption and preserves the file.
- Repair does not reconstruct missing bytes or fix a complete corrupted record.
  A short header has missing checksum bytes that cannot be verified. An otherwise
  valid truncated suffix cannot reveal whether its cause was a crash or corruption.
- A crash can also leave the file longer than its last record, with space that
  was never written reading back as zero bytes. Every record starts with nonzero
  magic, so zeros from the end of the last complete record to the end of the file
  hold no record: they are an error by default, and `repair` discards them like
  an incomplete final record. Any other bytes there are corruption, including
  stale non-zero bytes, zeros followed by data, and a final record whose complete
  header is followed by zeros instead of its payload, as a crash during a large
  put can leave. Every command refuses such a file, `repair` included, and the
  error names the byte offset of the failing record, where the valid records end.
- Recovering the records before that offset takes a manual cut. While nothing has
  the database open, keep a copy and keep only the bytes before the offset: for an
  error that ends in `at byte 101`, run `cp demo.db demo.db.bak`, then
  `head -c 101 demo.db.bak > demo.db`, then `verify`. The cut discards the failing
  record and everything after it, so keep the copy until the remaining values
  are confirmed.
- Each mutation appends its record with one `writev` call, then calls `fsync`
  before updating the in-memory index and returning. On macOS it uses
  `fcntl(F_FULLFSYNC)` instead, because macOS `fsync` does not flush the drive's
  write cache; filesystems without `F_FULLFSYNC` fall back to `fsync`. New-file
  initialization also syncs the parent directory, and so does opening a database
  that still holds only its header, in case its creator failed before that sync.
- After an append or sync failure, the Store truncates the file back to its last
  acknowledged record and syncs that, so no later open adopts the failed record;
  the object then refuses further operations until reopened. If the truncation or
  its sync fails too, the failed operation's on-disk outcome is uncertain. A
  process killed in the middle of an append can still leave an incomplete final
  record.

Keep a copy before deliberately running `repair`. CRC32 detects accidental damage;
it is not authentication or encryption. Tests exercise process exits and truncated
writes, not physical power loss. OS, filesystem, and hardware behavior still govern
what survives a power failure; PocketKV does not promise production-grade durability.

## Scope and tradeoffs

PocketKV permits **one open Store per database**, including read commands. Every
open requires read/write access, and callers must serialize use of a Store across
threads. `flock` is advisory: other programs can ignore it. Renaming, unlinking, or
replacing an open database and changing it externally are unsupported.
An inherited Store rejects data access and mutation in a forked child with
`ErrorCode::invalid_argument`, before touching the file or copied index. Its
`repaired_bytes()` accessor still reports historical constructor metadata.
Close the child's inherited instance and open a fresh Store; a fresh open still
reports lock contention while the parent owns that database. Closing the child's
copy does not release the parent's lock. This guard does not make Store or its
destructor async-signal-safe after a multithreaded process forks; such children
must follow the platform's fork/exec restrictions.
A Store's lock ends when the process that opened it destroys that Store, even if
a forked child still holds its inherited copy: the parent, or the child with a
fresh Store, can then reopen the database.
A path such as `/dev/fd/3` that names an already open descriptor is rejected.
In a sticky directory that other users can write, whether world-writable such as
`/tmp` or group-writable, an existing database must belong to you or to the
directory's owner. Linux applies this rule to `O_CREAT` opens with
`fs.protected_regular=2`; level 1, the default on many distributions, covers
only world-writable directories. A file another user planted there fails with
`ErrorCode::invalid_argument` instead of collecting your records. Elsewhere, anyone
who can write the directory can replace its files, so keep databases in
directories other users cannot write.

The log grows with every update; deleted and overwritten payloads remain on disk.
There is no in-place compaction, transaction API, SQL, concurrent reader mode, encryption,
Windows backend, or network-filesystem guarantee. A bounded value size limits each
read allocation, but total index memory grows with the number and length of live
keys. Every CLI invocation scans the log, so this implementation favors clarity
and inspectability over large-database throughput.

The [reproducible storage experiment](docs/benchmarks.md) measures warm reopen,
indexed reads and puts that each sync to disk as overwrite history grows. It includes
the benchmark executable, raw trial data, timing boundaries and limitations.

Next steps: atomic in-place compaction with a documented locking protocol and configurable
sync policy. These are future work.

## Testing and design

```sh
cmake -S . -B build-sanitize -DCMAKE_BUILD_TYPE=Debug \
  -DPOCKETKV_SANITIZERS=ON -DPOCKETKV_WARNINGS_AS_ERRORS=ON
cmake --build build-sanitize --parallel
ctest --test-dir build-sanitize --output-on-failure
```

Tests cover persistence, updates/deletions, binary values, bounds, randomized
operations against an independent map, locking, partial writes, corruption,
explicit repair, CLI contracts, and installation into a separate C++ project.
The `real-world-scenarios` suite adds file and pipe imports, a session-cache
lifecycle, interrupted input, and SIGKILL/restart checks against an independent
record decoder and acknowledgement ledger.
An isolated test build also injects sync failures, read failures, interruptions,
short reads and writes, allocation failures and a foreign file owner to check
error handling and recovery without changing the production library's system
calls. A test build of the CLI fails large allocations, to check that running out
of memory is reported as an error rather than printed as partial output.
GitHub Actions runs GCC and Clang on Linux and Clang on macOS, including an
AddressSanitizer/UndefinedBehaviorSanitizer build.

- [File format](docs/format.md)
- [Engineering decisions](docs/engineering.md)
- [Verification details](docs/verification.md)
- [Storage benchmark: overwrite history versus live keys](docs/benchmarks.md)

Licensed under [MIT](LICENSE).

## GitHub resource collection

Explore the project-specific [resource catalog](resources/README.md): curated references, star-ranked discovery, dated source metadata, cached failure recovery and an optional read-only server API. The catalog snapshot is updated manually rather than by scheduled GitHub Actions; hosted sites still follow their existing deployment process.
