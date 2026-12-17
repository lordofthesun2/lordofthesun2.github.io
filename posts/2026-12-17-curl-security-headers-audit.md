---
layout: post
title: "Check Missing HTTP Security Headers with curl"
date: 2026-12-17 15:26:26 +0000
categories: [cybersecurity, kali-linux]
tags: [kalilinux, curl, websecurity, cybersecurity]
description: "Inspect HTTP response headers with curl and grep to audit HSTS, CSP, and security headers quickly."
---

Inspect HTTP response headers with curl and grep to audit HSTS, CSP, and security headers quickly.

## Commands Demonstrated

### 1. Fetch & filter security headers

```bash
curl -sIL https://example.com | grep -iE '^(HTTP/|strict-transport|content-security|x-frame|server:)'
```

## When to Use This on Kali Linux

Run these commands in a local test environment or authorized audit session to inspect system state quickly without installing extra dependencies.

## Watch the Quick Terminal Demo

Watch the live terminal walkthrough on YouTube at [@RavindraDagale](https://www.youtube.com/@RavindraDagale).
