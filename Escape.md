# Sandbox Escapes

## Homebrew shells
[List](https://gtfobins.github.io/)

If the challenge is a homemade shell with some artificial limitations, gtfobins lists myriad ways to escape. These aren't vulnerabilities, per se, but intended functionality of applications that are commonly installed.

## Python
[Tell me more](https://book.hacktricks.xyz/misc/basic-python/bypass-python-sandboxes)

Python has **so many** ways to introspect, reflect, reload, import, execute unintended code.

Here's a pretty simple one:

```
import statistics
statistics.random._os._execvpe("/bin/sh", [], {})
```