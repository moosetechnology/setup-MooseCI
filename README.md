# Setup MooseCI

A GitHub Action that runs a [MooseCI](https://github.com/moosetechnology/MooseCI) analysis on your project. It writes a report and uploads it as a GitHub Actions artifact.

## Usage

```yaml
name: MooseCI
on: [push, pull_request]
permissions:
  contents: read
  actions: write
  pull-requests: write
jobs:
  analyze:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: moosetechnology/setup-MooseCI@v1
        with:
          project-language: java
```

The `actions: write` permission is needed to upload the report artifact. The `pull-requests: write` permission is needed to comment the report link on pull requests.

## Example

A complete workflow example from this unofficial [tslearn pull request](https://github.com/tokyRT/tslearn/pull/2):

```yaml
name: Moose CI
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      actions: write
      pull-requests: write
    steps:
      - uses: actions/checkout@v4
      - uses: moosetechnology/setup-MooseCI@v1
        with:
          project-path: tslearn
          project-language: python
```

## Inputs

- `project-path`: the folder to analyze, relative to the workspace. Default: `.`
- `project-language` (required): language of the project to analyze. It selects the Docker image: `java` uses `ghcr.io/moosetechnology/moose-ci:<version>` (the base image, which includes Java), `python` uses `ghcr.io/moosetechnology/moose-ci:<version>-python`.
- `mooseci-version`: version of the MooseCI Docker images to use. Default: `v0.1.0`
- `comment-on-pr`: comment the report artifact link on pull requests. Default: `true`

## Requirements

Your project needs a `moose-ci.ston` config file placed inside the project folder. You can create it by running the init command from inside the project folder:

```bash
cd <project-path>
docker run -v "$PWD:/src" ghcr.io/moosetechnology/moose-ci:latest init
```

The project language must be supported by MooseCI:
- Python
- Java (wip)

## How it works

The action runs MooseCI in a Docker container. It mounts your project folder inside the container at `/src`. MooseCI analyzes the current working directory and writes the report. The action then uploads the report folder as an artifact named `moose-ci-report`.

## Artifact

Everything MooseCI writes to `.moose-ci/report/` is uploaded as a single artifact called `moose-ci-report`. You can download it from the workflow run. It contains:

- `report-*.json`: the JSON report;
- `report-*.html`: the HTML report, when `#html` is in the `#outputFormats` of `moose-ci.ston`;
- `visualizations/*.svg`: the [visualizations](https://modularmoose.org/MooseCI/#/configuration?id=visualizations), when `#visualizations` is set in `moose-ci.ston`.

## Nightly report on GitHub Pages

To always have the latest report online, run MooseCI every night and publish its HTML report with GitHub Pages. Copy this workflow into `.github/workflows/moose-ci-nightly.yml` and adapt `PROJECT_PATH` and `project-language`:

```yaml
name: MooseCI nightly report

on:
  schedule:
    - cron: '0 0 * * *'   # every day at midnight UTC
  workflow_dispatch:       # also run it by hand from the Actions tab

permissions:
  contents: write          # push the moose-ci-report branch
  actions: write           # upload the report artifact

concurrency:
  group: moose-ci-pages    # never two publications at the same time

jobs:
  report:
    runs-on: ubuntu-latest
    env:
      PROJECT_PATH: .      # same value as project-path below
    steps:
      - uses: actions/checkout@v4
      - uses: moosetechnology/setup-MooseCI@v2
        with:
          project-path: ${{ env.PROJECT_PATH }}
          project-language: java
          comment-on-pr: false
      - name: Prepare the site
        run: |
          SITE="$RUNNER_TEMP/site"
          mkdir -p "$SITE"
          cp -R "$PROJECT_PATH/.moose-ci/report/." "$SITE/"
          # The latest HTML report becomes the home page (the names end with their timestamp)
          cp "$(ls "$SITE"/report-*.html | sort | tail -1)" "$SITE/index.html"
      - uses: peaceiris/actions-gh-pages@v4
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ${{ runner.temp }}/site
          publish_branch: moose-ci-report
          force_orphan: true          # the branch only holds the latest report
          commit_message: MooseCI nightly report
```

`#html` must be in the `#outputFormats` of `moose-ci.ston`.

### First-time setup

Do this once:

1. Add the workflow to the default branch.
2. Run it once from the Actions tab with **Run workflow**. This creates the `moose-ci-report` branch: you don't create it yourself.
3. Enable GitHub Pages in **Settings → Pages → Deploy from a branch**, with the `moose-ci-report` branch and the `/ (root)` folder. The workflow can't change repository settings, and the branch list only shows branches that exist, which is why this comes after the first run.

The report is then at `https://<owner>.github.io/<repo>/` and is updated every midnight.

If the push to `moose-ci-report` is refused, the repository or its organization may restrict workflows to read-only access (**Settings → Actions → General → Workflow permissions**).

### What is published

- `index.html`: the latest HTML report. It is a single file, visualizations included.
- The JSON report and the `visualizations/` folder.

`force_orphan` replaces the branch at every run, so it only holds the latest report.

### Good to know

- Scheduled workflows run on the default branch only, and `cron` is in UTC.
- GitHub pauses scheduled workflows in public repositories after 60 days without activity. Any commit, or a manual run, starts them again.
- GitHub Pages on a private repository needs a paid plan.
- Pages serves a single branch. If your project already serves documentation from `gh-pages`, publish the report into that branch instead: set `publish_branch: gh-pages` and `destination_dir: moose-ci`, and replace `force_orphan: true` with `keep_files: true`. The report is then at `https://<owner>.github.io/<repo>/moose-ci/`.

## Pull request comment

By default, the action comments on pull requests with:
- the report download URL
- the analysis summary (metrics and quality results)

![Pull request comment](img/pr-comment.jpg)

The action posts one comment per language: it uses `project-language` as the comment identifier, so a Java and a Python run each get their own comment. On every push, the comment is updated in place with the latest report.

You can turn this off with `comment-on-pr: false`. The comment step never fails the workflow.