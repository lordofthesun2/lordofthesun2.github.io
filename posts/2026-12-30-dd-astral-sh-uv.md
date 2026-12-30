---
title: "uv: The 100x Faster Python Package Manager Written in Rust"
date: 2026-12-30
category: "AI & DEV WORKFLOWS"
slug: "dd-astral-sh-uv"
image: "/assets/thumbnails/2026-12-30-dd-astral-sh-uv.png"
---

![uv: The 100x Faster Python Package Manager Written in Rust](/assets/thumbnails/2026-12-30-dd-astral-sh-uv.png)

Deep dive into uv, the extremely fast Python package and project manager written in Rust by Astral (creators of Ruff). We explore the monorepo architecture, PubGrub-based resolver, custom memory allocators, Windows trampolines, global cache deduplication, and how uv replaces pip, poetry, pipx, pyenv, and virtualenv in a single binary.

Source: https://github.com/astral-sh/uv

Chapters:
00:00 Cold Open: The 100x Speed

## Video Chapters


## Key Commands & Snippets

```bash
grep -c 'uv-' Cargo.toml | head -1
cargo tree -p uv-types --depth 1
grep -r 'pubgrub' crates/uv-resolver/src/ | head -3
grep -r 'evaluate_marker' crates/uv-pep508/src/ | head -2
ls -la ~/.cache/uv/wheels-v8/ | head -5
```

## Step-by-Step Breakdown

### 100+ internal crates

uv's Cargo.toml declares 100+ workspace members under crates/. Each crate — uv-resolver, uv-installer, uv-cache, uv-auth, uv-git, uv-virtualenv — has a single responsibility. The root uv crate re-exports them all. Internal crates use version 0.0.110 with frequent breaking changes, while the public uv crate pins 0.14.0. This lets Astral iterate fast internally while keeping a stable CLI.

### Acyclic crate graph via uv-types

The crate graph is acyclic by design. uv-types defines shared traits to break cycles — uv-resolver depends on uv-types, uv-installer depends on uv-types, but neither depends on each other. Cargo features gate optional dependencies: 'performance' enables the custom allocator, 'self-update' enables axoupdater, 'native-auth' enables keyring. This keeps the binary lean for package managers.

### PubGrub-powered universal resolution

uv-resolver wraps astral-pubgrub, a Rust port of PubGrub. The resolver takes requirements, queries uv-client for package metadata, and returns a Resolution. It supports universal resolution — solving for all platforms at once — and alternative strategies like 'fewest-dependencies' or 'lowest-versions'. The resolver caches results in uv-once-map to avoid re-solving the same subproblems.

### Markers, Git, URLs unified

Resolution metadata includes marker evaluation via uv-pep508. The resolver evaluates environment markers (platform, pythonversion, extra) against the target environment. It also handles Git dependencies via uv-git, URL dependencies via uv-client, and local path dependencies. All sources normalize to uv-distribution-types::Distributable for unified handling.

### Hardlink deduplication + physical space accounting

uv-cache stores wheels, source distributions, Git repos, and index responses in versioned buckets under /.cache/uv. The key insight: when installing, uv hardlinks (or reflinks on APFS/btrfs/xfs) from the cache into the venv. No copy. The cache tracks physical space via FIEMAP on Linux and getattrlist on macOS, counting only exclusively-owned bytes. Cross-device falls back to copy.

### Atomic writes, content-addressed archives

The cache uses atomic writes via tempfile + renamewithretry (with Windows antivirus backoff). Archive buckets store unzipped wheels content-addressed by SHA-256. Other buckets symlink (Unix) or write link files (Windows) to the archive. Pruning removes unreferenced archives and metadata. The CACHEDIR.TAG tells backup tools to skip it.

### Pure-Rust venv with 8 shell activations

uv-virtualenv creates venvs without calling Python. It writes pyvenv.cfg, copies the interpreter binary, generates activation scripts for bash/zsh/fish/powershell/cmd/nushell, and sets up the site-packages directory. The crate embeds activation script templates and populates placeholders like VENVPROMPT, VENVBINNAME. Relocatable venvs use a .venv redirect file (PEP 832).

### Parallel hardlink install + Windows trampolines

The installer (uv-installer) uses the venv's site-packages directly. It reads the wheel's RECORD file, computes target paths, and hardlinks each file from the cache archive. For scripts, it generates entry point wrappers. On Windows, it uses uv-trampoline-builder to create .exe trampolines. The whole install is parallelized via rayon with a configurable concurrency limit.

### Discovery + managed CPython/PyPy installs

uv-python-discovery finds interpreters via PATH, pyenv, asdf, Homebrew, Windows registry, and the Microsoft Store. uv-python-managed downloads python-build-standalone binaries, verifies SHA-256, extracts with async-zip, patches rpaths on Linux, and registers them in the Windows PEP 514 registry. The cache key includes the exact version and platform tag.

### ~/.local/share/uv/python/ + PATH symlinks

Managed Pythons live in /.local/share/uv/python/ (or UVPYTHONINSTALLDIR). Each install gets a symlink in /.local/share/uv/python/bin/ for PATH integration. uv python pin writes .python-version. The discovery prefers managed system PATH, with UVPYTHONPREFERENCE to override. Freethreaded and debug builds are supported via variant tags.

### 10KB .exe trampolines via PE resources

Windows can't run .py files directly. uv-trampoline builds tiny 10KB .exe files that embed a zip with main.py. When executed, the trampoline finds python.exe (via registry or PATH), then invokes python.exe thetrampoline.exe. It uses PE resources to store the python path and script kind. No C runtime, panic=abort, and ufmt for tiny diagnostics — 7x smaller than distlib's trampoline.

### Cross-compiled with cargo-xwin, Nano Server compatible

The trampoline builder cross-compiles from Linux/macOS using cargo-xwin with pinned Windows SDK/CRT. It produces three architectures: i686, x8664, aarch64. The Dockerfile uses Ubuntu snapshots for reproducibility. On Nano Server (no BeginUpdateResourceW), uv uses editpe to inject resources directly. The trampoline handles both console and GUI subsystems.

### uv.lock + pylock.toml + Cargo-style workspaces

uv-lock parses and writes uv.lock (custom format) and pylock.toml (PEP 665). The lockfile stores package metadata, content hashes, and resolution markers. uv-workspace supports Cargo-style workspaces with [tool.uv.workspace] members, optional dependencies, and dependency groups. uv-project-edit modifies pyproject.toml preserving formatting via tomledit. The lockfile is the single source of truth for reproducible installs.

### Virtual workspaces, cross-platform locks, export

Workspaces can be virtual (no root package) or explicit. Members inherit the root's resolution but can have their own dependencies. uv sync --workspace installs all members. The lockfile supports cross-platform resolution: resolve once on macOS, install on Linux. Dependency groups (dev, test, docs) map to optional-dependencies. uv export emits requirements.txt, pip-compile style, with hashes and annotations.

### Netrc, keyring, cloud signed URLs, HF_TOKEN

uv-auth handles credentials from URL, netrc, keyring (native via uv-keyring), and the TOML store. The AuthMiddleware intercepts HTTP requests, checks cache, then falls back to netrc/keyring on 401/403. It supports S3, GCS, Azure endpoints via reqsign for signed URLs. Hugging Face tokens flow via HFTOKEN env var. The native-auth preview feature uses OS keychain (macOS Keychain, Windows Credential Manager, DBus Secret Service).

### URL trie cache + realm/subdomain fallback

The credential cache uses a URL trie for prefix matching within the same realm (scheme+host+port). Realm equality ignores default ports (443 for https). Subdomain fallback lets api.example.com inherit credentials from example.com. The text store at /.local/share/uv/credentials/credentials.toml uses file locking. The Bazel credential helper protocol is implemented for external tool integration.

### PEP 517 backend + isolated build frontend

uv-build-backend implements PEP 517 hooks: buildsdist, buildwheel, buildeditable, preparemetadataforbuildwheel. It uses uv-build-frontend to isolate builds in temporary venvs. The backend reads pyproject.toml via uv-toml, validates with uv-options-metadata, and invokes the builder (hatchling, setuptools, flit, maturin, meson-python). uv-build-frontend streams build logs and enforces build isolation.

### Trusted publishing, editable installs, glob filters

uv can publish to PyPI via uv-publish, with trusted publishing (OIDC) via uv-sigstore. The build backend supports dynamic metadata (hatchling), editable installs (PEP 660), and source distributions. uv-distribution-filename parses wheel/sdist filenames into structured metadata (name, version, platform tags). The globfilter crate (PEP 639) handles include/exclude patterns for sdist packaging.

### jemalloc/mimalloc + rayon + async HTTP pooling

uv-performance-memory-allocator selects jemalloc (tikv-jemallocator) on Linux/macOS x8664/aarch64/powerpc64, and mimalloc on Windows. The allocator is enabled via the 'performance' feature (default). Rayon thread pool size is configurable via UVCONCURRENTINSTALLS. Async HTTP uses reqwest with connection pooling. The resolver batches requests, and the installer parallelizes hardlinks across packages.

### PGO trained on pandas/flask/sentry + ThinLTO

Profile-guided optimization (PGO) trains on real ecosystem projects (pandas, flask, httpx, sentry, etc.) via scripts/builduvpgo.py. The instrumented build runs pip compile, lock, sync, install workloads, merges profiles with llvm-profdata, then rebuilds with -Cprofile-use. ThinLTO speeds up instrumentation. The release profile uses fat LTO, strip, panic=abort, and codegen-units=1 for minimal binary size and maximum speed.

### One binary to rule them all

uv proves Rust can replace the entire Python toolchain. The monorepo's crate boundaries enforce clean architecture. PubGrub gives correct, fast resolution. Hardlink deduplication makes installs nearly free. Pure-Rust venvs eliminate shell-out overhead. Windows trampolines solve the .exe problem elegantly. PGO and custom allocators squeeze every cycle. One binary: pip, poetry, pipx, pyenv, twine, virtualenv — replaced.

## Recommended Tools & Labs

- [Cloud VPS Hosting (Replace with your DigitalOcean / Hostinger / Hetzner link)](https://lordofthesun2.github.io/tools#cloud-vps) — Spin up a Linux lab VPS for testing
- [AI Coding & Workflow Stack (Replace with your affiliate link)](https://lordofthesun2.github.io/tools#ai-stack) — Tools featured in this workflow
- [Privacy & Lab VPN (Replace with your Proton VPN / NordVPN affiliate link)](https://lordofthesun2.github.io/tools#vpn) — Protect lab traffic and remote SSH sessions

*Disclosure: Some links below are affiliate links. If you sign up through them, this channel earns a small commission at no extra cost to you.*