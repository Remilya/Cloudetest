# CLAUDE.md - AI Assistant Guide for Cloudetest Repository

This document provides comprehensive guidance for AI assistants working with the Cloudetest repository.

## Repository Overview

**Repository**: Cloudetest
**Status**: New repository (currently empty)
**Purpose**: [To be defined as project develops]

---

## Codebase Structure

Currently, this is a new repository with no existing codebase. As the project develops, this section will document:

- Directory structure and organization
- Module hierarchy
- Key entry points
- Configuration file locations

### Recommended Project Structure

When code is added, consider organizing with these common patterns:

```
/
├── src/                  # Source code
├── tests/               # Test files
├── docs/                # Documentation
├── config/              # Configuration files
├── scripts/             # Build and utility scripts
├── .github/             # GitHub workflows and templates
├── README.md            # Project overview
├── CLAUDE.md           # This file - AI assistant guide
└── package.json        # Dependencies (if Node.js)
```

---

## Development Workflows

### Git Branching Strategy

**Current Branch**: `claude/claude-md-mhze2djwcpsf4nd8-01LfzHRfzAwQTZVHnX7N96Ur`

#### Branch Naming Conventions
- `main` / `master` - Production-ready code
- `develop` - Integration branch for features
- `feature/[name]` - New features
- `bugfix/[name]` - Bug fixes
- `claude/[session-id]` - AI assistant work branches

#### Git Workflow
1. **Always develop on the designated Claude branch**
2. **Commit frequently** with clear, descriptive messages
3. **Push changes** when work is complete
4. **Create PRs** for human review before merging to main

### Commit Message Conventions

Follow conventional commit format:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types**:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, no logic change)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks
- `perf`: Performance improvements

**Examples**:
```
feat(auth): add user authentication module
fix(api): resolve timeout issue in API calls
docs(readme): update installation instructions
```

### Code Review Checklist

Before pushing changes:
- [ ] Code follows project style guidelines
- [ ] All tests pass
- [ ] New features have tests
- [ ] Documentation is updated
- [ ] No sensitive data (keys, passwords) committed
- [ ] Dependencies are properly declared
- [ ] No debugging code or console logs remain

---

## Key Conventions and Standards

### Code Style

To be defined based on project language. Common principles:

- **Consistency**: Follow existing patterns
- **Clarity**: Write self-documenting code
- **Comments**: Explain "why", not "what"
- **DRY**: Don't Repeat Yourself
- **SOLID**: Follow SOLID principles for OOP

### File Organization

- Keep files focused and single-purpose
- Use meaningful, descriptive names
- Group related functionality
- Limit file size (consider splitting if >500 lines)

### Testing Strategy

Implement comprehensive testing:

- **Unit Tests**: Test individual functions/methods
- **Integration Tests**: Test component interactions
- **E2E Tests**: Test complete user workflows
- **Coverage Goal**: Aim for >80% code coverage

### Error Handling

- Always handle errors gracefully
- Log errors with sufficient context
- Never expose sensitive information in errors
- Provide meaningful error messages

### Security Considerations

⚠️ **Critical Security Rules**:

- **NEVER** commit secrets, API keys, or passwords
- **ALWAYS** validate and sanitize user input
- **PREVENT** SQL injection, XSS, CSRF attacks
- **USE** environment variables for configuration
- **IMPLEMENT** proper authentication/authorization
- **KEEP** dependencies updated for security patches

---

## AI Assistant Guidelines

### When Working on This Repository

1. **Understand Before Changing**
   - Read relevant code before modifications
   - Understand the context and dependencies
   - Ask clarifying questions if requirements are unclear

2. **Plan Complex Tasks**
   - Use TodoWrite to break down large tasks
   - Track progress systematically
   - Mark tasks complete as you finish them

3. **Make Targeted Changes**
   - Modify only what's necessary
   - Preserve existing functionality
   - Avoid unnecessary refactoring

4. **Test Your Changes**
   - Run existing tests after modifications
   - Add tests for new functionality
   - Verify nothing breaks

5. **Document Your Work**
   - Update relevant documentation
   - Add comments for complex logic
   - Update CLAUDE.md if you discover new patterns

### Tool Usage Preferences

- **File Search**: Use Task tool with Explore agent for open-ended searches
- **Reading Files**: Use Read tool, not `cat`
- **Editing Files**: Use Edit tool, not `sed/awk`
- **Creating Files**: Use Write tool, not `echo >` or heredocs
- **Searching Code**: Use Grep tool, not `grep` command
- **Finding Files**: Use Glob tool, not `find` or `ls`

### Communication Style

- Be concise and technical
- Focus on facts, not superlatives
- No emojis unless requested
- Provide file paths with line numbers: `file.js:42`
- Disagree respectfully when necessary

---

## Common Tasks and Patterns

### Adding a New Feature

1. Create/checkout appropriate branch
2. Plan implementation with TodoWrite
3. Write tests first (TDD approach)
4. Implement feature
5. Run tests and verify
6. Update documentation
7. Commit with descriptive message
8. Push changes

### Debugging Issues

1. Reproduce the issue
2. Add logging/debugging output
3. Identify root cause
4. Write test to verify bug
5. Fix the issue
6. Verify test passes
7. Remove debug code
8. Commit fix

### Refactoring Code

1. Ensure tests exist and pass
2. Make incremental changes
3. Run tests after each change
4. Keep commits small and focused
5. Document significant changes

---

## Project-Specific Notes

### Technology Stack

*To be updated as project develops*

Current stack:
- Git version control
- [Language/Framework TBD]
- [Build tools TBD]
- [Testing framework TBD]

### Dependencies

*To be updated when dependencies are added*

### Build and Run Instructions

*To be updated with actual commands*

```bash
# Install dependencies
[TBD]

# Run development server
[TBD]

# Run tests
[TBD]

# Build for production
[TBD]
```

### Environment Variables

*To be updated when environment configuration is needed*

Create a `.env` file (never commit this):
```
# Example
API_KEY=your_key_here
DATABASE_URL=your_db_url
```

---

## Troubleshooting

### Common Issues

*To be updated as common issues are discovered*

### Getting Help

- Check documentation in `/docs`
- Review existing issues
- Ask repository maintainers
- Refer to framework/language docs

---

## Maintenance and Updates

### Updating This Document

This CLAUDE.md should be updated when:
- Project structure changes significantly
- New conventions are established
- Common patterns emerge
- Dependencies or tools change
- New workflows are adopted

**Last Updated**: 2025-11-14
**Last Updated By**: AI Assistant
**Version**: 1.0.0

---

## Resources

### External Documentation

*Links to relevant documentation as project develops*

### Related Repositories

*Links to related projects or dependencies*

---

## Appendix

### Glossary

*Technical terms and project-specific terminology*

### FAQ

**Q: Where should I start when working on this repository?**
A: Start by reading this CLAUDE.md, then explore the codebase structure. Check README.md for project overview.

**Q: What if I need to make a breaking change?**
A: Always discuss breaking changes before implementation. Update documentation and version numbers appropriately.

**Q: How do I handle merge conflicts?**
A: Carefully review both versions, test thoroughly after resolution, and seek clarification if the intent is unclear.

---

*This document is a living guide and should evolve with the project.*
