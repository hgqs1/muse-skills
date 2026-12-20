# Muse Skill Install Checklist

Use this before installing any Skill found on X or GitHub, and before turning a post into a reusable Skill. It is the safety and quality layer that sits on top of the other Muse skills in this folder.

## 1. Tell the two kinds of Skill apart

- A built-in cloud Skill is an action the platform provides.
- An external SKILL.md installed by the user usually works through the file/memory system in consumer Muse. Do not assume it runs as a native action.
- Do not paste a 5-15 KB source document into memory as-is. It clutters memory and wastes quota.

## 2. Keep a 350-word memory card, plus the full SKILL.md

Keep both, for different uses:

- **Memory card, about 200-380 words:** trigger words, 3-5 hard steps, fixed output format, red lines. Write the trigger so it only fires when it should, not during casual chat.
- **Full SKILL.md:** name, when to use, steps, examples, sources, and limits.

## 3. Check before installing

Read the SKILL.md and any scripts first, then report:

- licence
- which files the scripts read or write
- whether it connects to the internet
- whether it needs a key, account, or password

Install only after the user confirms. Prefer local-only tools that do not need keys.

## 4. Deduplicate by scenario

- Keep a table: installed / seen / duplicate.
- For the same function, keep one. Remove dead links and empty shells regularly.
- Classify by scenario, for example: self-learning, image generation, composition, light, video, brand, UI. Do not collect by count.

## 5. Write hard parameters, not adjectives

- Bad: "make the atmosphere stronger", "more relaxed".
- Good: a measurable instruction, for example light direction and angle, brightness difference, blink interval in seconds, or a time point in a video.
- For video, write what can actually be filmed: physical facts, positions, and timings.

## 6. Lock the character with the reference image

- Let the reference or first frame carry the face. Let the text carry only the action.
- Crop out UI and black bars, and use the expected aspect ratio.
- Do not describe another person's features in the text, or the model may swap the face.

## 7. Put boundaries and failure cases first

Write a "do not do" list in the Skill, for example:

- known limits of the image or video model in use
- no native 4K, no transparent PNG, weak face-locking, or short single clips, if those apply
- what to check after generation: face, hands, text, colours, and sound sync

## 8. Verify cost and quota

- Do not hard-code a price copied from a post. Prices and free-tier limits change.
- Check the official or API docs at the time of use, report the cost first, then install.
- Do not use a third-party API that asks for an email and password and claims to be official, unless the user explicitly approves it after seeing the risk.
