# Production Code Folder

## Purpose
Contains the actual production application code - the "real" move-in inspection form.

## Current Status
⚠️ **PRODUCTION CODE IS BROKEN** ⚠️

### Known Issues (per handoff doc):
1. Export button workflow broken
2. Print Email button states incorrect
3. Text-only exports don't work
4. Multiple export cycles fail
5. Missing ZIP creation functionality
6. Missing photo hash ID extensibility

### What's In Here:
- `BaselineForm_Move_In.html` - Original production form (currently saved)

### What Needs to Happen:
Once test chassis fixes are validated:
1. Apply Module 2 fixes (from V10 chassis)
2. Apply Module 3 enhancements (from Module 3.1 chassis)
3. Refactor for modularity (remove spaghetti code)
4. Implement spine/bus architecture for module integration
5. Add ZIP creation
6. Add photo hash IDs

## Development Approach
**DO NOT edit production code directly yet.**
Work in test chassis first, validate there, then apply proven fixes here.
