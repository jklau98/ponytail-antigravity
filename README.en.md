# Ponytail for Antigravity

[简体中文](./README.md) | **English**

Make **Antigravity** code like a lazy yet reliable senior developer: **reuse instead of rewriting, prefer the standard library over new packages, and write only the minimum code that solves the problem**—without cutting security checks, error handling, or needed tests.

> Adapted for **Antigravity** from [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) (`v5.4.0`, MIT License): includes plugin card metadata, logo, and global always-on rules in `rules/AGENTS.md`. Just 13 static files (~53 KB) in total, with one-click toggle inside Antigravity.

---

## What You Get

1. **Always-on minimalist coding rules** (from `rules/AGENTS.md`)
   - Reads existing code and callers before editing, reuses what is already there, and avoids unrequested abstractions, wrappers, or boilerplate;
   - Ends every reply with 1–2 lines stating what was skipped or not checked, plus any risk you should know.
2. **7 on-demand slash commands** (type them directly in chat):

| Command | What it does | Example |
| :--- | :--- | :--- |
| `/ponytail` | Switch strictness for the current session: `lite` (gentle nudge) / `full` (default) / `ultra` (pushes back on unnecessary requirements first) | `/ponytail ultra` |
| `/ponytail-review` | Review your uncommitted diff or PR for bugs, security issues, performance bottlenecks, and bloat | `/ponytail-review` |
| `/ponytail-audit` | Run a full-repo quality audit and list findings ranked by severity | `/ponytail-audit` |
| `/ponytail-debt` | Scan `shortcut:` deferral comments and produce a technical debt ledger | `/ponytail-debt` |
| `/ponytail-gain` | Display the published benchmark scoreboard (display-only, edits nothing) | `/ponytail-gain` |
| `/ponytail-task-to-pr` | Take a ticket, issue, plain-text task, or open PR: implement on an isolated branch/worktree, open a PR, and run fresh review-agent rounds until clean (manual trigger only, never merges; requires signed-in `gh` CLI) | `/ponytail-task-to-pr #123` |
| `/ponytail-help` | Show the quick reference card for all commands and modes | `/ponytail-help` |

---

## Installation (Pick One, ~1 Minute)

### Option 1: Download & Extract Zip (Recommended, No Git Required)

1. Go to this repository's [Releases page](https://github.com/jklau98/ponytail-antigravity/releases) and download the latest `ponytail.zip`.
2. Open Antigravity's global plugins directory (create the `plugins` folder if it does not exist yet):
   - **Windows**: Paste this path into File Explorer's address bar and press Enter:
     ```text
     %USERPROFILE%\.gemini\config\plugins
     ```
   - **macOS / Linux**: `~/.gemini/config/plugins/`
3. Extract `ponytail.zip` into that `plugins` directory.

**Double-check the folder nesting after extraction (most common pitfall):**

```text
✅ Correct (plugin.json sits directly inside plugins\ponytail):
...\.gemini\config\plugins\ponytail\plugin.json

❌ Wrong (an extra nested ponytail folder; Antigravity won't detect it):
...\.gemini\config\plugins\ponytail\ponytail\plugin.json
```

---

### Option 2: One-Line Git Clone

- **Windows (PowerShell)**:
  ```powershell
  git clone https://github.com/jklau98/ponytail-antigravity.git "$env:USERPROFILE\.gemini\config\plugins\ponytail"
  ```
- **macOS / Linux (Terminal)**:
  ```bash
  git clone https://github.com/jklau98/ponytail-antigravity.git ~/.gemini/config/plugins/ponytail
  ```

---

### Option 3: Antigravity CLI (`agy`)

```bash
agy plugin install https://github.com/jklau98/ponytail-antigravity
```

> **Want it for a single project only?** Place the `ponytail` folder at `.agents/plugins/ponytail/` inside that repository instead.

---

## Verify & Toggle

1. Open Antigravity, click **Customizations** in the left sidebar → switch to **Installed**.
2. Seeing **Ponytail** enabled confirms installation (if it doesn't show up immediately, start a new conversation or restart Antigravity).
3. **One-click toggle**: Turning **Ponytail** off in **Installed** disables both the always-on rules and all 7 slash commands at once; turn it back on anytime.

---

## FAQ & Customization

**1. I only want the 7 `/ponytail-*` commands without the always-on rules on every turn. How?**
Delete `rules/AGENTS.md` inside the plugin directory. All 7 slash commands remain available on demand.

**2. Why does `/ponytail ultra` reset to default in a new conversation?**
Antigravity uses a different lifecycle hook format than Claude Code, so this plugin does not port upstream's persistent Hooks scripts. Mode switches apply to the current conversation only.

**3. How do I update?**
- Installed via `git clone`: run `git pull` inside the `ponytail` directory.
- Installed via zip: download the latest `ponytail.zip` and extract over the existing folder.

**4. How do I uninstall?**
Uninstall from **Customizations → Installed** in Antigravity, or simply delete the `plugins/ponytail` folder (no leftover config).

---

## License & Credits

- Original rules and all 7 core skills come from [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) (`v5.4.0`).
- Distributed under the same **MIT License** — see [LICENSE](LICENSE).
