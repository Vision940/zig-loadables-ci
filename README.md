<p align="center">
  <a href="https://github.com/VisionEngine">
    <img src="https://raw.githubusercontent.com/VisionEngine/.github/main/assets/vision-engine.png"
         alt="Vision Engine" width="400">
  </a>
</p>

# zig-loadables-ci

Github/Forgejo workflows to build/test/publish bash loadable builtins built using zig.

This repository is used to build and release the bash loadable builtins in the [Vision Engine](https://github.com/VisionEngine).

CI pipeline runs `zig build` and tests compatibility with bash 4.4+ on every commit.

Releases are expected to have these configurations:

    x86_64-linux-gnu.2.17
    x86_64-linux-musl
    aarch64-linux-gnu.2.17
    aarch64-linux-musl

Zig version is expected to be 0.17.1 and test script is expected to be called `tests/<BUILTIN>.bash`.

## Calling the Workflow

An example `ci.yml` using this repository might look like this:

```
name: CI

on:
  push:
    branches: ['**']
    tags: ['v[0-9]+.[0-9]+.[0-9]+']
  pull_request:

jobs:
  ci:
    uses: Vision940/zig-loadables-ci/.github/workflows/ci.yml@v1.0.0
    with:
      builtin: cparr
    permissions:
      contents: write
```

