# Scan Skill or Repo

Run NVIDIA SkillSpector on a repo, skill, plugin, or downloaded archive before installing or trusting it, and summarize findings.

## When to Use

Invoke this command, or run the same flow without being asked, whenever the user:

- Shares a GitHub URL for an agent skill, plugin, MCP server, or installable repo they are considering using.
- Asks "is this safe to install?", "should I add this?", or anything similar about third-party code.
- Clones or downloads something they haven't audited.

Do not run it on the user's own `claude-mem` working tree unless they explicitly ask.

## Target Argument

The argument to this command is the thing to scan. One of:

- A Git repository URL (clone it to a fresh empty subdirectory of the scratchpad first; do not reuse paths).
- A local directory path already on disk.
- A single `SKILL.md` or installer file.
- A zip or tar archive (extract into an isolated empty directory, then scan the extraction root).

If no argument was given, ask the user what to scan before proceeding.

## Process

1. **Resolve the pinned version.** For a repo URL, identify the tag, release, or commit the user would actually install. Never scan the default branch as a stand-in. If the user did not pin a version, ask which tag or commit before scanning.

2. **Install SkillSpector if missing.** Check `skillspector --version`. If not present, run:
   ```bash
   uv tool install --python 3.13 git+https://github.com/NVIDIA/skillspector.git
   ```
   If `uv` is missing, install it first per that project's own docs, or stop and tell the user.

3. **Run the scan.** Write the report to the scratchpad, never into the project tree:
   ```bash
   skillspector scan "$TARGET" --no-llm --format markdown --output "$SCRATCHPAD/<name>-scan.md"
   ```
   Also emit a JSON report in parallel for machine parsing if that will help triage.

4. **Triage the findings.** Do not just forward the raw report.
   - Separate real issues from expected noise for the artifact's architecture.
   - **Real issues to call out:** SC2 (external script fetching), SC10 (dependency source redirection), PE3 (credential access on executable paths), AS1 / AS3 (agent config / skill enumeration where it isn't justified), MP1 / MP2 (persistent context injection, stuffing), EA2 (autonomous destructive ops with no human-in-the-loop), TP1-TP4 (MCP tool poisoning), LP1-LP4 (MCP over-permission), YR4 YARA hits, dangerous AST findings, obfuscated instruction text, SC9 unreviewable executables.
   - **Expected noise to deprioritize with a one-line reason:** bundled hooks in a hook plugin, `exec` patterns in a worker/service, binary content in a compiled CLI, unpinned caret ranges in npm `package.json`.

5. **Deliver a verdict.** One of:
   - **APPROVE** — safe to install at this pinned version.
   - **CAUTION** — install if the user needs it, but note specific lines or behaviors to watch.
   - **REJECT** — do not install. State the deal-breaker.

   Never approve based on the numeric score alone. A high score with documented, necessary, bounded sensitive behavior can still be fine. A low score that misses semantic risk is still a reject.

## Operating Rules

- Treat the target as untrusted. Do not execute installer scripts from it. Do not `source`, `bash`, or `node` any file in the target.
- Use read-only commands only: `find`, `grep`, `sed`, `jq`, `file`, `git diff`.
- For every HIGH or CRITICAL finding, open the referenced file and line yourself before deciding whether to downgrade it. Do not trust the scanner summary alone.
- Never downgrade an unexplained HIGH or CRITICAL based on reputation, score, or vendor name.
- Keep `--no-llm` on by default. If the user asks for the LLM analyzer, confirm the provider choice with them first because some providers consume their own plan.
- If SkillSpector itself fails or is unreachable, say so plainly. Fall back to manual source review of `SKILL.md`, hook handlers, install scripts, and any MCP manifests. Do not silently skip the security pass.

## Output

Point the user at the full report by its absolute path in the scratchpad, then give them:

1. The verdict and one-line reason.
2. Up to 5 specific findings they should actually act on (file path and line number).
3. Up to 3 expected-noise findings you dismissed and why.
4. If generated instruction text or a runtime-written SKILL.md was involved and you could not reconstruct it, say so and cap the verdict at CAUTION.

Do not post the raw SkillSpector JSON in chat. Keep the chat summary tight.
