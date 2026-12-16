# Commonly Used Linux Commands

Notes pulled together from the old `Learn_To_Hack` repo and grouped by category. Tested all 42 examples on Ubuntu (WSL2 and Ubuntu 24.04) and fixed a few mistakes from the original files (`xxd` byte counts and `-u` output, `mv -f` vs `-v`, OpenBSD `nc` not having `-e`, and Debian/Ubuntu `which` missing GNU-only flags like `--skip-dot`).

## Files

| Command | What it does | Example you actually ran |
|---|---|---|
| `cat` | Reads files and prints them to standard output, or joins multiple files together. | `cat -n a.txt` -> `1 line1` / `2 line2` |
| `chmod` | Changes file or directory permissions (`r`, `w`, `x`, or octal modes like `755` and SUID `4755`). | `chmod 755 script.sh && ls -l script.sh` -> `-rwxr-xr-x` |
| `cp` | Copies files or directories from a source to a destination (`-r` for directories, `-p` to keep attributes). | `cp a.txt a_copy.txt` -> created `a_copy.txt` |
| `file` | Inspects magic bytes to identify a file's real type regardless of extension (`-b` hides filename). | `file -b /bin/ls` -> `symbolic link to ../lib/cargo/bin/coreutils/ls` |
| `find` | Searches a directory tree in real time by name, type, size, permissions, or modification time. | `find . -maxdepth 1 -name "*.txt" \| sort` -> listed `./a.txt` through `./users.txt` |
| `hexdump` | Dumps file bytes in hex, decimal, or ASCII (`-C` shows canonical hex + ASCII). | `printf "hello" \| hexdump -C` -> `00000000  68 65 6c 6c 6f                                    \|hello\|` |
| `ls` | Lists files and folders (`-a` includes hidden files, `-l` shows permissions/size/timestamps). | `ls -la a.txt` -> `-rw-r--r-- ... a.txt` |
| `mkdir` | Creates directories (`-p` creates any missing parent directories, `-m` sets permissions). | `mkdir -p nested/sub && ls -d nested/sub` -> `nested/sub` |
| `mv` | Moves or renames files and directories (`-i` prompts before overwrite, `-v` prints each move). | `mv a_copy.txt a_renamed.txt` -> renamed to `a_renamed.txt` |
| `nano` | Terminal text editor for quick edits (`-l` line numbers, `-c` cursor position, `-w` no wrapping). | `nano --version \| head -n 1` -> `GNU nano, version 8.7.1` |
| `objdump` | Inspects compiled binaries and object files (`-d` disassembles, `-t`/`-T` prints symbols). | `objdump -T /bin/ls \| head -n 3` -> `/bin/ls:     file format elf64-x86-64` |
| `pwd` | Prints the current working directory (`-L` keeps symlinks, `-P` resolves physical path). | `pwd -P` -> `/tmp/cmd_test` |
| `rsync` | Syncs files locally or over SSH, transferring only changed data (`-a` archive, `--dry-run` test). | `rsync -a a.txt nested/ && ls nested/a.txt` -> `nested/a.txt` |
| `stat` | Shows detailed file metadata like size, permissions, owner, inode, and timestamps (`-c` formats output). | `stat -c "%s %n" hello.txt` -> `6 hello.txt` |
| `tar` | Bundles and extracts `.tar` / `.tar.gz` archives (`-c` create, `-x` extract, `-t` list, `-z` gzip). | `tar -czf archive.tar.gz a.txt b.txt && tar -tzf archive.tar.gz` -> `a.txt` / `b.txt` |
| `touch` | Creates an empty file or updates access/modification timestamps (`-c` skips creating if missing). | `touch -c hello.txt && ls hello.txt` -> `hello.txt` |
| `tree` | Displays a directory structure as an indented tree (`-L` limits depth, `-d` shows directories only). | `tree -L 1 /tmp/t` -> showed `a` and `b` (`3 directories, 0 files`) |

## Text

| Command | What it does | Example you actually ran |
|---|---|---|
| `awk` | Scans text line by line and extracts or formats fields (`-F` sets the field delimiter). | `awk -F ':' '{print $1}' users.txt` -> `alice` / `bob` |
| `base64` | Encodes or decodes Base64 data (`-d` decodes, `-w 0` disables line wrapping). | `printf "hello" \| base64` -> `aGVsbG8=`; `printf "aGVsbG8=" \| base64 -d` -> `hello` |
| `diff` | Compares two files line by line (`-u` unified patch format, `-i` ignore case, `-r` recursive). | `diff -u a.txt b.txt` -> showed `-line2` / `+line3` |
| `echo` | Prints text or variables (`-n` omits trailing newline, `-e` enables `\n`/`\t` escapes). | `echo -e "line1\nline2"` -> `line1` / `line2` |
| `grep` | Searches files or streams for matching text (`-i` ignore case, `-n` line numbers, `-r` recursive). | `grep -n "line3" b.txt` -> `2:line3` |
| `sed` | Stream editor for find-and-replace and line filtering (`-n` quiet, `-i` in-place, `-E` extended regex). | `sed 's/line/row/g' a.txt` -> `row1` / `row2` |
| `sort` | Sorts lines alphabetically or numerically (`-u` unique, `-n`/`-g` numeric, `-h` human sizes). | `sort -u dup.txt` -> `apple` / `banana` |
| `strings` | Extracts printable ASCII strings from binary files (`-n` sets minimum length, `-t x` prints hex offset). | `printf 'abc\0hello_world\0' \| strings -n 5` -> `hello_world` |
| `uniq` | Filters or counts adjacent duplicate lines (usually piped after `sort`; `-c` adds counts). | `sort dup.txt \| uniq -c` -> `1 apple` / `2 banana` |
| `xxd` | Creates or reverses hex dumps (`-p` plain hex, `-r` reverse to binary, `-u` uppercase hex). | `printf "hello" \| xxd -p` -> `68656c6c6f`; `printf "hello" \| xxd -u` -> `00000000: 6865 6C6C 6F                             hello` |

## Network

| Command | What it does | Example you actually ran |
|---|---|---|
| `curl` | Transfers data over HTTP/HTTPS and other protocols (`-I` headers, `-L` follow redirects, `-o` save file). | `curl -sI https://example.com \| head -n 1` -> `HTTP/2 200` |
| `ifconfig` | Legacy tool for viewing and configuring network interfaces (`-a` shows all interfaces). | `ifconfig lo \| head -n 2` -> `lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536` / `inet 127.0.0.1` |
| `ip` | Modern replacement for `ifconfig`/`route`/`arp` to inspect interfaces, IPs, routes, and neighbors. | `ip -br addr show lo` -> `lo               UNKNOWN        127.0.0.1/8 ...` |
| `nc` | Netcat reads/writes raw TCP or UDP connections (`-l` listen, `-z` scan, `-v` verbose; OpenBSD `nc` has no `-e`). | `nc -l -p 14444 </dev/null & nc -zv 127.0.0.1 14444` -> `Connection to 127.0.0.1 14444 port [tcp/*] succeeded!` |
| `nmap` | Scans hosts, open ports, and service versions (`-sn` ping scan, `-sV` versions, `-p` ports). | `nmap -sn 127.0.0.1` -> `Nmap scan report for localhost (127.0.0.1)` (`1 host up`) |
| `wget` | Downloads files over HTTP/HTTPS/FTP (`-O` output path, `-q` quiet, `-c` resume, `-r` recursive). | `wget -qO- https://example.com \| grep -o "<title>.*</title>"` -> `<title>Example Domain</title>` |

## Processes

| Command | What it does | Example you actually ran |
|---|---|---|
| `htop` | Interactive process viewer and system monitor (`F3` search, `F5` tree view, `F9` send signal). | `htop --version` -> `htop 3.3.0` |
| `kill` | Sends signals to processes by PID (`SIGTERM` by default, `-9` / `-SIGKILL` to force stop, `-l` lists signals). | `sleep 30 & pid=$!; kill $pid` -> terminated `sleep` (`killed 5737`) |
| `lsof` | Lists open files, sockets, and pipes held by processes (`-i` network sockets, `-p` by PID, `-u` by user). | `lsof -p $$ \| head -n 2` -> listed `bash` open file descriptors |
| `strace` | Traces system calls and signals made by a program (`-c` summary, `-o` save to file, `-p` attach to PID). | `strace -c true` -> printed syscall summary (`29` calls total) |
| `su` | Switches to another user account or `root` (`-` starts a full login shell, `-c` runs one command). | `su --version` -> `su from util-linux 2.41.3` |
| `sudo` | Runs a command with elevated privileges (`-l` lists allowed commands, `-k` clears cached credentials). | `sudo -V \| head -n 1` -> `sudo-rs 0.2.13-0ubuntu1.3` |
| `uname` | Prints kernel and system architecture details (`-a` all info, `-s` kernel name, `-r` kernel release). | `uname -sr` -> `Linux 6.18.58.1-microsoft-standard-WSL2` |
| `watch` | Re-runs a command on a fixed interval to monitor changes live (`-n` seconds, `-d` highlight diffs). | `watch --version` -> `watch from procps-ng 4.0.4` |
| `which` | Locates executables in `PATH` (`-a` prints all matches; Debian/Ubuntu `which` supports `-a` and `-s`). | `which ls` -> `/usr/bin/ls` |

## Credits

Command notes and original references come from [opencodeiiita/Learn_To_Hack](https://github.com/opencodeiiita/Learn_To_Hack) (`LINUX_FUNDAMENTALS/Commonly_used_commands/`).
