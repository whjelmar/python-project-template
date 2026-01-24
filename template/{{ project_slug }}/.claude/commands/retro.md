# Session Retrospective

Review the current development session and prepare for handoff.

## Tasks

1. **Review Session Accomplishments**
   - List all changes made during this session
   - Identify completed tasks
   - Note any partial work

2. **Assess What Went Well**
   - Successful approaches or patterns
   - Efficient solutions found
   - Good decisions made

3. **Identify Improvements**
   - Challenges encountered
   - Things that could be done better
   - Technical debt introduced

4. **Update Documentation**
   - Run `/update-docs` to update all documentation
   - Ensure PROJECT-STATUS.md reflects current state
   - Update "Where We Left Off" section with specific details

5. **Create ADRs if Needed**
   - Document any significant architectural decisions
   - Record the context and rationale

6. **Prepare Next Session**
   - List recommended next steps
   - Note any blockers that need resolution
   - Identify dependencies or questions

## Output Format

```markdown
## Session Retrospective - [Date]

### Accomplished
- [x] Task 1
- [x] Task 2

### What Went Well
- Item 1
- Item 2

### Could Improve
- Item 1
- Item 2

### Technical Debt
- Item 1 (priority: low/medium/high)

### Next Session Should
1. First priority
2. Second priority
3. Third priority

### Blockers/Questions
- Question 1
- Blocker 1
```

## Commit Message

If there are uncommitted changes, suggest an appropriate commit message following conventional commits format.
