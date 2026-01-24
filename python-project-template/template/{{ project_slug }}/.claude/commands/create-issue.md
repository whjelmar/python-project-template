# Create GitHub Issue

Create a well-structured GitHub issue from a description.

## Input

$ARGUMENTS - Description of the issue or feature

## Process

1. **Analyze the Description**
   - Determine if this is a feature, bug, or refactor
   - Identify affected components
   - Estimate complexity

2. **Generate Issue Content**
   
   For **Features**:
   ```markdown
   ## Summary
   Brief description of the feature
   
   ## User Story
   As a [user type], I want to [action] so that [benefit]
   
   ## Acceptance Criteria
   - [ ] Criterion 1
   - [ ] Criterion 2
   
   ## Technical Notes
   - Implementation considerations
   - Affected components
   
   ## Dependencies
   - Related issues or PRs
   ```
   
   For **Bugs**:
   ```markdown
   ## Summary
   Brief description of the bug
   
   ## Steps to Reproduce
   1. Step 1
   2. Step 2
   
   ## Expected Behavior
   What should happen
   
   ## Actual Behavior
   What actually happens
   
   ## Environment
   - Python version:
   - OS:
   - Dependencies:
   
   ## Possible Fix
   If you have ideas
   ```
   
   For **Refactors**:
   ```markdown
   ## Summary
   What needs refactoring and why
   
   ## Current State
   Description of current implementation
   
   ## Proposed Changes
   - Change 1
   - Change 2
   
   ## Benefits
   - Benefit 1
   - Benefit 2
   
   ## Risks
   - Risk 1
   ```

3. **Create Issue via GitHub CLI**
   ```bash
   gh issue create --title "Title" --body "Body" --label "label"
   ```

## Labels

- `feature` - New functionality
- `bug` - Something isn't working
- `refactor` - Code improvement
- `docs` - Documentation
- `test` - Testing related
- `p0` - Critical priority
- `p1` - High priority
- `p2` - Medium priority
