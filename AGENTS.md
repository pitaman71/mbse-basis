# Guide for AI agents

mbse-basis states, once, what every mbse repository shares: qualities (QUA-), features (FEA-), capabilities (CAP-),
principles (PRI-) and vocabulary (VOC-), each with a permanent ID. It holds no library code, only the tools every repository runs from here
(`scripts/polyrepo.py`, `scripts/update_doc_links.py`, `scripts/update_item_titles.py`, `scripts/update_link_forms.py`, `scripts/update_doc_titles.py`; tests: `python3 -m unittest discover -s scripts`), standard
library only and kept small, and the templates a new repository starts from (`scripts/templates/repo/`, filled by
`polyrepo.py new`). Other repositories are its siblings, checked out beside it (`../mbse-schemas`, ...),
and cite its items by ID.

## Start here

These are imported, so an agent starts with them in context and acts on them without being told to read them:

@docs/README.md
@docs/PRINCIPLES.md
@docs/features/README.md

[Capabilities](docs/capabilities/README.md) is too large to import: read the entry and detail file of the session's
capability, and of the items it relates to, before any work. [Vocabulary](docs/VOCABULARY.md) and
[Qualities](docs/QUALITIES.md) are read on demand. Read these from the local checkout, not from GitHub.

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

## Sessions

These rules hold in the polyrepo checkout: the directory holding the mbse repositories side by side, with the
workspaces sessions work in (`worktrees/`) and the plans of the capabilities being worked on (`plans/`). Its own
`AGENTS.md` imports this file, so they hold for every session started in it or below it.

### One objective per session

- Each session works toward one objective: one capability, named by its ID (`CAP-123`). A session given none only
  reads, and asks the user for one before it changes anything. The exception is a change to these rules (an
  `AGENTS.md` or `CLAUDE.md`, here or in a repository's template), which needs no capability.
- The session's title shows its capability's ID. An agent cannot set the title: when the session's first prompt does
  not start with the ID, ask the user to rename the session (`/rename CAP-123 ...`).

### Branches and workspaces

- Every change is made on a branch, never on `main`. A branch's name starts with its capability's ID, with a suffix
  where the capability has several branches in one repository (`CAP-123`, `CAP-123-ts5`). Work on one capability in
  several repositories uses the same branch name in each.
- A branch is changed by one session: its owner. Sessions working on the same capability in parallel work on different
  repositories, or on different branches of one repository.
- Each session, and each agent of a session that writes files, works in a workspace of its own: a directory holding a
  worktree of each repository it needs, its siblings included, each at the commit it needs. Never a symlink between
  worktrees, and never another session's or agent's checkout: a build, an install or a test writes into a sibling too.
  Agents that only read may share their session's workspace.
- A session's workspace is `worktrees/<branch>/<session>/` in the polyrepo checkout, where `<session>` is a short label
  (`lead`, `a`, `b`), made from the checkout of the repository the work is for, with its edited siblings on the branch
  too: `python3 ../mbse-basis/scripts/polyrepo.py workspace ../worktrees/CAP-123/lead --branch CAP-123 --edit
  mbse-basis`.

### Working on a capability together

- A capability worked on by several sessions has a lead: the session the user started first on it, unless the user says
  otherwise. The lead plans the work so that as much of it as possible runs in parallel, assigns each branch to a
  session, and coordinates the sessions by messages.
- The lead keeps the plan in `plans/CAP-123.md` in the polyrepo checkout: each branch, its repositories, its owner and
  its pull requests, and the pull requests that must merge together or in order. Every session reads it before
  starting work, and each owner updates its own lines. The plan is deleted once the capability's last pull request
  merges.
- The plan holds who does what, not what was decided: decisions and open questions go in the capability's detail file,
  as [the mbse basis](docs/README.md#detail-files) says.

### Merging

- Work merges through pull requests, never by `polyrepo.py land`. A session commits on its branch and opens its pull
  requests without asking the user's permission.
- A phase is a set of pull requests, across one or more repositories, that must merge together, because a partial merge
  would leave a `main` broken. Phases are optional: a pull request in none merges when ready. A phase's pull requests
  link each other and merge siblings before their dependents; a dependent whose `siblings.json` pins a commit that the
  merge replaced is pinned again before it merges.
