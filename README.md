# TokenUsageSync

TokenUsageSync is a personal utility that records daily token usage of coding
agent CLIs (such as Codex, Antigravity, Claude Code and Gemini CLI) running on
the owner's own Windows PCs.

A small PowerShell script on each PC exports the day's usage summary with
ccusage and uploads a single JSON file to a folder named `TokenUsage-AutoSync`
in the owner's Google Drive, using the narrow `drive.file` scope. The app can
only access files it creates itself; it cannot read, modify or delete any
other files in the owner's Drive.

The uploaded summaries are used only to render the owner's personal token
usage dashboard.

Privacy policy: [PRIVACY.md](PRIVACY.md)
