Initialize the memory structure for a new project: $ARGUMENTS

The project name is the argument provided. Perform the following:

1. Create the project directory structure:

memory/projects/<project-name>/
├── OVERVIEW.md
├── architecture/
│ └── OVERVIEW.md
├── decisions/
│ └── OVERVIEW.md
├── problems/
│ └── OVERVIEW.md
└── sessions/
└── OVERVIEW.md

2. Create the plan directory:
memory/plans/<project-name>/
└── archive/

3. Copy `templates/project-overview.md` to `memory/projects/<project-name>/OVERVIEW.md`
   - Fill in the project name
   - Set date to today
   - Set status to "active"
   - Leave other fields as placeholders for the user to fill in

4. Create empty OVERVIEW.md files for architecture, decisions, problems, and sessions with this format:
Last updated: <today>

No entries yet.

5. Update `memory/projects/INDEX.md`:
   - Add the new project with a link to its OVERVIEW.md

6. Update `memory/INDEX.md`:
   - Add the project to "Active Projects"
   - Add a breadcrumb entry for project initialization

Confirm what was created.
