CTF challenges are usually pretty close to minimal working examples of some specific exploit. Here are some things to look out for, and what avenues they may open

### pthreads
[Tell me more](Vectors)

New threads get their stack allocated with mmap, and it may or may not be possible to double-free your way to controlling that space.

### C++ containers mixed with pointers
[Tell me more](Vectors)

Containers do dynamic allocation in the background. Pointers to their internals don't stay valid.

### `fork()`
If some protection is enabled in the child process (for example, seccomp), you may be able to break into the parent process somehow to evade it. Do they communicate?

### `printf()` on non-constant format
There's no reason to `printf(user_input)` unless you're opening up for a format string exploit.

### `system()` imported from libc
OK, this one is pretty obvious

