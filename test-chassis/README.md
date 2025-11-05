# Test Chassis Folder

## Purpose
Isolated testing environments for validating fixes before applying to production code.
Think of these as "proof of concept" versions where features are built and tested safely.

## Structure

### `/module-3.1/`
**ACTIVE DEVELOPMENT AREA**
- Module 3.1 chassis developed with Gemini
- Contains: StateManager, PhotoProcessor, ManifestEngine, character limiting, URL fields
- Phases 3.1 + 3.2 complete
- **Next target: Phase 3.3 (ZIP creation)**
- Drop your Gemini-developed Module 3.1 file here

### `/archive/`
- V10 chassis (Module 2 only - if you want to save it)
- Older test versions
- Historical reference

## Why Test Chassis?
1. **No production risk** - test fixes in isolation
2. **Modular development** - build one module at a time
3. **Easy validation** - test buttons/functions without breaking main app
4. **Refactoring target** - once proven, apply to production code

## Current Status
- **V10 (Module 2)**: Validated, export button workflow fixes proven
- **Module 3.1**: Built with Gemini, ready to extend with Phase 3.3+
- **Production**: Still has original bugs, needs chassis fixes applied
