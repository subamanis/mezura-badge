# mezura badge

A badge of your repository's line counts for its README, drawn by
[mezura](https://github.com/subamanis/mezura) in a GitHub workflow.

[![mezura](https://raw.githubusercontent.com/subamanis/mezura/mezura-badge/badge.svg)](https://github.com/subamanis/mezura)

This one is mezura's own, drawn by this action on every push to its `main`.

The SVG is pushed to a separate branch, `mezura-badge`, which always holds a single commit.
Your own branches get no commits.

## Usage

A workflow:

```yaml
name: badge

on:
  push:
    branches: [main]

permissions:
  contents: write

jobs:
  badge:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: subamanis/mezura-badge@v3
```

And the image in the README, with your owner and repository in the URL:

```markdown
[![mezura](https://raw.githubusercontent.com/OWNER/REPO/mezura-badge/badge.svg)](https://github.com/subamanis/mezura)
```

## Inputs

| Input | Default | |
|---|---|---|
| `args` | `--badge` | the mezura command line, passed whole |
| `file` | `badge.svg` | the file name on the `mezura-badge` branch |
| `push` | `true` | push the SVG to the `mezura-badge` branch, with `false` the step only draws it |

`args` takes any flag of mezura. Quotes group words, as in a shell.

## Outputs

| Output | |
|---|---|
| `path` | the SVG the step drew, under the runner's temporary directory |

## The project's settings

If the repository has a `.mezura/config.txt`, the badge counts with its settings.

## Several badges

Each step writes its own file and keeps the files of the others.

```yaml
      - uses: subamanis/mezura-badge@v3
        with:
          args: --badge code tests languages
      - uses: subamanis/mezura-badge@v3
        with:
          args: --badge card --top 4
          file: card.svg
```

[![mezura card](https://raw.githubusercontent.com/subamanis/mezura/mezura-badge/card.svg)](https://github.com/subamanis/mezura)

mezura's own card, drawn by a step like the second one above.

## Write access in a separate job

The action runs mezura, a program downloaded from its releases, in the job that holds the write token.
A workflow can keep the two apart.
With `push: false` the action draws the SVG, and a second job pushes it with plain `git`.

```yaml
name: badge

on:
  push:
    branches: [main]

jobs:
  draw:
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v7
      - uses: subamanis/mezura-badge@v3
        id: badge
        with:
          push: false
      - uses: actions/upload-artifact@v7
        with:
          name: badge
          path: ${{ steps.badge.outputs.path }}

  push:
    needs: draw
    runs-on: ubuntu-latest
    permissions:
      contents: write
    steps:
      - uses: actions/download-artifact@v8
        with:
          name: badge
          path: ${{ runner.temp }}/badge
      - name: Push the badge to the mezura-badge branch
        env:
          SVG: ${{ runner.temp }}/badge/badge.svg
          TOKEN: ${{ github.token }}
        run: |
          if [ -L "$SVG" ] || [ ! -f "$SVG" ] || [ "$(stat -c %s "$SVG")" -gt 65536 ]; then
            echo "::error::the artifact holds no regular badge.svg of 64 KiB at most"
            exit 1
          fi
          git init -q -b mezura-badge "$RUNNER_TEMP/branch"
          cp "$SVG" "$RUNNER_TEMP/branch/badge.svg"
          cd "$RUNNER_TEMP/branch"
          git add badge.svg
          git -c core.hooksPath=/dev/null -c user.name="github-actions[bot]" \
            -c user.email="41898282+github-actions[bot]@users.noreply.github.com" commit -qm "mezura badge"
          git push -qf "https://x-access-token:$TOKEN@github.com/$GITHUB_REPOSITORY.git" mezura-badge
```

The second job runs no code of this action and pushes to the `mezura-badge` branch only.
For the same reason, pin each action to a commit SHA.

## Versions

Each release of the action runs the mezura release of the same number. `@v3` follows the latest 3.x.
The action checks the SHA-256 of the mezura archive it downloads, and stops when it differs.

## Notes

- The action runs on Linux X64 runners, such as `ubuntu-latest`.
- When mezura fails, the step fails and nothing is pushed.
- A badge identical to the one on the branch is left as it is.

## License

Licensed under either of

- Apache License, Version 2.0 ([LICENSE-APACHE](LICENSE-APACHE) or https://www.apache.org/licenses/LICENSE-2.0)
- MIT license ([LICENSE-MIT](LICENSE-MIT) or https://opensource.org/licenses/MIT)

at your option.
