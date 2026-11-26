# polypack-actions

GitHub Actions for [PolyPack](https://polypack.io). Today, one: publish to
PolyPack from GitHub Actions with **trusted publishing**, with no PolyPack
Token stored in GitHub.

Add a trusted publisher to the Pack in PolyPack (the Pack's page, Trusted
publishers), naming this repository's workflow, then:

```yaml
permissions:
  contents: read
  id-token: write
steps:
  - uses: actions/checkout@v7
  - uses: actions/setup-node@v7
    with:
      node-version: 24
  - uses: cool-studio/polypack-actions@v1
    with:
      team: hopper
      pack: '@hopper/ui'   # or an image, e.g. api
  - run: npm publish     # or docker build and docker push
```

For a Files Pack, the action also uploads the Files and publishes the
Version:

```yaml
  - run: make dist
  - uses: cool-studio/polypack-actions@v1
    with:
      team: hopper
      pack: hopper-cli
      files: dist/*
      version: ${{ github.ref_name }}   # v1.2.0 becomes 1.2.0
```

## Inputs

| Input | Required | What it is |
|---|---|---|
| `team` | yes | Your Team's slug, as in `hopper.pkg.polypack.io` |
| `pack` | yes | The Pack: `@hopper/ui` (npm), `api` (an image), or `hopper-cli` (a Files Pack, with `files`) |
| `files` | for Files | The Files to upload, as a pattern such as `dist/*`; the Version is then published |
| `version` | for Files | The Version to publish, e.g. `${{ github.ref_name }}`; a leading `v` is dropped |
| `registry`, `oci` | no | The npm Registry's and image host's URLs, only for an instance other than polypack.io |
| `cli-version` | no | The polypack CLI release to run; by default the one this action release pins |

It installs the polypack CLI from PolyPack, checked against PolyPack's
signature, and runs `polypack ci` (and, for Files, `polypack files upload
--publish`). The Token it gets can publish only that Pack, for 15 minutes,
and is masked in the log.

## Versions

- **`v1`** moves to each `v1.x.y` release: use it to get fixes as they come.
- **`v1.x.y`** never moves: pin it, or the release's commit SHA, to change
  only when you choose.
- A breaking change is `v2`.

This repository is published from PolyPack's own repository; issues and
changes go through Cool Studio. MIT licensed.
