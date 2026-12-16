# ABG Skills

My personal collection of skills for the AI coding agents I use in my daily work.

When I find myself giving an agent the same instructions across projects, I turn them into a skill. I’ll keep adding new ones here and refining the ones I use as my workflow changes.

## Skills

| Skill | When I use it | Requires |
| --- | --- | --- |
| [`manager`](skills/manager/SKILL.md) | When I want a separate agent to plan the work, guide the coders, and verify the result before they finish. | Subagent support |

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

Start a new Codex session and mention the skill by name alongside your task.

```text
manager, fix the cart bug where setting quantity to zero resets it to one.
Verify that missing quantities still default to one.
```

In this example, the manager checks both cases independently and sends any failures back to the coder. You can also say “use manager” or invoke `$manager` explicitly.
