# Trunkbase 0.4.0

Trunkbase turns your documents into a clean, private, searchable knowledge base
that lives entirely on your own machine.

**[⬇ Download for Windows (64-bit)](https://github.com/Ginamus/Trunkbase-releases/releases/latest/download/Trunkbase-Setup-x64.exe)**

- **File:** `Trunkbase-Setup-x64.exe` (~720 MB) — this release also attaches the
  same file under the version-stamped name `Trunkbase_0.4.0_x64-setup.exe`; both
  are identical bytes and share the one SHA-256 below.
- **SHA-256 (both assets):** `1e94ed6a379ab1c95735f60e1269e2dcc01827b3338f8a4b642449c1bdcb1039`
- **Platform:** Windows 10 / 11, 64-bit
- New here? Read the **[install guide](INSTALL.md)** (it covers the SmartScreen
  prompt you'll see, and why).

---

## New in 0.4.0

- **Write and edit your notes — this is the big one.** Notes are no longer
  read-only. Click **Edit** to open a visual editor that looks like the finished
  page, with a formatting toolbar for bold, italic, headings, lists, task items,
  quotes, code blocks, links and tables. Prefer raw Markdown? Switch to
  **Source** view with one click. Your notes stay plain Markdown files on disk.
- **Version history for every note.** Each save keeps a version you can open
  from the **History** panel, preview, compare side by side with the current
  text, and restore. If a note is changed by another app, Trunkbase notices and
  labels it "Edited outside Trunkbase".
- **A nicer reading view.** Notes now render with proper typography, show the
  images extracted from your documents, and turn `[[wikilinks]]` into clickable
  links between notes.
- **Connect more AI apps, not just Claude.** The Connectors panel now has
  ready-made setups for Codex, Cursor, VS Code, Gemini CLI, Antigravity,
  Windsurf and LM Studio, alongside Claude Desktop and Claude Code, plus a
  universal option for any other app that speaks MCP. Where Trunkbase edits an
  app's settings file for you, it shows exactly what will change, asks first,
  and keeps a backup.
- **Up to date with the latest AI-connection standard.** Trunkbase supports the
  newest version of the Model Context Protocol while staying compatible with
  apps that use the older one.
- **Security hardening.** The app now runs under a strict content security
  policy, a link inside a note can no longer navigate the app window, and the
  way Trunkbase writes other apps' settings files has been tightened
  throughout. Several third-party components were also updated to patched
  versions.

---

## What Trunkbase does

- **Decompose almost any document into clean Markdown.** Drop in a PDF, Word
  (`.docx`), PowerPoint (`.pptx`), Excel (`.xlsx`), a web page (HTML), or an
  image, and Trunkbase extracts the content into a tidy Markdown note plus
  structured metadata — no more hunting through original files.
- **Your vault, your files.** Everything is written to a plain folder you choose,
  as portable Markdown you can open in any editor. The filesystem is the source
  of truth; the app never locks your notes away in a database.
- **Hybrid search that understands meaning.** Find anything by keyword *and* by
  meaning at once, with results that jump you straight to the right section of a
  note.
- **A knowledge graph of your notes.** Trunkbase automatically links related
  notes — citations, shared tags, similar content — and shows the web of
  connections, including an interactive 3D view on the dashboard.
- **Watched folders.** Point Trunkbase at a folder (say, your Downloads), and new
  files that land there are decomposed into your vault automatically.
- **Multiple output formats per document.** Every note is always saved as
  Markdown, and you can optionally also produce HTML, JSON, YAML, or DocTags
  versions of the same document — one record, many formats, side by side.
- **A dashboard home.** See your vault at a glance — counts, recent notes, quick
  actions, and "similar notes" jump-offs.
- **Connect your AI tools (optional).** Trunkbase can expose a local connection
  so AI assistants can search, read, and — with explicit consent — write to
  your vault, all on your machine.

---

## Privacy

Everything stays on your computer by default. **No accounts and no cloud** for
your content — your documents, notes, and searches never leave your machine. Any
feature that would use an outside service (optional AI, optional anonymous usage
stats) is opt-in and clearly marked before anything is sent.

---

## Known limitations

- **Unsigned direct-download installer.** Windows SmartScreen will warn about an
  "unknown publisher" for the `.exe` above — this is expected for an unsigned
  app. Use **More info → Run anyway**; the code-signed Microsoft Store build
  won't show this warning. (Details in [INSTALL.md](INSTALL.md).)
- **Remove a watch before deleting its folder.** If you delete the vault folder
  that a watched folder feeds into, Trunkbase currently can't watch that source
  again. To avoid this, stop the watch first (the dot next to the folder in the
  vault tree → **Remove**), then delete the folder. A fix is planned for 0.4.1.
- **Windows only for now.** macOS support is planned for a future release.

---

## Feedback

Hit a bug or have an idea? Please
[open an issue](https://github.com/Ginamus/Trunkbase-releases/issues) with a
short note on what you did and what happened. Thank you for using Trunkbase.
