# 3D printing skills

Reusable Codex skills for designing and printing functional parts.

## Skills

| Skill | When to use it |
| --- | --- |
| [CAD print rafts](skills/cad-print-rafts/SKILL.md) | Diagnose corner lift, model removable supports in Fusion, and check the sliced interface before printing. Includes a PETG example. |

## Use a skill

Copy the folder you want from [skills](skills/) into `~/.codex/skills/`. Start a new Codex session and invoke it by name.

> Use $cad-print-rafts to check whether this bracket needs a raft. Keep the mounting faces at their measured positions and show me which layers to inspect.

## Add a skill

1. Create `skills/<skill-name>/SKILL.md` on a new branch. Use a lowercase, hyphenated folder name.
2. Include YAML frontmatter with a matching `name` and a `description` that explains when to use the skill.
3. Describe how to verify the result. Distinguish suggested settings from measurements and physical print tests. Link any source material.
4. Add the skill to the table above and open a pull request against `main`.
