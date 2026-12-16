@AGENTS.md

# Claude Code adapter

- 共通指示は`AGENTS.md`を正本とする。
- SkillsとRulesは`.claude/`から`.agents/`へのリンクを通して参照する。
- Claude固有のsubagent定義は`.claude/agents/`に置く。
- 共通の Hook は、登録が `~/.claude/settings.json`、処理本体が `~/.agents/hooks/` にある。
