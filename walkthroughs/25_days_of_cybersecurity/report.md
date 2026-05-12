# Day 1

## Topic
Web Cookies & Authentication Bypass

## What I Learned
- How websites use cookies for authentication
- How to inspect cookies using browser Developer Tools
- How hexadecimal encoding works
- How JSON data can be stored inside cookies
- Why insecure client-side authentication is dangerous

## Walkthrough Summary
1. Registered and logged into the web application
2. Inspected browser cookies in Developer Tools
3. Found an `auth` cookie encoded in hexadecimal
4. Decoded the cookie and discovered JSON data
5. Modified the username value from user1 to santa
6. Re-encoded the modified JSON into hexadecimal
7. Replaced the browser cookie with the new value
8. Refreshed the page and gained Santa/admin access
9. Reactivated the assembly line and captured the flag
