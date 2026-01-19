# Best Practices for AI - Project Guide

This repository contains curated best practices for AI coding assistants when working with popular packages and libraries.

## Purpose

AI assistants often lack up-to-date or nuanced knowledge of specific libraries. These best practices files provide:
- Critical rules that prevent common mistakes
- Idiomatic patterns for the library
- Performance optimization guidance
- Quick reference for common operations

## Creating a New Best Practices Folder

### 1. Gather Source Documentation

Clone or download the official documentation for the library:
```
sources/<library-name>/docs/
```

Focus on:
- Getting started guides
- API reference
- Performance documentation
- Troubleshooting/FAQ pages
- Migration guides (for breaking changes)

### 2. Create Folder Structure

```
<library-name>/
├── CLAUDE.md                           # Main entry point
├── sources.md                          # Links to source documentation
├── .cursor/rules/<library-name>.mdc    # Cursor rules file
├── .github/copilot-instructions.md     # GitHub Copilot instructions
└── .rules/
    ├── 01-setup-and-basics.md
    ├── 02-<topic>.md
    ├── ...
    └── XX-common-errors.md
```

### 3. Content Guidelines

#### CLAUDE.md (Main Entry Point)
- Quick reference with minimal working example
- Critical rules (10-15 most important points)
- Table linking to detailed `.rules/` files
- Common patterns with code snippets
- Common errors table with fixes

#### .rules/ Files Should Cover

**Required Topics:**

1. **Operating Model** - How the library fundamentally works
   - Core concepts and mental model
   - Data flow / lifecycle
   - Key abstractions
   - What runs where (threads, processes, etc.)

2. **Setup and Basics** - Getting started correctly
   - Installation
   - Minimal working example
   - Project structure conventions
   - Entry points

3. **Performance and Optimization** - Critical for production
   - Common performance pitfalls
   - Optimization techniques
   - Profiling tools
   - Memory management
   - Build/bundle optimization

4. **Common Errors and Troubleshooting** - Save debugging time
   - Error messages with solutions
   - Common mistakes
   - Debugging steps

**Additional Topics (as relevant):**
- Styling/theming
- State management
- Navigation/routing
- TypeScript integration
- Testing
- Accessibility
- Platform-specific concerns
- Security considerations

#### .cursor/rules/ and .github/copilot-instructions.md
- Condensed version of the most critical rules
- Focus on patterns that are easily copied
- Keep concise - these are inline references

### 4. Writing Style

- **Be prescriptive** - "Do X" not "You might consider X"
- **Show code** - Examples are more useful than descriptions
- **Explain why** - Briefly note the consequence of ignoring a rule
- **Stay current** - Note version-specific behavior
- **Be concise** - AI context windows are limited

### 5. What to Include

**Do include:**
- Behavior that differs from similar libraries/web standards
- Default values that surprise developers
- Performance-critical patterns
- Type definitions for TypeScript
- Platform-specific differences
- Breaking changes from recent versions

**Don't include:**
- Basic programming concepts
- Obvious patterns that match intuition
- Exhaustive API documentation (link to official docs)
- Subjective style preferences

## Example Process

For React Native, the process was:

1. Read key docs: getting-started, performance, components, animations
2. Identified critical differences from web React (flexbox defaults, text wrapping)
3. Documented performance patterns (FlatList, native driver, release builds)
4. Created troubleshooting guide from common GitHub issues
5. Structured into logical topic files
6. Created condensed versions for Cursor/Copilot

## Sources

Create `sources.md` with the URL to the source documentation:
```markdown
https://github.com/<org>/<repo>/tree/main/docs
```

## Testing

Before finalizing, verify:
- [ ] Code examples compile/run
- [ ] Critical rules actually prevent common mistakes
- [ ] Performance tips are measurable
- [ ] Error messages match current library version
