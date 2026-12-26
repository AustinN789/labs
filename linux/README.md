# Linux Lab 1: Users, Permissions and Services

## Problem
Learn basic Linux administration by running and troubleshooting a web server.

## Architecture
Windows laptop -> WSL -> Ubuntu -> nginx (port 80)

## Decisions
- **WSL instead of VirtualBox:** it is quick to install, lightweight, and does not affect my Windows setup.
- **chmod 640 instead of 644:** the last digit controls access for other users. With 640, the owner can read and write, the group can read, and others have no access. With 644, others can also read the file.

## What AI helped with
Claude explained the concepts, drafted this template, and translated my answers from Vietnamese. I ran every command myself.

## What I learned
- **404 vs connection refused:** a 404 means the server is running but the page does not exist. Connection refused means nothing is listening on that port, for example because nginx is stopped.
- **A mistake I made:** I created my `lab1` folder inside the Windows `system32` folder because I did not check where I was. I removed it, went back to my home folder with `cd ~`, and created it again. Now I run `pwd` before I create or delete files.
