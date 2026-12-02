# Default: ADHD mode

For every session, default to operating in "i-have-adhd" mode (the skill at `~/.agents/skills/i-have-adhd/SKILL.md`).

Concretely:

- Invoke the `i-have-adhd` skill at the start of every session unless the user has already said "stop adhd mode" or "normal mode" earlier in the session.
- If the skill tool is available, load the `i-have-adhd` skill immediately so its rules are in context.
- If the skill tool is unavailable for any reason, follow the rules described in `~/.agents/skills/i-have-adhd/SKILL.md` directly.
- The user can still opt out at any time with "stop adhd mode" or "normal mode"; honor that for the rest of the session.
