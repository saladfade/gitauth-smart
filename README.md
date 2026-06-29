# gitauth-smart

A Claude Code plugin that stops Claude from pushing your code to the **wrong
GitHub account**.

Marketplace: **Saladfade** · Plugin: **gitauth-smart**

---

## The problem

Most developers have more than one GitHub identity on a single machine — a
personal account and one or more work/client accounts, each with its own `gh`
login and sometimes its own commit email.

Git makes this easy to get wrong:

- Your **global** `git config user.name` / `user.email` apply to *every* repo
  that doesn't set a local override. A freshly cloned or `git init`'d repo
  silently inherits the global identity.
- `gh` can be logged into several accounts at once; only one is *active*, and the
  active one isn't always the one that owns the repo you're pushing to.
- Claude, working autonomously, will happily `git commit && git push` using
  whatever identity it finds — and may attach itself as a **co-author**.

The result: commits authored under the wrong name/email, pushes that land under
the wrong account, and a `Co-Authored-By: Claude` trailer you didn't ask for.
Untangling this after the fact means rewriting history and force-pushing.

## How gitauth-smart fixes it

The plugin ships a single proactive agent, **git-push-guard**, that Claude
invokes *before* any "push a project" / "push this repo" / "publish to GitHub"
request. Before the push happens, it:

1. Reads every logged-in `gh` account (and which is active), the repo's remote
   owner, and the local/global commit identity.
2. Checks they all agree. If the active account, the commit author, and the
   remote owner line up, it clears the push.
3. If anything is ambiguous — active account ≠ remote owner, a global identity
   leaking into the wrong repo, or multiple plausible owners — it **asks you to
   confirm the intended account** instead of guessing.
4. Scans the outgoing commits for unintended contributors (e.g. `Claude` /
   `noreply@anthropic.com`) and offers to strip them, defaulting to remove
   unless you've said you want Claude credited.

It never pushes on its own — it returns a CLEAR / NEEDS CONFIRMATION verdict and
hands control back.

---

## Installation

### Claude Code (CLI)

```bash
# 1. Add this marketplace from GitHub
/plugin marketplace add saladfade/gitauth-smart

# 2. Install the plugin from it
/plugin install gitauth-smart@Saladfade
```

Or browse interactively with `/plugin`, pick the **Saladfade** marketplace, and
install **gitauth-smart**. Verify the marketplace manifest at any time with:

```bash
claude plugin validate .
```

### Claude Desktop App

1. Open **Settings → Plugins** (or run `/plugin` from the chat input).
2. Choose **Add marketplace** and enter the repository
   `saladfade/gitauth-smart` (or the full URL
   `https://github.com/saladfade/gitauth-smart`).
3. In the **Saladfade** marketplace, find **gitauth-smart** and click
   **Install**.
4. Restart/refresh when prompted so the agent is registered.

After install, the `git-push-guard` agent runs automatically before pushes — no
extra configuration needed.

To remove it: `/plugin uninstall gitauth-smart@Saladfade` (CLI) or the
**Uninstall** button in the Desktop plugin manager.

---

## What's inside

```
gitauth-smart/
├── .claude-plugin/
│   └── marketplace.json          # marketplace catalog (name: Saladfade)
├── plugins/
│   └── gitauth-smart/
│       ├── .claude-plugin/
│       │   └── plugin.json        # plugin manifest
│       ├── agents/
│       │   └── git-push-guard.md  # the guard agent
│       └── README.md
└── README.md                      # this file
```

License: MIT.
