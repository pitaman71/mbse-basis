# Guide for AI agents

mbse-basis states, once, what every mbse repository shares: qualities (QUA-), features (FEA-), capabilities (CAP-),
principles (PRI-) and vocabulary (VOC-), each with a permanent ID. It holds no library code, only the tools every repository runs from here
(`scripts/polyrepo.py`, `scripts/update_doc_links.py`, `scripts/update_item_titles.py`, `scripts/update_link_forms.py`, `scripts/update_doc_titles.py`; tests: `python3 -m unittest discover -s scripts`), standard
library only and kept small, and the templates a new repository starts from (`scripts/templates/repo/`, filled by
`polyrepo.py new`). Other repositories are its siblings, checked out beside it (`../mbse-schemas`, ...),
and cite its items by ID.

## Start here

Agents must read these documents before doing any work:

- [The mbse basis](docs/README.md)
- [Principles](docs/PRINCIPLES.md)
- [Features](docs/features/README.md)
- [Capabilities](docs/capabilities/README.md)

The first three are imported, so an agent starts with them in context:

@docs/README.md
@docs/PRINCIPLES.md
@docs/features/README.md

These may be read selectively, on demand: [Vocabulary](docs/VOCABULARY.md) and [Qualities](docs/QUALITIES.md).

## Invariants

- **Follow [The mbse basis](docs/README.md)**: the kinds of item and their relations, statuses, detail files and the
  rules for writing items are stated there once. This file restates none of them; a rule found here belongs there.
- Never write to `~/.claude/projects/*/memory/` or any hidden memory: what is worth keeping goes in the repository.
- Resolve a link written `mbse:<repo>/<path>`, as skills and source comments write a link into another mbse
  repository, to the first of these that exists: in a polyrepo checkout, `<repo root>/../<repo>/<path>`, where `<repo
  root>` is this repository's root; for a link into the installed package's own repository, `<path>` without its
  language directory (`python3/` or `typescript5/`), under the installed package's root (Python: the `site-packages`
  directory that holds `mbse/`; npm: the package's directory), where the package ships that file; otherwise
  `https://github.com/pitaman71/<repo>/blob/main/<path>`.
- When a pull request merges, the agent that opened it deletes its branch on the remote and locally, and removes the
  worktree or workspace that held it, without asking. The agent also removes any clone, link or scratch checkout that
  it made for the work, once that work is merged. A checkout with uncommitted changes is kept until its owner, or the
  user, says that the changes may be discarded.
- Each session, and each agent of a session that writes files, works in a workspace of its own: a directory holding a
  worktree of each repository it needs, its siblings included, each at the commit it needs. Never a symlink between
  worktrees, and never another session's or agent's checkout: a build, an install or a test writes into a sibling too.
  Agents that only read may share their session's workspace. A workspace is made with `--edit` for every sibling it
  holds (`polyrepo.py workspace <dir> --branch <name> --edit <sibling> ...`), so that each of its checkouts is on a
  branch: `polyrepo.py push` refuses, before pushing anything, a checkout that is not on a branch, and an agent that
  cannot push from its workspace must not push with `git push` instead.

## Sessions

These rules hold for every session started in the polyrepo checkout, the directory holding the mbse repositories side
by side, or below it: its own `AGENTS.md` imports this file.

- Each session works toward one objective: one capability, named by its ID (`CAP-123`). A change to these rules (an
  `AGENTS.md` or `CLAUDE.md`) needs no capability.
- The session's title shows its capability's ID. An agent cannot set the title: when it does not, ask the user to
  rename the session (`/rename CAP-123 ...`).
- All work is done toward the session's current objective, on a branch named after that objective, and a branch holds
  only changes for its objective. A branch's name starts with its capability's ID, with a suffix where the capability has
  several branches (`CAP-123`, `CAP-123-ts5`). Work on one capability in several repositories uses the same branch name
  in each.
- A branch is changed by one session. Sessions working on the same capability in parallel work on different
  repositories, or on different branches of one repository.
- A session's workspace is `worktrees/<branch>/<session>/` in the polyrepo checkout, where `<session>` is a short label
  (`lead`, `a`, `b`).
- One session may lead others working on the same capability: it plans the work so that as much of it as possible runs
  in parallel, and assigns each branch to a session. It keeps the plan in `plans/CAP-123.md` in the polyrepo checkout:
  each branch, its repositories, its owner and its pull requests, and the pull requests that must merge together.
  Decisions still go in the capability's detail file.
- A session commits on its branch and opens its pull requests without asking the user's permission.
- A phase is a set of pull requests, across one or more repositories, that must merge together. Phases are optional.
