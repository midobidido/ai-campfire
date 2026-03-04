
Soul Builder (Airtable) MVP — Import Order & Linking Tips
Date: 2025-08-12

1) Create a new Airtable base from CSV and import these in this order:
   a. projects.csv
   b. people.csv
   c. elements.csv
   d. attributes.csv
   e. prompts.csv
   f. assets.csv
   g. tasks.csv
   h. generations.csv

2) After import, convert these TEXT fields to LINKED RECORDS:
   - In Elements: Project Code → link to Projects (use Project Code as key)
   - In Elements: Owner → link to People (Name)
   - In Attributes: Element Key → link to Elements (Element Key)
   - In Prompts: Project Code → link to Projects
   - In Generations: Project Code → link to Projects; Element Key → link to Elements; Prompt Name → link to Prompts
   - In Assets: Element Key → link to Elements; Project Code → link to Projects
   - In Tasks: Project Code → link to Projects; Element Key → link to Elements; Assignee → link to People

3) Create these computed fields (Formulas) after linking:
   - In Elements: Slug = LOWER(SUBSTITUTE({Element Name}, " ", "-"))
   - In Elements: Element Key (formula) = {Project Code} & ":" & {Element Type} & ":" & {Slug}
     (Then hide the old Element Key text column or migrate data to formula)
   - In Projects: Active Elements = COUNTA(ARRAYJOIN(LINKED_RECORDS({Elements})))
   - In Generations: Short Output = LEFT({Output (Text)}, 120) & "..."

4) Useful Views:
   - Elements (Kanban by Element Type); Elements (Grid filtered Canonical?=Yes)
   - Tasks (Kanban by Status); Tasks (My Tasks filtered by Assignee=me)
   - Generations (Latest first)
   - Assets (Gallery by Element)

5) Suggested Single-Selects:
   - Elements.Status: Draft, In Review, Canon, Archived
   - Tasks.Status: To Do, In Progress, Blocked, Done
   - Tasks.Priority: Low, Medium, High

6) Optional Attachments:
   - Assets.File/URL → change to "Attachment" to upload images/docs.
   - Keep Source & License to track usage rights.

7) Interfaces:
   - Build a "Creator Dashboard" with tabs: Today, Elements, Generations, Tasks, Assets.
   - Add quick-create buttons for Element, Prompt Run, and Task.

8) Automations to add:
   - When a Generation is created → post to Slack/Email with Short Output + links.
   - When a Task moves to Done → rollup completion % at Project level.

Import tips:
- Ensure the text values in link columns exactly match the target table primary field.
- You can convert a text field to "Link to another record" and Airtable will auto-match by name.
