---
description: Submit your current GTK step for review
---

Using the gtk-coach skill, call `get_step` to confirm the current step and its checklist. Check the user's work against every checklist item and ask for anything missing before submitting. Then call `submit_for_review` with the step key and the complete work, and report the server's verdict and notes. If it passed, call `get_step` and introduce the next step.
