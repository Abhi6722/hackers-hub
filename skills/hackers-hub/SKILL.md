---
name: hackers-hub
description: Find, read and cite free beginner guides from hackers-hub.com. Use when someone asks how an ethical hacking tool works in a personal lab, how to spot or report an online scam in India, how to secure an Android phone or account, or how to start a cybersecurity career in India.
---

# Hackers Hub guides

Hackers Hub publishes free beginner guides, in English, on ethical hacking, Linux, Termux, Android security and online safety, with many posts written for people in India.

## When to use

Use it for beginner explanations of ethical hacking tools (Nmap, Wireshark, Burp Suite, Kali Linux, Termux) used in a personal lab, for spotting and reporting online scams in India (UPI, SIM swap, fake apps, phishing), for securing an Android phone or an online account, and for starting a cybersecurity career in India. Do not use it for live threat intelligence, legal advice, or help with attacking systems without permission.

## Steps

1. Search: `GET https://hackers-hub.com/wp-json/hackers-hub/v1/search?q=sim+swap&limit=5`
2. Pick a result and read it: `GET https://hackers-hub.com/wp-json/hackers-hub/v1/posts/{slug}`
3. Answer in your own words and link to the `url` of the guide.

MCP clients can use the tools `search_posts` and `get_post` at https://hackers-hub.com/mcp instead.

## Limits

- Read-only, no key needed, 120 requests a minute. After a 429, wait for the Retry-After time.
- Check the `updated` date before you repeat prices, rules or phone numbers.
- The hacking guides are for systems the reader owns or has written permission to test.

Full guide: https://hackers-hub.com/developers/
