# Editing this Wiki

These pages live in their **own git repository** — the GitHub wiki at
`https://github.com/EverNife/EveryLibs.wiki.git` — cloned into `wiki/` inside the main project. The
main repo **ignores** `wiki/` (via `/wiki/` in `.gitignore`), so the two are versioned completely
separately: editing here never touches the main project's history.

## First-time setup

A fresh clone of the main project does **not** include the wiki. Clone it once:

```bash
# from the main EveryLibs checkout:
git clone https://github.com/EverNife/EveryLibs.wiki.git wiki
```

## Edit → commit → push

Everything happens **inside `wiki/`**, which is its own repo with its own remote:

```bash
cd wiki

# ...add or edit pages (e.g. New-Page.md)...

git add New-Page.md _Sidebar.md     # add the page AND link it in the sidebar
git commit -m "Wiki: add New-Page"
git push                            # -> the wiki remote, NOT the main project
```

When you add a page, two things travel together:

1. **The file**, named to match its title — GitHub maps spaces in the title to hyphens in the
   filename (`Editing this Wiki` → `Editing-this-Wiki.md`).
2. **A sidebar entry** in `_Sidebar.md` — navigation is manual; there is no auto-generated tree.

> 💡 **Tip** — wiki-internal links use `[[Page Title]]` (or `[[Custom text|Page-Title]]`). The title
> must match the page filename (hyphenation handled by GitHub).

> 📌 **Note** — keep it clear and direct, English only (matching the codebase). Document the main
> things, not everything.
