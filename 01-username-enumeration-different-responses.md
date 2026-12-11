# Lab: Username Enumeration via Different Responses

**Category:** Authentication
**Date:** 2026-12-11

## Vulnerability
The login page gave a different response for a valid username
("Incorrect password") than for an invalid one, letting usernames be
guessed without knowing any password.

## Steps
1. Sent login requests to Intruder with the usernames wordlist.
2. Found `adserver` returned "Incorrect password" (valid username).
3. Ran Intruder again with `adserver` fixed and the passwords wordlist.
4. One password returned a 302 redirect (success) instead of 200.
5. Logged in with `adserver` + that password. Lab solved.

## Fix
Return the same error message and status code for every failed login,
right or wrong username or password.