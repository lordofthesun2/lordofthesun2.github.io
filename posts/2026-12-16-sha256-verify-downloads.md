---
layout: post
title: "Verify File Integrity with sha256sum in Seconds"
date: 2026-12-16 15:27:22 +0000
categories: [cybersecurity, kali-linux]
tags: [kalilinux, linux, infosec, cybersecurity]
description: "Create and validate SHA-256 checksums on Linux to verify downloaded files have not been tampered with."
---

Create and validate SHA-256 checksums on Linux to verify downloaded files have not been tampered with.

## Commands Demonstrated

### 1. Compute SHA-256 hash

```bash
sha256sum tool.sh
```

### 2. Verify against checksum file

```bash
sha256sum -c SHA256SUMS
```

## When to Use This on Kali Linux

Run these commands in a local test environment or authorized audit session to inspect system state quickly without installing extra dependencies.

## Watch the Quick Terminal Demo

Watch the live terminal walkthrough on YouTube at [@RavindraDagale](https://www.youtube.com/@RavindraDagale).
