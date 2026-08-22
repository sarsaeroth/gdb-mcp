# Patches for gdb-mcp

Changes made in the Agentic-RE platform, exported for review and upstream push.

- **Working copy:** `~/Agentic-RE/gdb-mcp` (git submodule)
- **Base commit these apply to:** `605220a4bbbbbe2e87629f29dc1136fb970f6525`
- **Upstream:** https://github.com/sarsaeroth/gdb-mcp

## Applying

```bash
cd ~/gdb-mcp
git checkout 605220a4bbbbbe2e87629f29dc1136fb970f6525
git am diff/*.patch
```

Patches are `git format-patch` mailboxes, so `git am` preserves the message
and authorship. Commit hashes will differ from the working copy — `git am`
rewrites the committer and date — but the tree content is identical.

If a patch does not apply, check you are on the base commit above rather than
on the branch tip; they are not always the same.
