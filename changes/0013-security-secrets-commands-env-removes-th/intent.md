# Intent: security: secrets: commands_env removes the App token, the workflow token and
Author: security review (phase f). Change id: 0013. Entry route: incident scan:8188a5f261bccd4b.

## Problem
The weekly security review of the codebase at commit `4f7f59718e29` found an Important secrets finding in `plugin/ci/run_phase.py:2470`: commands_env removes the App token, the workflow token and the model credential from the environment of the build/test/lint targets (code the session just wrote, run outside the sandbox with open network), but the parent run_phase.py process still holds them, so the child can read them from /proc/<ancestor>/environ (same uid) or via the runner's passwordless sudo and exfiltrate them; the docstring's 'outside it they get none' does not hold, and isolation needs a separate step or job that never held the secrets.

Until it is fixed the weakness stays in the code the project ships. The review is read-only; nothing has been changed.

## Proposed outcome
No instance of this secrets weakness remains in the codebase: the case at `plugin/ci/run_phase.py:2470` and every other place with the same pattern are fixed, each proven by a test, and an eval case for the class keeps it from returning (article p.48 step 7).

## Affected users and systems
- `plugin/ci/run_phase.py` and whatever calls it; the design pass finds the other places
- Users of luissiviero/sdlc-framework

## Constraints
- The security-baseline skill applies to the fix; no new dependency without a Risks line in plan.md.
- A test that reproduces the vulnerability is written first; no pre-existing test is edited to make the fix pass.
- Never quote a credential in the change, its tests or its evidence.

## Open questions
- Where else does the secrets pattern occur, and does one fix cover every place?
- Is a shared guard (a helper, a middleware, a schema) better than local fixes?
- Which eval case captures the class so it does not return?

## Evidence
- Where: `plugin/ci/run_phase.py:2470` (https://github.com/luissiviero/sdlc-framework/blob/4f7f59718e29240225ab65a3f6d3ab6915e97057/plugin/ci/run_phase.py#L2470)
- Class: secrets; severity: Important; bounded: no
- Commit reviewed: `4f7f59718e29240225ab65a3f6d3ab6915e97057`
- The review's words: "commands_env removes the App token, the workflow token and the model credential from the environment of the build/test/lint targets (code the session just wrote, run outside the sandbox with open network), but the parent run_phase.py process still holds them, so the child can read them from /proc/<ancestor>/environ (same uid) or via the runner's passwordless sudo and exfiltrate them; the docstring's 'outside it they get none' does not hold, and isolation needs a separate step or job that never held the secrets." (rule: Rule 3 Secrets)
- Finding signature: `8188a5f261bccd4b` (`evidence/scan-finding.json`); closing this pull request with a comment dismisses it, and it does not return (article p.47 step 4).
