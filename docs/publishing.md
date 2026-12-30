---
type: Reference
title: Publishing and testing
description: How templates reach the container registry, what is updated automatically, and what the smoke tests cover
tags: [devcontainer, publishing, testing]
generated: { by: "claude-code/2.1.358", at: "2026-12-30T07:27:43Z" }
---

# Publishing and testing

For the available templates, the layout of a template and how to add one, see the [README](../README.md).

## Publishing

[release.yaml](../.github/workflows/release.yaml) runs on every push to `main`, whatever changed, and can be started by hand. It runs `devcontainers/action` with `./src` as the base path, so only `src/` is published. This `docs/` folder is not part of any template.

The version of a template is the `version` in its `devcontainer-template.json`. The Rust template also repeats its version in [NOTES.md](../src/rust/NOTES.md), so change both.

## Automatic updates

[dependabot.yml](../.github/dependabot.yml) checks GitHub Actions and the dev container features of each template monthly, with a 7-day cooldown. Its `directories` list names each template, so a new template has to be added there.

## Smoke tests

[test/node-ai/test.sh](../test/node-ai/test.sh) and [test/rust/test.sh](../test/rust/test.sh) check that the expected tools are present inside a built container. No workflow in this repository runs them.
