# Hook: PreToolUse (Pre-write Gate)

Purpose
- When an agent is about to write core governance or skill files (e.g. `SKILL.md`, `rules/*`, `workflows/*`), enforce a pre-write validation and protection step to prevent accidental edits/deletions.

Trigger
- Before any tool invocation that may modify files under `skills/code-reading/`.

Steps (for D:\\code\\lei_laser)
1. Detect change targets: capture file paths planned for write operations.
2. If target lies in protected scope (e.g. `skills/code-reading/SKILL.md`, `rules/*`), run pre-checks:
   - read the current file and create a temporary backup (`<file>.prewrite.bak`).
   - run a static consistency check: ensure the new content includes minimal required fields (for example `SKILL.md` must include Routing, Input Contract, Done Definition).
   - if checks fail, block the write and return an error with remediation suggestions.
3. Record an audit entry (timestamp, actor, change summary, backup location).

PowerShell example (pseudocode):
```powershell
$targets=@('skills\\code-reading\\SKILL.md','skills\\code-reading\\rules\\output-spec.md')
foreach($t in $targets){
  $full=Join-Path 'D:\\code\\lei_laser' $t
  if(Test-Path $full){ Copy-Item $full "${full}.prewrite.bak" }
}
# example check: ensure SKILL.md contains "Done Definition"
$content = Get-Content (Join-Path 'D:\\code\\lei_laser' 'skills\\code-reading\\SKILL.md') -Raw
if($content -notmatch 'Done Definition') { Write-Error 'Missing Done Definition; blocking write' }
```

Notes
- Pre-checks should be fast to avoid blocking normal development flows.
- Store backups in a controlled location and retain for a reasonable rollback period.
- If the agent can run quick automated tests, run format/consistency checks during pre-check.

Deliverables
- This pre-tool-use hook document
- Recommended: a lightweight pre-write hook script to integrate with local CI or the agent invocation chain