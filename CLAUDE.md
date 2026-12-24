fastfetch-style system info tool for the DS and DSi.

- Build: `make` (devkitARM with libnds 2.0 / calico). There are no automated tests.
- Only show values actually read from the console. If a read fails, leave the row out instead of showing a placeholder.
- Both screens fit only 32 text columns.
- Region and serial number are available only in DSi mode.
