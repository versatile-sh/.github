The public profile of versatile.sh, and the community health defaults of the `versatile-sh` organisation.

`profile/` holds the organisation profile and its images. `CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`, `.github/ISSUE_TEMPLATE/` and `.github/PULL_REQUEST_TEMPLATE.md` are the defaults GitHub applies to a repository that has none of its own. `SAVED_REPLIES.md` is the one shared copy of the maintainer reply templates; repositories link to it.

GitHub inherits each file type separately and only when the repository lacks it, and never inherits workflows or `CODEOWNERS`. A repository therefore keeps its own copy of any file its own rules name.

Check before a change merges: `mise run check`.
