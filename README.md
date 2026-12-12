# graphify-nix

Nix packaging for [graphifyy](https://github.com/Graphify-Labs/graphify) (0.9.129) with a local tree-sitter extractor for `.nix` files.

This flake contains package and check definitions only. Home Manager options live in `badwater-ai`, and per-host selections live in `pl-badwater`.

## What it provides

Supported systems: `x86_64-linux`, `aarch64-linux`, `aarch64-darwin`.

| Output | Purpose |
| --- | --- |
| `overlays.default`, `overlays.graphify` | Adds `pkgs.graphify` and `pkgs.datasketch` |
| `packages.<system>.graphify` | Installs `graphify`, `graphify-mcp`, and `graphify-python` |
| `packages.<system>.datasketch` | Standalone `datasketch` Python package (not injected into `graphify-python`) |
| `checks.<system>.*` | `nix-extraction`, `package-contracts`, `updater-release-selection`, `read-only-navigation` |

The local patch (`overlays/graphify/nix-support.patch`) adds `.nix` file detection and `extract_nix` for attribute bindings, imports, module options and config, and function calls.

Default extras are `[ "mcp" "pdf" "svg" "terraform" ]`. Use `graphify-python` when running skill snippets instead of installing packages with pip or uv. To pick a different extra set, override `extras` (this replaces the default list):

```nix
pkgs.graphify.override {
  extras = [ "mcp" "pdf" "svg" "terraform" "office" ];
}
```

Available extras live in `extrasMap` inside `overlays/graphify/default.nix`. Grammars that are not packaged here are listed in `unpackagedParsers` in the same file; their metadata requirements are stripped rather than stubbed. Because the `svg` extra needs `pillow>=13.0.0`, the overlay keeps a Graphify-local Pillow 13.0.0 scope without touching the consumer's Python environment.

## Using this flake

```nix
{
  inputs.graphify-nix = {
    url = "github:bovf/graphify-nix/main";
    inputs.nixpkgs.follows = "nixpkgs";
  };
}
```

Add `inputs.graphify-nix.overlays.default` to your nixpkgs overlays, then wire it into `badwater-ai`:

```nix
badwater.ai.graphify = {
  enable = true;
  package = pkgs.graphify;
};
```

## Updating and checking

Run commands from the repository root with bounded parallelism:

```bash
export NIX_CONFIG="${NIX_CONFIG-}"$'\nmax-jobs = 1\ncores = 3'
export PYTHONDONTWRITEBYTECODE=1

nix run .#fmt -- --check
nix run .#update
nix flake check --no-write-lock-file --builders '' -L
nix flake check --no-write-lock-file --all-systems --no-build
```

`nix run .#update` refreshes `nixpkgs` and all 18 owned dependency pins (PyPI metadata for Graphify, `datasketch`, `jieba-py`, `graspologic-native`, Nix, and HCL; GitHub stable releases for the other 11 parsers and Pillow). It respects the candidate Graphify's version bounds and uses the `<version>-with-generated-files` tag for Swift. Set `GITHUB_TOKEN` or `GH_TOKEN` if you hit GitHub API rate limits.

If upstream changes file detection or extraction dispatch, rebase `overlays/graphify/nix-support.patch` against the new sdist and keep the Nix extractor intact, then rebuild. Review `git diff` before committing; the default checks cover the default extras, empty extras, PDF/SVG/PNG round-trips, Terraform extraction, Nix extraction, and read-only navigation, not every optional extra or live model call.

The `read-only-navigation` check verifies that querying an existing graph leaves its files and freshness metadata untouched and never triggers extraction when a map is missing. When using an existing graph on a real repository, compare `built_at_commit` and dirty-tree status against current source before trusting it.

## Mirrors

Private GitLab (`git@gitlab.dobryops.com:nix/graphify-nix.git`) is the canonical remote. Pushes to protected `main` mirror source only to `https://github.com/bovf/graphify-nix` and `https://codeberg.org/bovfbovf/graphify-nix` via `.gitlab-ci.yml`. CI does not build packages or upload binaries.
