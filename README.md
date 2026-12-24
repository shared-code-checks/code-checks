# Code checks

One list of ready-made code checks, run by [lefthook](https://github.com/evilmartians/lefthook) in every repo that points here.

| Command | What it does |
| --- | --- |
| `git push` | Runs the checks on what you changed. Every fault of every check comes in one list. |
| `lefthook run check` | The same list before you commit. |
| `lefthook run fix` | The tools' own safe fixers, then the list again. Look at `git diff` after it. |
| `lefthook run audit` | A report on the whole codebase. Blocks nothing. |

- **New pages:** a push that adds a web page needs a `TEMPLATE.md` in the repo that links the template the site is built from (lines: Template, Source, Commit, Components). Editing a page does not.
- **Colours:** a new colour typed into a Tailwind class (`bg-[#1a2b3c]`) is refused. Give it a name in the site's own token file (the CSS file with the custom properties; on Tailwind 3 also a line in `tailwind.config`) and use `bg-<name>`. Colours that were there before, and sizes such as `w-[13px]`, pass.
- **Browser pop-ups:** `alert`, `confirm` and `prompt` are refused; use a dialog or toast from the page's own components.
- **Swallowed errors:** an empty `catch {}` or `except: pass` is refused. Log the error, or say in a comment inside the block why it does no harm (Python: name the exact error, such as `except FileNotFoundError: pass`).
- **Text for coding agents:** a rules file (`AGENTS.md`, `CLAUDE.md` and the like) or a `SKILL.md` over the size in [`agent-limits.json`](agent-limits.json) is refused, because an agent cuts the rest without a word.
- **Not finished yet:** push a branch named `wip/...` or `draft/...`. Only the secrets scan runs.
- **Emergency:** `LEFTHOOK_EXCLUDE=rot git push`. In PowerShell: `$env:LEFTHOOK_EXCLUDE='rot'; git push; Remove-Item Env:LEFTHOOK_EXCLUDE`. The secrets scan still runs. Run `lefthook run audit` afterwards and repair what was skipped.
- **You need once:** `winget install Betterleaks.Betterleaks Google.OSVScanner astral-sh.uv lycheeverse.lychee` (macOS: `brew install betterleaks osv-scanner uv lychee`). Node brings the rest.

## Join a repo

`lefthook.yml` in the repo, above its own jobs:

```yaml
remotes:
  - git_url: https://github.com/shared-code-checks/code-checks
    ref: v1
    refetch_frequency: 24h

pre-push:
  jobs:
    - name: shared-checks
      run: ls "$(git rev-parse --git-path info/lefthook-remotes)"/code-checks-*/lefthook.yml >/dev/null || { echo "Cannot read the shared code checks. Check the network, then run lefthook install"; exit 1; }
```

- `package.json`: `"prepare": "lefthook install || exit 0"`, a `typecheck` script, and `lefthook` in `devDependencies`, so a contributor gets the checks with the normal install.
- `|| exit 0` keeps an install alive where hooks make no sense: without dev packages, or in a Docker stage without git. A real failure is still printed, and `lefthook check-install` tells whether the hooks are in place. If the shared list could not be fetched, the push hook is there anyway and its `shared-checks` job refuses the push until `lefthook install` has fetched it.
- `typecheck` runs only when the repo has a `package.json` in its root.
- A job in the repo with the same name as a shared one (`typecheck`, `betterleaks`) is replaced by the shared one, so nothing runs twice. Remove the repo's own knip, jscpd and dependency-cruiser jobs.
- `ref: v1` is the branch that holds the newest release, so a repair reaches every repo within a day (`refetch_frequency`) and no repo stays behind. Without a network the last copy runs. Every release also has a tag that can never be moved or deleted: a repo that must not change by itself names the tag instead.
- A [Hugo](https://gohugo.io) site leaves `.md` out of its links: put `fallback_extensions = ["md"]` in a `lychee.toml` in the root, which the link check reads by itself. Link pages as files (`page.md`, not `../page/`), which the theme or Hugo turns into the site address.
- An exception sits next to the code with its reason: `// fallow-ignore-next-line <rule>`, `// oxlint-disable-next-line <rule>`, or an entry with an end date in `osv-scanner.toml` beside the lockfile.
