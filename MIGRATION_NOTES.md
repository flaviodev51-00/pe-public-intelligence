# Migration Notes

## Repositories

- Original repository: https://github.com/flavioalves1919-cell/PE-Inteligncia-0-0
- English portfolio repository: https://github.com/flaviodev51-00/pe-public-intelligence

The original repository has not been modified or deleted.

## Migration details

This repository contains a copy of the source project's tracked files, with an English README and English migration notes. The source integration provided read-only access, so this was performed as a file-by-file content migration.

**Git history note:** this is not a mirror or ownership transfer. The original commit graph, tags, and branches were not copied. The destination has a new commit history. To preserve the complete Git history, run a local mirror clone and mirror push with credentials that have write permission to both repositories.

## Language and compatibility

The README and this migration note are in English. Existing directory names, Python module names, command-line arguments, SQL filenames, database identifiers, and API route paths are retained to avoid breaking imports, database contracts, pipeline commands, and tests.

Code comments, log messages, test names, and internal identifiers may still contain Portuguese. Translating these safely requires a dedicated refactoring pass followed by automated tests and API/database compatibility checks.

## Test status

The original README records a previous test run with 65 passed, 0 failures, 0 errors, and 1 warning in 6.16 seconds. This is a historical result from the source repository, not a fresh test execution on the destination.

## Security

Never commit a real `.env` file or credentials. Use `.env.example` as a template and keep secrets outside version control.
