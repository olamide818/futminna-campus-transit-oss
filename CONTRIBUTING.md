# Contributing

Please read the [Code of Conduct](CODE_OF_CONDUCT.md) first. For anything larger than a typo, open an issue before you start so we can agree on the approach.

## Branch naming

Branch from `main` using `<type>/<issue-number>-<short-description>`, in lowercase with hyphens.

| Type | Use for | Example |
| --- | --- | --- |
| `feat` | new behaviour | `feat/12-stop-search` |
| `fix` | bug fixes | `fix/18-wrong-departure-time` |
| `docs` | documentation | `docs/21-setup-steps` |
| `chore` | maintenance | `chore/25-update-tools` |

## Conventional Commits

Format: `<type>(<optional scope>): <description>`

- Types: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `build`, `ci`, `chore`.
- Write the description in the imperative ("add", not "added").
- Mark a breaking change with `!` after the type or scope, or with a `BREAKING CHANGE:` footer.

Examples:

- `feat(stops): add search by stop name`
- `fix(timetable): show times in West Africa Time`
- `feat(api)!: rename the route identifier field`

## Pull request criteria

A pull request is ready for review when:

- it does one thing and links its issue (`Closes #12`);
- its title follows Conventional Commits;
- it says what changed, why, and how to test it;
- existing checks pass and new behaviour is tested;
- related documentation is updated;
- it contains no passwords, keys or personal data.

It is merged after a maintainer approves it and all review comments are resolved.
