<p align="center">
  <img src="assets/banner.svg" width="100%" alt="Prism Git Panic — local Git recovery">
</p>

<h1 align="center">Prism Git Panic</h1>

<p align="center">
  <strong>Read-only-first Rust CLI to search your local Git reflog and preview a recovery branch before creating it.</strong><br>
  Part of <a href="https://github.com/clearcut-labs">Clearcut Labs</a>
</p>

<p align="center">
  <a href="#quick-start"><img src="https://img.shields.io/badge/Built_With-Rust-ea580c?style=flat-square&logo=rust" alt="Rust"></a>
  <a href="#safety-contract"><img src="https://img.shields.io/badge/Default-Read_Only-10b981?style=flat-square" alt="Read-Only Default"></a>
  <a href="docs/guide.md"><img src="https://img.shields.io/badge/Docs-User_Guide-0284c7?style=flat-square" alt="User Guide"></a>
</p>

<p align="center">
  <a href="#quick-start">Quickstart</a> •
  <a href="#safety-contract">Safety Contract</a> •
  <a href="#workflow">Workflow</a> •
  <a href="docs/guide.md">User Guide</a> •
  <a href="CONTRIBUTING.md">Contribute</a>
</p>

---

## Safety Contract

After a reset or rebase, a commit may vanish from your current branch while still living in your local `HEAD` reflog. `git-panic` keeps inspection strictly read-only until you explicitly pass `--create`.

| Action | Effect |
| --- | --- |
| **Open the timeline** | Read-only. Reads the local `HEAD` reflog. |
| **Search reflog messages** | Read-only. No repository changes. |
| **Preview recovery** | Validates the commit SHA and proposed branch name without writing. |
| **Recover with `--create`** | Creates one new branch reference. Does **not** check out or alter the working tree. |

---

## Quick Start

```bash
git clone https://github.com/clearcut-labs/prism-git-panic.git
cd prism-git-panic
cargo build --release
```

Inspect recent reflog entries safely:

```bash
cargo run -- --help
```

> Want to practice safely first? Try the [disposable practice exercise](docs/guide.md#practice-without-risking-your-project).

---

## Workflow

<details open>
  <summary><strong>Recovery Flow (Mermaid diagram)</strong></summary>

```mermaid
flowchart LR
  Reflog["Local HEAD Reflog"] --> Search["Search & Inspect SHA (Read-Only)"]
  Search --> Preview["Preview Unused Branch Name (Dry Run)"]
  Preview -->|"Explicit --create"| Branch["Create Recovery Branch (Working Tree Untouched)"]
```

</details>

<details>
  <summary><strong>Commands, Installation & Limitations</strong></summary>

  - **Reflog scope:** Reflogs are local to your machine and may expire; another clone will not have the same entries.
  - **Branch names:** The recovery branch name must be unused. Previewing does not reserve the name.
  - See [docs/guide.md](docs/guide.md) for full command flags and examples.

</details>

---

<p align="center">
  <sub>Maintained by <a href="https://github.com/clearcut-labs">Clearcut Labs</a> · <a href="https://github.com/clearcut-labs/Prism-Ai">Prism AI</a> · <a href="https://github.com/clearcut-labs/prism-docs">Docs Hub</a></sub>
</p>
