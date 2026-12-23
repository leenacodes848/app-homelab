# app-homelab

GitOps repo for my homelab: a single-node k3s cluster on Ubuntu, managed by Flux.

## Repo layout

| Path | What it is |
|---|---|
| `bootstrap/` | One-time scripts that run on the server: install k3s, connect Flux |
| `clusters/homelab/` | Flux's entry point for this cluster (`flux-system/` is generated, don't edit) |
| `.devcontainer/` | Toolbox for working on this repo (see below) |
| `history/` | Notes and commands from setup sessions |

## Dev container

The dev container is a ready-made toolbox for working on this repo. It has
`kubectl`, `helm`, `flux`, `sops`, `age`, `shellcheck` and `neovim` at the same
versions on every machine, without installing them on the host.
It's defined in [`.devcontainer/devcontainer.json`](.devcontainer/devcontainer.json).

It runs on whichever machine has Docker: your laptop or a separate workstation.
