# Muse Autonomous Learning

Use this when the user wants Muse to keep getting smarter on its own: find a missing skill by itself, learn a task it cannot do yet, review its own failures, and turn what worked into a reusable skill.

Source idea: @Miduowa's post, 2026-12-19, listing six GitHub projects. This skill restates the idea in general terms.

## The six building blocks

1. **find-skills — find a skill on demand**
   When a task needs a skill Muse does not have, let it search for a plugin/skill itself instead of waiting for the user to supply one.
   https://github.com/vercel-labs/skills/tree/main/skills/find-skills

2. **muse-active-learning — learn what it cannot do**
   When it meets a task it cannot do, let it actively look on GitHub for a solution and learn it.
   https://github.com/shuo4476-ship-it/muse-active-learning

3. **muse-agent-operations-kit — review its own work**
   Summarise failures, self-check before delivery, and avoid repeating the same mistake.
   https://github.com/Chisiki1/muse-agent-operations-kit

4. **Mem0 — long-term memory**
   Keep personal preferences and project progress across sessions.
   https://github.com/mem0ai/mem0

5. **memory-curator — manage memory**
   Clean up expired memories and reduce conflicts between old and new information.
   https://github.com/Rick-newbit/memory-curator

6. **Daming-OS — turn experience into skills**
   Record pitfalls and turn successful experience into reusable skills.
   https://github.com/dylanma8232-art/Daming-OS

## How to use

1. Read the official docs of each project above, one by one.
2. Check safety, compatibility, and cost for each. Prefer free options.
3. Install and configure only what is needed, and avoid conflicts between them.
4. Ask the user first before anything paid or anything needing sensitive permissions.
5. After finishing, report item by item: install result, config path, and notes.

## Rules

- Do not install everything at once. Pick by the task at hand.
- If two projects overlap, keep one and note the overlap.
- Keep a short failure log: what failed, why, and what to do next time. That log is the input for the next skill.
- Memory is not a dumping ground: curate it regularly, or old preferences will fight new ones.
