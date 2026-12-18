---
description: A request to inspect an email without changing it starts the email-builder skill.
tags: [routing]
plugins: ["../.."]
max_turns: 6
allowed_tools: [Read, Glob, Grep, Skill]
---

Look at my Stripo email 4815162342 and tell me how it is built: its sections, layout and images. Do not change anything.
