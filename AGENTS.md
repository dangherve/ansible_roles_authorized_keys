# Development instructions

## General
- Prioritize simplicity and maintainability.
- Avoid unnecessary abstractions.
- Do not introduce unrelated modifications.
- Use the chatgpt branch for assistant changes.

## Ansible
- Use short module names instead of FQCN.
- Prefer native Ansible filters.
- Use relative import paths.
- Avoid unnecessary compatibility layers.
- Prefer descriptive variable names.
- Document configurable variables in defaults/main.yml.

## Workflow
- Separate bugs from optional improvements.
- Number suggestions for easy discussion.
- Implement approved modifications only.
- Review Git diffs before full repository analysis.
- Update documentation when behavior changes.
- Run relevant tests before reporting completion.
- Report any remaining issues.
- work on chatgpt branch only. create it if necesary if you could ask me if you can not
