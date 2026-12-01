# texts

Mac-side tools for **Texts**, the reading library on the NAS (super-good,
share `/volume1/Texts`). The libraries live on the NAS and are served by a
`calibre-server` container at `http://super-good:8081` (Books and Scripts).
The Mac keeps one small local Calibre library, the **Inbox**, as a
pass-through for new purchases: Calibre's ACSM Input and DeDRM plugins only
run when a book is added to a local library.

The full step-by-step guide (buying on Kobo through to reading on each
device) is in Notion: **"Guide: adding a new book to Texts"**.

## Commands

| Command | What it does |
|---|---|
| `texts-ingest <files>` | Adds files (Kobo `.acsm` tickets, EPUB, PDF, CBZ...) to the Inbox and checks for leftover DRM. Renames each used `.acsm` to `*.ingested.acsm`. |
| `texts-push [--scripts] [--dry-run]` | Sends every Inbox book to the NAS (Books by default), checks it arrived, removes it from the Inbox. Skips titles already on the NAS. |
| `cdb-nas <Books\|Scripts> <calibredb command>` | Any `calibredb` command against a NAS library, e.g. `cdb-nas Books search 'tag:japanese'`. |

The Calibre app must be **closed** while `texts-ingest` or `texts-push`
runs (they write to the Inbox library).

## Settings

`config` holds the server URL, user name, Keychain item name, library ids
and the Inbox path. No secrets.

## Switch on (per machine)

```bash
# 1. Commands on PATH
for c in cdb-nas texts-ingest texts-push; do
  ln -sf ~/dotfiles/modules/texts/$c ~/.local/bin/$c
done

# 2. The calibre-server password, once (prompts, hidden):
security add-generic-password -a zzzbra -s calibre-nas -w

# 3. The Inbox library: create it, then in Calibre choose it as the library
#    (Calibre: library button > Switch/create library > ~/Calibre Inbox).
/Applications/calibre.app/Contents/MacOS/calibredb --library-path ~/"Calibre Inbox" list
```

Kobo purchases also need, in Calibre, the plugins **ACSM Input** (with its
Adobe authorisation, from its own backup zip) and **DeDRM** (noDRM fork).

## Switch off

```bash
rm ~/.local/bin/{cdb-nas,texts-ingest,texts-push}
security delete-generic-password -a zzzbra -s calibre-nas
```

Then delete this folder. The Inbox library (`~/Calibre Inbox`) is plain data;
remove it by hand if no longer wanted.
