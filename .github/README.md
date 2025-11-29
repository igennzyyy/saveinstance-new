# GitHub Configuration

This folder contains GitHub-specific configuration files for the UniversalSynSaveInstance project.

## Contents

### `workflows/code-quality.yml`
Automated CI/CD workflow that:
- Runs on push to main/develop branches
- Runs on pull requests
- Performs syntax validation
- Verifies documentation files
- Checks for sensitive information
- Validates configuration files

## Adding Workflows

To add new workflows:

1. Create a new `.yml` file in this directory
2. Follow GitHub Actions syntax
3. Reference: https://docs.github.com/en/actions

## Documentation

For complete documentation, see:
- Main README: `../README.md`
- Contributing Guide: `../CONTRIBUTING.md`
- Installation: `../INSTALLATION.md`
