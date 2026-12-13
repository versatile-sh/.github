# Contributing to Versatile repositories

This is the default for every `versatile-sh` repository that has no `CONTRIBUTING.md` of its own. A repository that has one follows its own: it names the real build, test and check commands and the areas it protects. By taking part you agree to the [Code of Conduct](CODE_OF_CONDUCT.md).

## Pull requests

Open the pull request against `main` from a feature branch. It is merged with a merge commit, carries at most two commits and closes exactly one issue (`Closes #N`). The maintainers listed in the repository `CODEOWNERS` merge their own pull requests once the checks are green and the change is proven; they do not review each other.

## Outside contributors

1. **Issue first.** Open an issue and wait until a maintainer labels it `status: ready`. A pull request for an issue that is not `status: ready` is closed with a pointer back to the issue. Typo and docs-only fixes are exempt.
2. **Open the pull request** with the outside template of the repository (add `?template=outside.md` to the compare URL).
3. **Evidence.** State the intention (the problem, for whom, what the change guarantees), how the change was found (where you looked, why, the decision and the alternatives you rejected with the numbers that rejected them) and the proof: a test that fails before and passes after, and output identical to before except where intended. A claim about speed or memory also carries the command, the machine, at least 10 runs on both sides, and wall time, CPU and peak memory before and after.
4. **Review.** A maintainer reviews before merge, and every comment is acted on or answered. A pull request without proof, or without a reply for 14 days after a maintainer asked for one, is closed; it can be reopened when the proof is there.

Workflow, template, ownership and tool-script changes (`.github/`, `tools/`) change only when an accepted issue names them.

## AI assistance

Disclose any AI assistance in the pull request: the tool, which parts, and that you verified every line. You are responsible for everything you submit. The Intention and How this was found sections are written by you, not by a model. A pull request that reads as autonomous or unreviewed AI output is closed, and repeated cases lose the right to contribute. Maintainer replies follow the [saved replies](SAVED_REPLIES.md).

## Security

Do not open a public issue for a vulnerability; follow [SECURITY.md](SECURITY.md).
