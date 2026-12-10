# Simple Report: HTB Brutus (Linux Break-In)

**Date:** 10 December 2026 | **Type:** Practice investigation (Hack The Box) | **Tools:** Kali Linux, grep, 7z, Python

## What happened
A server was attacked over SSH. I was given two log files and had to work out what the attacker did.

## What I found
1. One computer, `65.2.161.68`, tried passwords 48 times.
2. It got into the **root** account (the most powerful one) at 06:31 and again at 06:32.
3. At 06:34 the attacker **created a new user** called `cyberjunkie` so they could get back in later.
4. At 06:35 that user was given administrator (sudo) rights.
5. At 06:37 the attacker logged in as `cyberjunkie` and **read the file with password hashes** (`/etc/shadow`).
6. At 06:39 they **downloaded a script** from GitHub that is used to make access permanent.

The whole thing took about 8 minutes.

## Why it worked
Root could log in over SSH with a password, and nothing blocked repeated wrong guesses.

## What to do
- Turn off root login over SSH and use keys instead.
- Block an IP after a few failed logins.
- Alert when a new user is created and when someone is added to sudo.
- Treat the server as compromised: rebuild it, delete `cyberjunkie`, and change every password stored on it.

Full details and screenshots: [README.md](README.md)
