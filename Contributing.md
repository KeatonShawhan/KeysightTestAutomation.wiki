# Contributing

Community contributions welcome for bug fixes, features, and documentation improvements.

## Setup

1. Fork the repository
2. Clone your fork:
   ```bash
   git clone https://github.com/<username>/KeysightTestAutomation.git
   ```
3. Set up ≥2 Raspberry Pis with the bootstrap script
4. Create feature branch: `git checkout -b feat/my-change`

## Contribution Types

**Bug Reports:** Include reproduction steps, environment details, and relevant logs

**Feature Requests:** Describe the problem, proposed solution, and use cases

**Code:** New scenarios, playbooks, metrics improvements, or bug fixes

**Documentation:** Fix typos, clarify instructions, add examples

## Development Guidelines

**Bash Scripts:**
- Use `#!/usr/bin/env bash` and `set -euo pipefail`
- Quote variables and provide error handling
- Integrate with `metric_tools.sh` for scenarios

**Ansible Playbooks:**
- Follow existing async + git-management patterns
- Use variables instead of hard-coded paths
- Include task names and error handling

**New Scenarios:**
1. Add script to `test-scripts/`
2. Create matching Ansible playbook
3. Update documentation
4. Test on multiple Pis

## Testing

- Run existing scenarios to ensure no regressions
- Test new features on physical hardware
- Verify playbooks across different environments

## Security

- Never commit secrets or tokens
- Use Ansible Vault for sensitive data
- Add secret files to `.gitignore`

## Pull Requests

- Make focused commits with clear messages
- Reference issues (`Fixes #123`)
- Update documentation as needed
- Test thoroughly before submitting

## Code Style

- Consistent indentation and naming
- Descriptive commit messages
- Clear, concise documentation
- Error handling and logging

## Support

Check documentation first, then use GitHub Issues for bugs and GitHub Discussions for questions.

By contributing, you agree your work will be released under the project's license.