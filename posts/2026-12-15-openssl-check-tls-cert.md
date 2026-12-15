---
layout: post
title: "Inspect Any Website TLS Certificate in 3 Seconds"
date: 2026-12-15 16:19:15 +0000
categories: [cybersecurity, kali-linux]
tags: [kalilinux, openssl, cybersecurity, infosec]
description: "Use openssl s_client and x509 on Linux to audit TLS certificate issuer and expiration dates directly from the CLI."
---

Use openssl s_client and x509 on Linux to audit TLS certificate issuer and expiration dates directly from the CLI.

## Commands Demonstrated

### 1. Fetch TLS cert dates & issuer

```bash
echo | openssl s_client -servername example.com -connect example.com:443 2>/dev/null | openssl x509 -noout -issuer -dates
```

## When to Use This on Kali Linux

Run these commands in a local test environment or authorized audit session to inspect system state quickly without installing extra dependencies.

## Watch the Quick Terminal Demo

Watch the live terminal walkthrough on YouTube at [@RavindraDagale](https://www.youtube.com/@RavindraDagale).
