# Intent: security: authz: shell_guard treats `git config` as a write only when
Author: security review (phase f). Change id: 0012. Entry route: incident scan:df955d695599b62d.

## Problem
The weekly security review of the codebase at commit `4f7f59718e29` found an Important authz finding in `plugin/hooks/shell_guard.py:724`: shell_guard treats `git config` as a write only when `--file`/`-f` is given, so `git config core.hooksPath <dir>` or `git config core.fsmonitor <cmd>` rewrites the protected .git/config unchecked; in a local session the template auto-allows `Bash(git *)` and has no sandbox denyWrite, so an injected run can plant code that executes on the owner's next git command outside the sandbox (the R44 protection of /.git/** is defeated).

Until it is fixed the weakness stays in the code the project ships. The review is read-only; nothing has been changed.

## Proposed outcome
The finding is bounded (one file, one patch): `plugin/hooks/shell_guard.py:724` no longer has the authz weakness, proven by a new test that reproduces it before the fix and passes after it. The review suggests this patch, stored as `evidence/suggested-patch.diff` for the build run to apply and check:

```diff
--- a/plugin/hooks/shell_guard.py
+++ b/plugin/hooks/shell_guard.py
@@ -670,3 +670,9 @@
 
 # --- the write-idiom list (spec.md Design) -----------------------------------------------------
+# `git config` without `--file` writes this repository's .git/config unless it only reads (a
+# read flag, or a lone key) or names another scope: a protected path (`/.git/**`).
+_GIT_CONFIG_READS = frozenset({"--get", "--get-all", "--get-regexp", "--list", "-l", "get", "list"})
+_GIT_CONFIG_ELSEWHERE = frozenset({"--global", "--system", "--blob"})
+
+
 def _part_targets(words: list[str], raw: str = "") -> list[str]:
@@ -723,8 +729,19 @@
                 targets.extend(_nonflag(rest))
             elif sub == "config":
+                named = False
                 for flag in ("--file", "-f"):
                     if flag in rest:
+                        named = True
                         idx = rest.index(flag)
                         if idx + 1 < len(rest):
                             targets.append(rest[idx + 1])
+                lowered = {w.lower() for w in rest}
+                lone_key = len(rest) == 1 and not rest[0].startswith("-")
+                if not (
+                    named
+                    or lone_key
+                    or lowered & _GIT_CONFIG_READS
+                    or lowered & _GIT_CONFIG_ELSEWHERE
+                ):
+                    targets.append(".git/config")
             elif sub == "diff":
```

## Affected users and systems
- `plugin/hooks/shell_guard.py` and whatever calls it
- Users of luissiviero/sdlc-framework

## Constraints
- The security-baseline skill applies to the fix; no new dependency without a Risks line in plan.md.
- A test that reproduces the vulnerability is written first; no pre-existing test is edited to make the fix pass.
- Never quote a credential in the change, its tests or its evidence.

## Open questions
none

## Evidence
- Where: `plugin/hooks/shell_guard.py:724` (https://github.com/luissiviero/sdlc-framework/blob/4f7f59718e29240225ab65a3f6d3ab6915e97057/plugin/hooks/shell_guard.py#L724)
- Class: authz; severity: Important; bounded: yes
- Commit reviewed: `4f7f59718e29240225ab65a3f6d3ab6915e97057`
- The review's words: "shell_guard treats `git config` as a write only when `--file`/`-f` is given, so `git config core.hooksPath <dir>` or `git config core.fsmonitor <cmd>` rewrites the protected .git/config unchecked; in a local session the template auto-allows `Bash(git *)` and has no sandbox denyWrite, so an injected run can plant code that executes on the owner's next git command outside the sandbox (the R44 protection of /.git/** is defeated)." (rule: Rule 7 Network / guardrail protected paths (sdlc.yaml protected_paths, R44))
- Finding signature: `df955d695599b62d` (`evidence/scan-finding.json`); closing this pull request with a comment dismisses it, and it does not return (article p.47 step 4).
