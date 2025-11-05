# PhotoMoveIn Project

California Move-In Photo Inspection Form - AB 2801 Compliant

## Project Structure

```
/docs/                      # Documentation, handoffs, goals, problems
  /handoffs/               # Engineering handoff documents
  /project-goals/          # Project objectives and requirements
  /problems-encountered/   # Issues, bugs, lessons learned

/test-chassis/             # Isolated testing environments
  /module-3.1/            # Active: Gemini-developed Module 3.1
  /archive/               # V10 and older versions

/production/              # Production application code
  BaselineForm_Move_In.html  # Current production form (BROKEN)

/shared-resources/        # Shared utilities, styles, libraries
```

## Quick Start

**For Development:**
1. Drop Module 3.1 chassis code into `/test-chassis/module-3.1/`
2. Work on extensions there (Phase 3.3+)
3. Test and validate
4. Apply proven fixes to production

## Current Status
- Production code: Has known bugs
- Test chassis: Module 3.1 ready for Phase 3.3 (ZIP creation)
