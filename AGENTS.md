# AGENTS.md

## Cursor Cloud specific instructions

### Overview

This is **miniFTPd**, a C++ FTP server/client for Linux. The source lives in `FTP/` (server) and `FTP/client/` (client).

### Build

The code was written for older g++ (pre-C++14). With modern g++ (13+), use these compatibility flags:

- **Server:** `make CFLAGS="-Wall -g -Wno-narrowing"` in `FTP/`
- **Client:** `g++ -std=c++11 -Wno-narrowing -o ftp ftp.cpp ../sysutil.cpp` in `FTP/client/`

### Run

- The server **must run as root** (`sudo ./miniftpd`), reads `miniftpd.conf` from the current working directory, and listens on port 21.
- The server authenticates users against `/etc/shadow`, so a Linux system user with a password is required. Create one with: `sudo useradd -m -s /bin/bash ftptest && echo "ftptest:test123" | sudo chpasswd`
- After login, the server `chdir`s to the user's home directory and drops privileges to that user's UID/GID.
- The `STOR` (upload) command implementation is incomplete — it opens the data connection and sends 150 but never reads data. `RETR` (download), `LIST`, `MKD`, `RMD`, `DELE`, `CWD`, `PWD`, `SIZE`, `RNFR/RNTO` all work.

### No lint or automated tests

This project has no linter configuration and no automated test suite. Validation is done by building (`make`) and testing manually via FTP clients.
