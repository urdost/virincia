# CLAUDE.md - AI Assistant Guide for Virincia

> **Last Updated**: 2025-11-17
> **Repository**: virincia
> **Purpose**: Development code for different internal projects

---

## Table of Contents

1. [Repository Overview](#repository-overview)
2. [Repository Structure](#repository-structure)
3. [Development Workflows](#development-workflows)
4. [Coding Conventions](#coding-conventions)
5. [Git Workflow](#git-workflow)
6. [AI Assistant Guidelines](#ai-assistant-guidelines)
7. [Common Tasks](#common-tasks)
8. [Best Practices](#best-practices)

---

## Repository Overview

### Purpose
This repository serves as a central location for development code for various internal projects. It functions as a monorepo structure where different projects can coexist and share common infrastructure, tooling, and conventions.

### Current State
- **Stage**: Initial setup
- **Structure**: Minimal (currently contains only README.md)
- **Type**: Monorepo for internal projects
- **Primary Branch**: main (or master)

### Key Characteristics
- Multi-project repository
- Shared development infrastructure
- Internal-facing codebase
- Collaborative development environment

---

## Repository Structure

### Current Structure
```
virincia/
├── .git/                 # Git metadata
├── README.md            # Repository overview
└── CLAUDE.md            # This file - AI assistant guide
```

### Recommended Future Structure
As the repository grows, consider organizing projects as follows:

```
virincia/
├── .git/
├── .github/             # GitHub workflows and templates
│   └── workflows/       # CI/CD configurations
├── docs/                # Shared documentation
├── scripts/             # Shared utility scripts
├── tools/               # Shared development tools
├── projects/            # Individual project directories
│   ├── project-a/
│   ├── project-b/
│   └── project-c/
├── shared/              # Shared code/libraries
│   ├── common/
│   └── utils/
├── .gitignore           # Git ignore patterns
├── README.md            # Repository overview
└── CLAUDE.md            # This file
```

---

## Development Workflows

### Setting Up a New Project

When adding a new project to this repository:

1. **Create Project Directory**
   ```bash
   mkdir -p projects/[project-name]
   cd projects/[project-name]
   ```

2. **Initialize Project Structure**
   - Add appropriate configuration files (package.json, requirements.txt, etc.)
   - Create src/ directory for source code
   - Add tests/ directory for test files
   - Include project-specific README.md

3. **Update Root Documentation**
   - Update main README.md to list the new project
   - Add project-specific documentation in docs/

### Development Cycle

1. **Create Feature Branch**
   ```bash
   git checkout -b feature/[feature-name]
   ```

2. **Develop & Test**
   - Write code following project conventions
   - Add/update tests
   - Run local tests before committing

3. **Commit Changes**
   - Write clear, descriptive commit messages
   - Follow conventional commit format (see below)

4. **Push & Review**
   ```bash
   git push -u origin [branch-name]
   ```

---

## Coding Conventions

### General Principles

1. **Code Quality**
   - Write self-documenting code with clear variable/function names
   - Add comments for complex logic
   - Keep functions small and focused
   - Follow DRY (Don't Repeat Yourself) principle

2. **Security**
   - Never commit secrets, API keys, or credentials
   - Use environment variables for sensitive data
   - Validate all inputs
   - Follow security best practices (OWASP Top 10)

3. **Testing**
   - Write tests for new features
   - Maintain or improve test coverage
   - Run tests before committing

### Language-Specific Guidelines

These should be established as projects are added. Common patterns:

- **JavaScript/TypeScript**: Use ESLint/Prettier, follow Airbnb style guide
- **Python**: Follow PEP 8, use Black formatter
- **Go**: Follow Go conventions, use gofmt
- **Rust**: Follow Rust conventions, use rustfmt

### File Organization

- **Source files**: Place in `src/` or equivalent directory
- **Tests**: Colocate with source or in separate `tests/` directory
- **Configuration**: Keep in project root or dedicated `config/` directory
- **Documentation**: Store in `docs/` directory

---

## Git Workflow

### Branch Naming Conventions

- **Feature branches**: `feature/[feature-name]` or `feat/[feature-name]`
- **Bug fixes**: `fix/[bug-description]`
- **Hotfixes**: `hotfix/[issue]`
- **Refactoring**: `refactor/[description]`
- **Documentation**: `docs/[description]`
- **Claude AI branches**: `claude/[session-id]`

### Commit Message Format

Follow the Conventional Commits specification:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

**Example:**
```
feat(auth): add user authentication module

Implement JWT-based authentication with refresh tokens.
Includes login, logout, and token refresh endpoints.

Closes #123
```

### Branching Strategy

- **main/master**: Production-ready code
- **develop** (optional): Integration branch for features
- **feature branches**: Individual features or fixes
- **release branches** (if needed): Preparing releases

### Pull Request Guidelines

1. **Before Creating PR**
   - Ensure all tests pass
   - Update documentation
   - Review your own changes

2. **PR Description Should Include**
   - Summary of changes
   - Motivation and context
   - Testing performed
   - Related issues/tickets

3. **Review Process**
   - Address review comments promptly
   - Keep PRs focused and manageable in size
   - Squash commits if needed before merging

---

## AI Assistant Guidelines

### General Approach

When working in this repository as an AI assistant:

1. **Understand Context First**
   - Review existing code structure
   - Understand the specific project you're working on
   - Check for existing patterns and conventions

2. **Be Conservative**
   - Don't make unnecessary changes
   - Prefer editing existing files over creating new ones
   - Ask for clarification when requirements are ambiguous

3. **Maintain Consistency**
   - Follow existing code style
   - Use the same naming conventions
   - Match the project's architecture patterns

### File Operations

1. **Reading Files**
   - Always read files before editing
   - Use Read tool for specific files
   - Use Grep for searching content
   - Use Glob for finding files by pattern

2. **Editing Files**
   - Use Edit tool for modifications
   - Preserve existing formatting
   - Make minimal, targeted changes

3. **Creating Files**
   - Only create files when absolutely necessary
   - Follow project structure conventions
   - Include appropriate headers/imports

### Code Changes

1. **Security Considerations**
   - Never introduce security vulnerabilities
   - Validate all inputs
   - Avoid SQL injection, XSS, command injection
   - Don't commit secrets or credentials

2. **Testing**
   - Run existing tests after changes
   - Add tests for new functionality
   - Ensure changes don't break existing features

3. **Documentation**
   - Update README if adding new features
   - Add code comments for complex logic
   - Update CLAUDE.md when workflows change

### Git Operations

1. **Branch Management**
   - Work on feature branches (claude/[session-id])
   - Never push directly to main/master
   - Use descriptive branch names

2. **Commits**
   - Write clear, descriptive commit messages
   - Follow conventional commit format
   - Commit related changes together

3. **Pushing Changes**
   - Always use: `git push -u origin [branch-name]`
   - Branch names for AI work should start with 'claude/'
   - Retry on network errors (up to 4 times with exponential backoff)

### Multi-Project Repository Considerations

1. **Scope Awareness**
   - Identify which project(s) the task affects
   - Limit changes to relevant project directories
   - Consider cross-project impacts

2. **Shared Resources**
   - Be cautious when modifying shared code
   - Check for dependencies before changes
   - Document shared utility modifications

3. **Project Isolation**
   - Keep project-specific code within project boundaries
   - Use shared/ directory for truly common code
   - Avoid tight coupling between projects

---

## Common Tasks

### Adding a New Project

1. Create project directory in `projects/`
2. Initialize with appropriate structure
3. Add project README.md
4. Update root README.md
5. Add to .gitignore if needed
6. Commit with message: `feat: add [project-name] project`

### Adding Shared Utilities

1. Place in `shared/` directory
2. Document usage in shared/README.md
3. Add tests for shared code
4. Update projects that benefit from utility
5. Commit with message: `feat(shared): add [utility-name]`

### Updating Documentation

1. Edit relevant .md files
2. Ensure accuracy and clarity
3. Update table of contents if needed
4. Commit with message: `docs: update [description]`

### Running Tests

Project-specific test commands should be documented in each project's README. General pattern:

```bash
# JavaScript/Node
npm test

# Python
pytest

# Go
go test ./...

# Rust
cargo test
```

### Code Reviews

1. Read the entire change set
2. Check for security issues
3. Verify tests are included
4. Ensure documentation is updated
5. Provide constructive feedback

---

## Best Practices

### Code Quality

- **Readability**: Code is read more than written
- **Simplicity**: Prefer simple solutions
- **Consistency**: Follow existing patterns
- **Testing**: Test early, test often
- **Documentation**: Document why, not just what

### Security

- **Input Validation**: Validate all external input
- **Secret Management**: Use environment variables
- **Dependencies**: Keep dependencies updated
- **Least Privilege**: Grant minimum necessary permissions
- **Error Handling**: Don't leak sensitive information in errors

### Performance

- **Measure First**: Profile before optimizing
- **Cache Wisely**: Cache expensive operations
- **Lazy Loading**: Load resources as needed
- **Resource Cleanup**: Clean up resources properly

### Collaboration

- **Clear Communication**: Write clear commit messages and PR descriptions
- **Code Reviews**: Review code thoughtfully
- **Documentation**: Keep documentation up to date
- **Knowledge Sharing**: Share learnings with team

### Maintenance

- **Technical Debt**: Address it proactively
- **Refactoring**: Improve code continuously
- **Dependencies**: Keep dependencies updated
- **Monitoring**: Monitor applications in production

---

## Project-Specific Guidelines

As projects are added to this repository, document project-specific guidelines here or link to project-specific CLAUDE.md files:

### Example Format:

#### Project: [Project Name]
- **Location**: `projects/[project-name]/`
- **Language**: [Primary language]
- **Purpose**: [Brief description]
- **Key Commands**:
  - Build: `[command]`
  - Test: `[command]`
  - Run: `[command]`
- **Special Considerations**: [Any unique requirements]
- **Documentation**: See `projects/[project-name]/README.md`

---

## Troubleshooting

### Common Issues

1. **Git Push Failures**
   - Ensure branch name starts with 'claude/' for AI work
   - Check network connectivity
   - Verify branch is up to date
   - Try with retry logic (exponential backoff)

2. **Test Failures**
   - Check if changes broke existing functionality
   - Verify test environment is properly set up
   - Review test output for specific errors

3. **Merge Conflicts**
   - Pull latest changes from target branch
   - Resolve conflicts carefully
   - Test after resolution
   - Commit conflict resolution

---

## Resources

### Internal Resources
- Repository README: See README.md
- Project Documentation: See docs/ (when created)

### External Resources
- [Conventional Commits](https://www.conventionalcommits.org/)
- [Git Best Practices](https://git-scm.com/book/en/v2)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)

---

## Changelog

### 2025-11-17
- Initial creation of CLAUDE.md
- Established repository structure guidelines
- Defined development workflows
- Set coding conventions and best practices
- Documented AI assistant guidelines

---

## Contributing

When contributing to this repository:

1. Follow all guidelines in this document
2. Create feature branches for all changes
3. Write clear commit messages
4. Add/update tests as needed
5. Update documentation to reflect changes
6. Request review before merging

---

## Questions or Updates?

This document should evolve with the repository. If you find:
- Missing information
- Outdated guidelines
- Unclear instructions
- Better approaches

Please update this document and commit the changes with a clear description of what was improved.

---

**Note for AI Assistants**: This document is your primary reference for working in this repository. Always consult it before making changes, and keep it updated as the repository evolves.
