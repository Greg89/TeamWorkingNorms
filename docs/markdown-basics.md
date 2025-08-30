# Markdown Basics for Team Documents

**Audience:** Anyone editing team working agreements  
**Time Required:** 10-15 minutes  
**Difficulty:** Beginner  

---

## 🎯 What is Markdown?

Markdown is a simple way to format text that works everywhere - GitHub, GitLab, many text editors, and even converts to HTML and PDFs. It's much simpler than Word or Google Docs formatting.

**Think of it like:** Adding simple codes to make text **bold** or *italic*, but much easier than HTML.

## 📝 Basic Formatting

### Headers (Titles and Sections)
```markdown
# Main Title (Biggest)
## Section Title  
### Subsection Title
#### Smaller Section
##### Even Smaller
###### Smallest Header
```

**Result:**
# Main Title (Biggest)
## Section Title  
### Subsection Title

### Text Formatting
```markdown
**Bold text**
*Italic text* 
***Bold and italic***
~~Strikethrough~~

`Code or technical terms`

> This is a quote or callout
```

**Result:**
**Bold text**  
*Italic text*  
***Bold and italic***  
~~Strikethrough~~  
`Code or technical terms`  

> This is a quote or callout

### Lists

#### Bullet Lists
```markdown
- First item
- Second item
  - Sub-item (note the spaces)
  - Another sub-item
- Third item

Or use * instead of -:
* Item one
* Item two
```

**Result:**
- First item
- Second item
  - Sub-item (note the spaces)
  - Another sub-item
- Third item

#### Numbered Lists
```markdown
1. First step
2. Second step
3. Third step
   1. Sub-step
   2. Another sub-step
4. Fourth step
```

**Result:**
1. First step
2. Second step
3. Third step
   1. Sub-step
   2. Another sub-step
4. Fourth step

#### Checklists (Great for working agreements!)
```markdown
- [ ] Incomplete task
- [x] Completed task
- [ ] Another incomplete task
```

**Result:**
- [ ] Incomplete task
- [x] Completed task
- [ ] Another incomplete task

### Links
```markdown
[Link text](https://www.example.com)
[Internal link to another document](./team-working-agreement.md)
[Link to section in same document](#basic-formatting)
```

**Result:**
[Link text](https://www.example.com)  
[Internal link to another document](./team-working-agreement.md)  
[Link to section in same document](#basic-formatting)

## 📊 Tables (Perfect for Team Information)

```markdown
| Name | Role | Email |
|------|------|-------|
| Sarah Johnson | Scrum Master | sarah@company.com |
| Mike Chen | Developer | mike@company.com |
| Lisa Park | Product Owner | lisa@company.com |
```

**Result:**
| Name | Role | Email |
|------|------|-------|
| Sarah Johnson | Scrum Master | sarah@company.com |
| Mike Chen | Developer | mike@company.com |
| Lisa Park | Product Owner | lisa@company.com |

### Table Alignment
```markdown
| Left Aligned | Center Aligned | Right Aligned |
|:-------------|:--------------:|--------------:|
| Text         | Text           | Text          |
| More text    | More text      | More text     |
```

## 🎨 Special Elements for Team Docs

### Callout Boxes
```markdown
> 💡 **Tip:** This is helpful information for the team

> ⚠️ **Warning:** This is something to be careful about

> ✅ **Success:** This indicates something positive
```

**Result:**
> 💡 **Tip:** This is helpful information for the team

> ⚠️ **Warning:** This is something to be careful about

> ✅ **Success:** This indicates something positive

### Code Blocks
```markdown
```bash
git pull
git add .
git commit -m "Update team agreements"
git push
```
````

**Result:**
```bash
git pull
git add .
git commit -m "Update team agreements"
git push
```

### Horizontal Lines (Section Separators)
```markdown
---
```

**Result:**
---

## 🏷️ Useful Emojis for Team Documents

Copy and paste these into your documents:

### Status & Progress
- ✅ Complete/Done
- ⏳ In Progress  
- ❌ Not Done/Blocked
- 🔄 Needs Review
- 📝 Draft/Notes

### Priority & Importance
- 🔥 Urgent/High Priority
- ⚡ Quick Win
- 💡 Idea/Suggestion
- ⚠️ Warning/Caution
- 🎯 Goal/Target

### Team & Communication
- 👥 Team/People
- 💬 Communication
- 📞 Meeting/Call
- 📧 Email
- 💻 Technical/Development

### Process & Methods
- 🔄 Process/Workflow
- 📋 Checklist/Tasks
- 📊 Metrics/Data
- 🛠️ Tools
- 📚 Documentation

## 📖 Common Patterns for Team Documents

### Team Member Information
```markdown
## 👥 Team Members

| Name | Role | Responsibilities | Contact |
|------|------|------------------|---------|
| [Name] | [Role] | [Key responsibilities] | [Email/Slack] |
```

### Meeting Schedule
```markdown
## 📅 Meeting Schedule

- **Daily Standup:** 9:00 AM EST (Mon-Fri)
- **Sprint Planning:** Every 2 weeks, Monday 10:00 AM
- **Retrospective:** Every 2 weeks, Friday 3:00 PM
- **Team Lunch:** Fridays 12:00 PM (optional)
```

### Process Steps
```markdown
## 🔄 Our Code Review Process

1. **Create Pull Request**
   - [ ] Include clear description
   - [ ] Link to relevant ticket
   - [ ] Add appropriate reviewers

2. **Review Phase**
   - [ ] At least 2 approvals required
   - [ ] All automated checks pass
   - [ ] Address feedback comments

3. **Merge**
   - [ ] Squash commits for clean history
   - [ ] Update ticket status
   - [ ] Notify team in Slack
```

### Decision Records
```markdown
## 📝 Team Decision: [Topic]

**Date:** [Date]
**Participants:** [Who was involved]

### Background
[Why this decision was needed]

### Options Considered
1. **Option A:** [Description] - Pros: [X], Cons: [Y]
2. **Option B:** [Description] - Pros: [X], Cons: [Y]

### Decision
We chose **Option A** because [reasoning].

### Next Steps
- [ ] [Action item 1] - Owner: [Name] - Due: [Date]
- [ ] [Action item 2] - Owner: [Name] - Due: [Date]
```

## 🔧 Tools for Editing Markdown

### Recommended Editors
1. **Visual Studio Code** (Free)
   - Great markdown preview
   - Extensions for better formatting
   - Works on Windows, Mac, Linux

2. **GitHub Web Editor**
   - Edit directly in your browser
   - Instant preview
   - No installation needed

3. **Typora** (Paid, but user-friendly)
   - Live preview as you type
   - Very intuitive for beginners

### VS Code Extensions for Markdown
- **Markdown All in One** - Keyboard shortcuts and preview
- **Markdown Preview Enhanced** - Better preview features
- **markdownlint** - Helps catch formatting errors

## 🚨 Common Mistakes to Avoid

### 1. Forgetting Blank Lines
```markdown
❌ Wrong:
## Header
This paragraph is too close to the header.

✅ Correct:
## Header

This paragraph has proper spacing.
```

### 2. Table Formatting Issues
```markdown
❌ Wrong (missing spaces):
|Name|Role|Email|
|---|---|---|

✅ Correct (properly spaced):
| Name | Role | Email |
|------|------|-------|
```

### 3. Link Formatting
```markdown
❌ Wrong:
[Click here] (https://example.com)

✅ Correct:
[Click here](https://example.com)
```

### 4. List Indentation
```markdown
❌ Wrong:
- Item 1
- Sub-item (not properly indented)

✅ Correct:
- Item 1
  - Sub-item (2 spaces or 1 tab)
```

## 🎓 Practice Exercise

Try editing this template:

```markdown
# My Team's Communication Plan

## Team Members
| Name | Role | Preferred Contact |
|------|------|-------------------|
| [Your name] | [Your role] | [Your email] |

## Our Communication Rules
- [ ] Check Slack within [X] hours
- [ ] Use email for [when?]
- [ ] Video calls for [what situations?]

## Meeting Schedule
- **Standup:** [When?]
- **Retrospective:** [When?]

---
**Last updated:** [Today's date] by [Your name]
```

## 🆘 Getting Help

### If Your Markdown Looks Wrong
1. **Check for missing blank lines** around headers and sections
2. **Verify table spacing** - pipes need spaces around them
3. **Look for unclosed formatting** - every `*` needs a matching `*`
4. **Use a preview tool** to see how it will look

### Useful Resources
- **Markdown Cheatsheet:** [https://www.markdownguide.org/cheat-sheet/](https://www.markdownguide.org/cheat-sheet/)
- **Live Markdown Editor:** [https://dillinger.io/](https://dillinger.io/)
- **GitHub Markdown Guide:** [https://guides.github.com/features/mastering-markdown/](https://guides.github.com/features/mastering-markdown/)

## ✅ Quick Reference

### Most Common Formatting
```markdown
# Header
**Bold**
*Italic*
- List item
1. Numbered item
[Link text](URL)
| Table | Header |
|-------|--------|
| Data  | Data   |
```

### Special Characters
- To show actual asterisks or other markdown characters, put a backslash before them: `\*`
- For line breaks, end a line with two spaces or use a blank line

---

*Remember: Markdown is meant to be simple! Don't worry about making it perfect - focus on clear communication with your team.*
