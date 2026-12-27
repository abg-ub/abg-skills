# ABG Skills

My personal collection of skills for the AI coding agents I use in my daily work.

When I find myself giving an agent the same instructions across projects, I turn them into a skill. I’ll keep adding new ones here and refining the ones I use as my workflow changes.

## Skills

| Skill | When I use it | Requires |
| --- | --- | --- |
| [`concise-code`](skills/concise-code/SKILL.md) | Implement features and fixes with simple, readable code and targeted edge-case checks. | None |
| [`manager`](skills/manager/SKILL.md) | When I want the agent I'm talking to to act as manager: plan the work, spawn coders, and verify the result before it ships. | Subagent support |
| [`optimize`](skills/optimize/SKILL.md) | Simplify code, merge unnecessary components and reduce runtime work. Use `$optimize` for the current diff or `$optimize src/cart` for a specific target. | None |

Each folder in [skills/](skills/) contains one skill. Open its `SKILL.md` to see the exact instructions the agent follows.

## Install a skill in Codex

Pick a skill from the table and ask Codex to install it using its GitHub folder URL. For example, to install `manager`, run this in Codex.

```text
$skill-installer install https://github.com/abg-ub/abg-skills/tree/main/skills/manager
```

<details>
<summary>Manual installation on Linux or macOS</summary>

Clone the repository once.

```bash
git clone https://github.com/abg-ub/abg-skills.git
cd abg-skills
```

Set `skill` to the folder name you want to install. This keeps any existing copy intact.

```bash
skill=manager
skills_dir="${CODEX_HOME:-$HOME/.codex}/skills"
mkdir -p "$skills_dir"
if [ -e "$skills_dir/$skill" ]; then
  echo "$skill is already installed. Existing copy left untouched."
else
  cp -R "skills/$skill" "$skills_dir/"
fi
```

</details>

## Use a skill

Start a new session in your agent and mention the skill by name alongside your task.

```text
manager, fix the cart bug where setting quantity to zero resets it to one.
Verify that missing quantities still default to one.
```

In this example, the agent you address becomes the manager: it plans the fix, sends the coding to a coder subagent, and independently checks both cases before reporting back. You can also say “use manager” or invoke `$manager` explicitly.

For each new Git coding task, the manager creates a local `task/<short-slug>` branch from the current commit unless you specify a branch or one already exists for the task. All coders and follow-up fixes use that branch. It stays checked out locally. Pushing and merging require separate authorization.

The current model manages and reviews every task. When model selection is available, the manager asks once per session for your preferred coder unless you already chose one. Coders investigate, implement and test. Large, risky or multi-coder changes get a fresh reviewer using the manager’s model by default. The manager records usage and cost when available.

The manager assigns [`concise-code`](skills/concise-code/SKILL.md) only to coders, including during fixes. Install both skills for the full workflow. If a coder cannot access the skill, the manager includes the core guidance in the assignment. The manager and reviewers independently check for missed edge cases and lost validation. Coders add regression tests for confirmed defects when feasible.

The manager tracks correction rounds, confirmed defects and available token totals in `.manager/ledger.md`. It checkpoints long tasks there and requests conversation compaction when context runs low and the host supports it. Otherwise it keeps summaries short and relies on the host to compact. Add `.manager/` to your global gitignore if you don't want it in `git status`.
