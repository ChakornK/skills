# Agent Skills

These are custom skills I made for use with AI agents.

## Git Commit
Enforces a simple, human-like commit message style based on conventional commit messages.

```sh
npx skills add https://github.com/chakornk/skills --skill git-commit
```

## Comment Guidelines
Prevents agents from verbosely commenting code or adding "slop" information.

```sh
npx skills add https://github.com/chakornk/skills --skill comment-guidelines
```

## Agentic Coding
Attempts to increase coding agent autonomy.
```sh
npx skills add https://github.com/chakornk/skills --skill agentic-coding
```

## Breakdown
Encourages LLM to write out its chain-of-thought. For use with non-thinking or low effort LLMs. 
```sh
npx skills add https://github.com/chakornk/skills --skill breakdown
```

## No Reward Hack
Mitigates low-effort task completion.
```sh
npx skills add https://github.com/chakornk/skills --skill no-reward-hack
```
