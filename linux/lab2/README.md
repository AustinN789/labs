# Linux Lab 2: Troubleshooting a Failed nginx Service

## Problem
nginx would not start after a configuration change, and the website was down. I created this fault on purpose to practise troubleshooting.

## Architecture
Windows laptop -> WSL -> Ubuntu -> systemd -> nginx (port 80)

## Investigation
1. `curl localhost` could not connect to port 80.
2. `journalctl -u nginx -n 10` showed an `[emerg]` line: unknown directive "abc".
3. `nginx -t` gave the exact location: `/etc/nginx/conf.d/bad.conf`, line 1.

## Fix
I removed the bad file, ran `nginx -t` again, started nginx, and confirmed the site with `curl`.

## Decisions
- Read the log before restarting again. The restart message only said that it failed, not why.
- Test the configuration before starting the service.

## Also practised
- **Health check:** `df -h` for disk space and `free -h` for memory.
- **Log search:** `grep 404 access.log` to find requests for missing pages.
- **SSH:** connected to my own machine as a limited user. That user could not read my private file or use `sudo`, which shows least privilege.

## What AI helped with
Claude designed the exercise. I ran every command myself.

## What I learned
- `nginx -t` shows the file and line of an error without stopping a running site, so I should run it before every restart.
- Restarting does not fix a configuration error, because the bad file is still there.
- Before a risky command, I check which user and machine I am on with `whoami` and `hostname`.
