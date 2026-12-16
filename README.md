# ABG Skills

Reusable skills for coding agents. Each skill lives in its own folder under [skills/](skills/) so you can install just the workflows you want.

## [`$manager`](skills/manager/SKILL.md)

Give a coding task an independent technical lead. Your current agent writes code. The manager investigates the problem, defines what success looks like, and checks the finished work.

```text
$manager Fix the cart bug where setting quantity to zero resets it to one.
Add a regression test and verify that missing quantities still default to one.
```

The manager can catch a missed case even when the existing tests pass. In this example, it should check both zero and a missing value before approving the fix.

### How a run works

1. **Choose a manager.** Name a model in your request or pick one when prompted. In T3 Code, you can choose from available favorites or enter a model name.
2. **Divide the work.** The manager recommends extra coders when tasks can proceed independently. You choose their models.
3. **Resolve questions.** Coders and the manager challenge assumptions together. They bring you decisions that need your judgment.
4. **Review the result.** The manager inspects the combined changes and runs relevant checks. Coders address findings until the manager approves or identifies a blocker.

| Verdict | What happens next |
| --- | --- |
| `CHANGES REQUESTED` | A coder fixes the issue and submits fresh evidence. |
| `BLOCKED` | The manager identifies what prevents verification or progress. Approval stays pending. |
| `APPROVED` | The integrated result passed review. Later changes require another review. |

## Install in Codex

Requires a coding environment with subagent support. Model availability depends on your provider.

Ask Codex to install the skill from GitHub.

```text
$skill-installer install https://github.com/abg-ub/abg-skills/tree/main/skills/manager
```

Or install manually on Linux or macOS.

```bash
git clone https://github.com/abg-ub/abg-skills.git
cd abg-skills
skills_dir="${CODEX_HOME:-$HOME/.codex}/skills"
mkdir -p "$skills_dir"
if [ -e "$skills_dir/manager" ]; then
  echo "Manager already installed. Existing copy left untouched."
else
  cp -R skills/manager "$skills_dir/"
fi
```

Start a new Codex session and invoke `$manager` explicitly. Ordinary coding requests leave it inactive.

## Repository layout

- [SKILL.md](skills/manager/SKILL.md) defines the manager's responsibilities and review process.
- [agents/openai.yaml](skills/manager/agents/openai.yaml) sets the display name and requires explicit invocation.
