Step 1: Project Setup (Foundation)
Folder structure (VERY important)
Step 2: Initialize Git
Run:
git init
git add .
git commit -m "initial commit"

but wait! dont write "initial commit"
write this -> chore: initialize project structure

Following Conventional Commits Format -> <type>: <short description>
| Type | Meaning |
| feat | New feature |
| fix | Bug fix |
| chore | Setup / config |
| refactor | Code improvement |
| docs | Documentation |
| style | Formatting |
| test | Testing |

Examples:
feat: add note model
feat: implement create note API
fix: handle missing title error
refactor: optimize note controller logic

Step 4: Branching (Core Concept)
Never work directly on main.

Create:
git checkout -b feature/create-note

Naming Convention:
feature/<feature-name>
bugfix/<bug-name>
refactor/<thing>
