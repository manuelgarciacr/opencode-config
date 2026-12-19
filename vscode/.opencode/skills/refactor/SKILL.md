---
name: refactor
description: Use when refactoring code across any language or project. Provides general refactoring guidance applicable to multiple codebases.
---

# Refactor (General)

## When to use
- When improving code structure, readability, or maintainability
- When renaming symbols or changing behavior across multiple languages
- When applying consistent patterns across different projects

## Workflow

### 1. Understand the Code
- Read the full file and identify all usages
- Determine the public API and internal implementation
- Note any language-specific conventions or patterns

### 2. Plan the Refactor
- Define the new structure or signatures
- Plan any necessary updates to dependent code
- Consider side effects and migration paths

### 3. Execute the Changes
- Make targeted, coherent changes
- Preserve existing behavior unless explicitly changed
- One responsibility per function/method

### 4. Verify
- Run language-specific tests
- Check for compilation errors
- Ensure no regressions introduced

## Language Patterns
- Follow language-specific best practices
- Maintain consistent naming conventions
- Preserve license headers and formatting rules
- Update documentation and comments to match new signatures

## Checklist
- [ ] Code structure improved or simplified
- [ ] No unintended behavior changes
- [ ] Tests pass
- [ ] Formatting and style conventions respected
- [ ] Documentation updated
