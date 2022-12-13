# Status

Proposed.

# Context

We want to emphasize solid testing. One of the tool to maintain this is to have visibility of the test coverage for each pull request opened.

With GitHub actions, this project may be used:  https://github.com/ArtiomTr/jest-coverage-report-action|

Some thoughts:
- we should probably use it only for the reporting, as the tests will always be run on each commit with our husky setup. Following this: https://github.com/ArtiomTr/jest-coverage-report-action#use-existing-test-reports, we should then have to add the `--coverage` to the `husky` config, and push the coverage folder to the repo so that the action reads from it and produces the report, instead of running the tests again. Does it sound wise? Do we have a policy about using other projects for out gh actions?
- so that we don't publish spammy comments to every push on a PR, we should probably use this approach: https://github.com/ArtiomTr/jest-coverage-report-action#pull-request-number. But it pulls in another GH action, [jwalton/gh-find-current-pr](https://github.com/jwalton/gh-find-current-pr). Should we do it another way?
- there are probably some files like `src/config.ts` we want to exclude from the reporting.

I personally think what would be **really** valuable is to detect missing coverage for the code added/edited in the PR. this means using the `--changedSince=name-of-current-branch` option as well (output in the other screenshot).  You can do access this name with ${{ github.ref_name }} in GitHub actions, but not sure how it would play with https://github.com/ArtiomTr/jest-coverage-report-action

Running this coverage on every commit might be slow, even if limited to the scope of the current PR. We might want to leverage the the `only-if-branch-match` option of `husky`, in this way, which should run the `husky` actions only on remote branches:

```json
{
  "husky": {
    "only_if_branch_match": "remote/*"
  }
}
```

### Expected outcome:
- on every PR, a comment is made reporting on the test coverage of the changes introduced
- a PR should not be merged if the coverage is < to the defined thresholds

### Unknowns:
- what are the thresholds we want to enforce?

# Decision

TBD. [Discussion here](https://github.com/aiven/klaw/discussions/315).

# Consequences

We gain visibility on our test coverage, a useful if flawed metric to monitor the health of the project. Additionally, not running the tests on every commit locally might be a net positive, as it could be a pain point as the codebase grows and tests take longer and longer to run.