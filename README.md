# RSpec Report

A GitHub Action that report RSpec failure.

## Usage:

Reported in Job Summary (and as a pull request comment when `comment` is
enabled).

The report lists every failed example up front in a single code block
(`spec/foo_spec.rb:37 description`), so you can grasp the failures at a glance
and copy them easily. All failures are then collected into a single `Details`
block, each with a linked heading, the original failure message (kept as-is)
and, when available, the project-local backtrace lines (gem / Ruby internals are
excluded; omitted when none are found). Up to 20 examples are listed; any
remainder is summarized as `... and N more failures`.

![Demo](https://i.gyazo.com/719266d3b7fda14b6291a4b1617fd4d8.png)

### Inputs

See [action.yml](action.yml)

| Name             | Description                                                | Default                        | Required |
| ---------------- | ---------------------------------------------------------- | ------------------------------ | -------- |
| `json-path`      | Path to RSpec result json file. (Support for glob pattern) |                                | yes      |
| `token`          | GITHUB_TOKEN                                               | `${{ github.token }}`          | no       |
| `title`          | Summary title                                              | `# :cold_sweat: RSpec failure` | no       |
| `hideFooterLink` | Hide footer link                                           | `false`                        | no       |
| `comment`        | Set this if want to comment report to pull request         | `true`                         | no       |
| `profileTitle`   | Title for the slowest examples comment                     | `# Slowest examples`           | no       |
| `profile`        | Set to `false` to disable the slowest examples comment     | `true`                         | no       |
| `artifact`       | Set to `true` to publish an HTML report as a PR artifact   | `false`                        | no       |
| `artifactName`   | Name of the PR artifact                                    | `rspec-report`                 | no       |

### Requirements

- Node.js 22 or later must be available on the runner (GitHub-hosted ubuntu
  runners satisfy this).
- To post the pull request comment, the workflow (or job) needs
  `permissions: pull-requests: write`. This matters especially for Dependabot
  pull requests, whose `GITHUB_TOKEN` is read-only unless granted explicitly:

  ```yaml
  permissions:
    contents: read
    pull-requests: write
  ```

### PR artifact (preview)

With `artifact: 'true'`, the action also publishes an HTML report (summary,
failures and slowest examples) as a pull request artifact, using `gh` and the
pinned [gh-pr-artifact](https://github.com/github/gh-pr-artifact) extension
installed on the runner.

- The workflow (or job) needs `permissions: pull-requests: write`, the same
  permission as the pull request comment (see Requirements above).
- Viewers must enable the pull request artifacts feature preview on GitHub to
  see the report.
- When calling the action multiple times for the same pull request, give each
  call a distinct `artifactName`; otherwise they overwrite each other.
- The report includes up to 200 failures plus the slowest examples (omitted
  when `profile` is `false`), and is published on success too.

### Upgrading from v8

Pull request comments are now managed by
[marocchino/sticky-pull-request-comment](https://github.com/marocchino/sticky-pull-request-comment)
using hidden headers. Comments created by v8 are not updated or deleted
automatically; the first v9 run creates new comments (you may delete the old
ones by hand).

## Example

```yaml
name: Build
on:
  pull_request:

jobs:
  rspec:
    steps:
      # setup...

      - name: Test
        run: bundle exec rspec -f j -o tmp/rspec_results.json -f p

      - name: RSpec Report
        uses: SonicGarden/rspec-report-action@v9
        with:
          json-path: tmp/rspec_results.json
        if: always()
```

## Parallel Test Example

```yaml
name: Build
on:
  pull_request:

jobs:
  rspec:
    strategy:
      fail-fast: false
      matrix:
        ci_node_index: [0, 1]
        ci_node_total: [2]
    steps:
      # setup...

      # Recommend using `r7kamura/split-tests-by-timings`.
      - id: split-tests
        run: |
          PATHS=$(
            find spec -type f -name '*_spec.rb' | \
              xargs wc -l | \
              head -n -1 | \
              sort -n | \
              awk -v node=${{ matrix.ci_node_index }} -v total=${{ matrix.ci_node_total }} 'NR % total == node {print $2}' | \
              tr '\n' ' '
          )
          echo "paths=$PATHS" >> "$GITHUB_OUTPUT"
        shell: bash

      - name: Test
        run: |
          bundle exec rspec \
            -f j -o tmp/json-reports/rspec_results-${{ matrix.ci_node_index }}.json \
            -f p \
            ${{ steps.split-tests.outputs.paths }}
      - uses: actions/upload-artifact@v4
        with:
          if-no-files-found: error
          name: json-reports-${{ matrix.ci_node_index }}
          path: tmp/json-reports
        if: always()

  report-rspec:
    needs: rspec
    if: always()
    steps:
      - name: Download all rspec results
        uses: actions/download-artifact@v4
        with:
          pattern: json-reports-*
          path: /tmp/json-reports
          merge-multiple: true
      - name: RSpec Report
        uses: SonicGarden/rspec-report-action@v9
        with:
          json-path: /tmp/json-reports/rspec_results-*.json
```
