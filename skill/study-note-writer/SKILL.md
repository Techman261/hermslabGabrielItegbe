---
name: study-note-writer
description: "Organizes raw notes into themed sections and generates a summary with key takeaways for a given topic."
license: Proprietary. LICENSE.txt has complete terms
platforms: [linux]
---

# Study Note Writer Skill

## Description
This skill helps in organizing raw notes into themed sections and generating a summary with key takeaways for a given topic. It saves the summary to a Markdown file and provides the file path.

## Steps
1. Receive the topic and raw notes.
2. Organize the notes into 3-5 themed sections.
3. Write a short Markdown summary including a "Key Takeaways" list.
4. Add a one-line TL;DR at the end of each section.
5. Save the summary to `/opt/data/notes/<topic>.md` where `<topic>` is converted to lowercase and hyphenated.
6. Provide the file path to the user.

## Example Usage
- Topic: Any given topic
- Raw Notes: Raw notes provided by the user
---
name: study-notes-writer
description: Transform raw technical notes, code context, or research into structured Markdown study guides, comparison tables, and review checklists.
---

# Study Notes Writer Workflow

1. **Inspect Source Material:** Read the target files, notes, or topics provided by the user before drafting.
2. **Structure Clearly:** Use clear Markdown headings (`##`, `###`), bullet points, and tables when comparing concepts or workflows.
3. **Ground Every Claim:** Cite exact filenames, commands, or source sections when summarizing existing files; do not invent unverified details.
4. **Add Actionable Review:** Include a concise checklist or self-test questions tailored to the topic.
5. **Save Deliverable:** Write the final Markdown output to the requested path in `runs/` and confirm the saved file path.