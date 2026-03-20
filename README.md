# kiro-account-switcher

Hot-swap between Kiro CLI accounts by managing the `~/.local/share/kiro-cli/data.sqlite3` symlink.

## How it works

Kiro CLI stores its session in `data.sqlite3`. This script renames that file to an account-specific name (e.g. `prod.sqlite3`) and replaces it with a symlink. Switching accounts is just pointing the symlink at a different file.

## Usage

```bash
python3 kiro_account_switcher.py
```

**No arguments** — Lists available account databases and lets you pick one to switch to. If `data.sqlite3` is a regular file (first run), you'll be prompted to name it.

**`--new`** — Removes the `data.sqlite3` symlink so you can run `kiro login` to set up a new account.

**`-h` / `--help`** — Prints help.

## Running tests

```bash
python3 -m pytest test_kiro_account_switcher.py -v
```
