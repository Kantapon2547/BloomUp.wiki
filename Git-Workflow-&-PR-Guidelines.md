# Git Workflow & PR Guidelines

## 1. Branch Naming Convention
**Pattern:** `type/scope/short-description`

### Types
| Type | Description |
| :--- | :--- |
| **feature** | New features |
| **fix** | Bug fixes |
| **refactor** | Code improvements |
| **docs** | Documentation updates |
| **test** | Improve automated test |
| **chore** | update dependencies |

### Scopes
| Scope | Description |
| :--- | :--- |
| **auth** | Authentication |
| **user** | User management |
| **ui** | User interface |
| **api** | API endpoints |
| **db** | Database models & migrations |

**Rules** :
* Use lowercase and kebab-case.
* Keep descriptions short (3-5 words).
* One issue → one branch.


## 2. Commit Messages
**Format**: type(scope): short description
### Examples
```text
- feat(auth): add JWT authentication
- fix(api): correct habit creation endpoint
- docs(readme): update installation instructions
- style(ui): adjust button padding
- refactor(db): simplify user schema
- test(habit): add unit tests for habit tracker
- chore(deps): update dependencies
```

**Guidelines:**

* Keep summary under 72 characters
* Use present tense ("add" not "added")

## 3. Pull Request Template

Create a file at .github/PULL_REQUEST_TEMPLATE.md with the following content:

```text
## 📝 Description
Briefly describe what this PR does and why it’s needed.  
Example: “Added Gratitude Jar feature to allow users to store and view daily gratitude entries.”

---

## 🧩 Type of Change
Select all that apply:
- [ ] feat — new functionality
- [ ] fix — bug fix (non-breaking)
- [ ] refactor — code restructuring (no functional change)
- [ ] docs — documentation or comments update
- [ ] test — added/updated tests
- [ ] style — code style, UI tweaks, formatting
- [ ] chore — build process or dependency updates

---

## 🧪 Testing Checklist
List what needs to be tested or verified:
- [ ] Verified new feature works as intended
- [ ] Checked responsiveness or layout
- [ ] Confirmed no console errors/warnings
- [ ] Validated API responses and error states

(Optional: include testing steps if helpful.)

---

## ⚙️ Technical Checklist
Before requesting a review, ensure:
- [ ] Code follows project style guidelines
- [ ] No console or runtime errors
- [ ] All CI checks pass (lint/test/build)
- [ ] API endpoints return correct status codes
- [ ] Database migrations run without error
- [ ] Proper error handling implemented
- [ ] No security vulnerabilities introduced

---

## 🗄️ Database Changes
- [ ] No database schema changes
- [ ] Added new migrations
- [ ] Modified existing migrations
- [ ] Requires data migration
```