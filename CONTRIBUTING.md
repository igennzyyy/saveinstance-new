# Contributing to UniversalSynSaveInstance

Thank you for your interest in contributing! This document provides guidelines and instructions for contributing to the project.

## Code of Conduct

- Be respectful and constructive
- Avoid spam and self-promotion
- Help others learn and grow
- Report issues responsibly
- Respect intellectual property

## How to Contribute

### Reporting Bugs

Before creating a bug report, please check existing issues to avoid duplicates.

**Include the following:**
```
- Executor name and version
- Roblox client version
- Game/Place ID (if applicable)
- Steps to reproduce the issue
- Expected behavior
- Actual behavior
- Error messages or logs
- Debug output (if available)
- Screenshots (if relevant)
```

### Suggesting Enhancements

**Include the following:**
```
- Clear description of the enhancement
- Motivation and use case
- Possible implementation details
- Alternative solutions considered
- Examples or mockups
```

### Pull Requests

1. **Fork the repository**
   ```bash
   git clone https://github.com/yourusername/saveinstance-new.git
   ```

2. **Create a feature branch**
   ```bash
   git checkout -b feature/YourFeatureName
   ```

3. **Make your changes**
   - Keep commits atomic and logical
   - Write clear commit messages
   - Follow the existing code style

4. **Test thoroughly**
   - Test on multiple executors if possible
   - Test on different Roblox client versions
   - Verify no regressions were introduced

5. **Update documentation**
   - Update README.md if needed
   - Update CHANGELOG.md
   - Add inline comments for complex logic

6. **Submit the pull request**
   - Link related issues
   - Provide clear description of changes
   - Be open to feedback and requested changes

## Development Setup

### Prerequisites
- A Roblox executor with script support
- Basic Lua/Luau knowledge
- Git for version control

### Project Structure
```
saveinstance-new/
├── saveinstance.luau          # Main script
├── README.md                   # User documentation
├── CHANGELOG.md                # Version history
├── LICENSE                     # MIT License
├── CONTRIBUTING.md             # This file
├── package.json                # Project metadata
└── .github/                    # GitHub configuration
```

### Code Style Guidelines

1. **Variable Naming**
   - Use camelCase for local variables
   - Use PascalCase for constants
   - Use descriptive names

2. **Comments**
   - Use `--` for single-line comments
   - Use `--[[]]` for multi-line comments
   - Comment complex logic and important sections
   - Use `-- * ` prefix for important notes

3. **Formatting**
   - Use tabs for indentation (as per Luau standard)
   - Keep lines reasonably short (under 120 characters preferred)
   - Use spaces around operators

4. **Error Handling**
   - Use `pcall` for potentially dangerous operations
   - Provide meaningful error messages
   - Handle edge cases gracefully

## Testing Checklist

Before submitting changes:

- [ ] Code runs without errors
- [ ] No new warnings introduced
- [ ] Backward compatibility maintained
- [ ] Tested on multiple executor types
- [ ] Documentation updated
- [ ] CHANGELOG.md updated
- [ ] No hardcoded debug values left
- [ ] Performance not negatively impacted

## Commit Message Guidelines

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes
- `refactor`: Code refactoring
- `perf`: Performance improvements
- `test`: Test additions/changes

**Example:**
```
feat(script-handling): add SaveOriginalScripts option

- Prioritize LinkedSource recovery
- Fallback to decompilation if needed
- Implement caching mechanism

Closes #123
```

## Areas for Contribution

### High Priority
- [ ] Bug fixes reported in issues
- [ ] Documentation improvements
- [ ] Executor compatibility enhancements
- [ ] Performance optimizations

### Medium Priority
- [ ] Additional test coverage
- [ ] Code refactoring
- [ ] New quality-of-life features
- [ ] Example scripts

### Lower Priority
- [ ] UI improvements
- [ ] Non-critical enhancements
- [ ] Experimental features

## Review Process

1. **Automated Checks**
   - Code review by maintainers
   - Basic functionality tests

2. **Manual Review**
   - Functionality verification
   - Code quality assessment
   - Documentation review

3. **Approval and Merge**
   - Changes approved by maintainers
   - Branch merged into main
   - Version bump if appropriate

## Getting Help

- **Discord**: [Community Server](https://discord.gg/wx4ThpAsmw)
- **GitHub Issues**: For bugs and features
- **Discussions**: For general questions

## Additional Resources

- [Roblox Documentation](https://create.roblox.com/docs)
- [Luau Language Reference](https://luau-lang.org/)
- [Git Documentation](https://git-scm.com/doc)

## Recognition

Contributors will be recognized in:
- CHANGELOG.md
- GitHub contributors page
- Release notes

Thank you for contributing to UniversalSynSaveInstance! 🎉
