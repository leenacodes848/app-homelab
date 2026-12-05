# app-homelab

GitOps repo for my homelab: a single-node k3s cluster on Ubuntu, managed by Flux.
Apps are deployed with Helm and exposed through Traefik and Cloudflare Tunnel.

Everything in the cluster comes from this repo. To change something, edit the
files here and `git push`; Flux applies it within a few minutes. Don't use
`kubectl apply` or `helm install` by hand.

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
**Don't run it on the k3s server**, so your tools keep working if the cluster breaks.

### Requirements (on the machine that runs the container)

- Docker
- VS Code with the **Dev Containers** extension (or the DevPod CLI)
- A `~/.kube` folder. The container won't start without it:
  ```bash
  mkdir -p ~/.kube
  ```
- *Optional, for cluster access:* the kubeconfig saved as `~/.kube/homelab.yaml`
  (see [Cluster access](#cluster-access)). Without it, editing and linting still
  work, but `kubectl` and `flux` can't connect.

### Open it

**VS Code on the same machine:**
1. Open the repo folder in VS Code.
2. Click **Reopen in Container**, or press `Ctrl/Cmd+Shift+P` and run
   **Dev Containers: Reopen in Container**.
3. The first build takes a few minutes. Later opens are fast.

**VS Code on a remote workstation:**
1. `Ctrl/Cmd+Shift+P` → **Remote-SSH: Connect to Host** → the workstation.
2. Open the repo folder there, then **Reopen in Container**. The container runs
   on the workstation's Docker and uses the workstation's `~/.kube`.

**DevPod:**
```bash
devpod up . --provider docker --ide vscode                       # on this machine
devpod up . --provider ssh --option HOST=workstation --ide vscode  # on a remote workstation
```

### Check it works

Run these in the container's terminal:
```bash
kubectl version --client && helm version && flux --version
sops --version && age --version && shellcheck --version
kubectl get nodes        # needs cluster access; the node should be Ready
```

### Cluster access

The container mounts the host's `~/.kube` **read-only** and uses
`~/.kube/homelab.yaml`. To set that file up, run this once on the host (not in
the container), replacing `SERVER_IP` with the k3s server's IP:

```bash
mkdir -p ~/.kube
scp hadronair@SERVER_IP:~/.kube/config ~/.kube/homelab.yaml
sed -i.bak 's/127.0.0.1/SERVER_IP/' ~/.kube/homelab.yaml && rm ~/.kube/homelab.yaml.bak
chmod 600 ~/.kube/homelab.yaml
```

The `sed -i.bak` form works on both macOS and Linux (macOS `sed -i` needs a
backup suffix, so plain `sed -i '...'` fails there). The `.bak` copy is removed
right after.

On the k3s server, allow the API port from that host only:
```bash
sudo ufw allow from HOST_IP to any port 6443 proto tcp
```

**Never commit a kubeconfig.** It's a full admin login to the cluster.

### Switch to zsh

The default shell is bash. To use zsh instead, follow the steps in the comment
at the top of `devcontainer.json`, then run **Dev Containers: Rebuild Container**.

### Troubleshooting

| Problem | Fix |
|---|---|
| "bind source path does not exist" | Run `mkdir -p ~/.kube` on the host, then rebuild |
| `kubectl` hangs or times out | Check that port 6443 is open (`nc -zv SERVER_IP 6443`) and the IP in `homelab.yaml` is right |
| `x509: certificate is valid for ..., not ...` | Add `tls-san: ["SERVER_IP"]` to `bootstrap/k3s/config.yaml`, re-run the k3s install, re-copy the kubeconfig |
| Changes to `devcontainer.json` don't show up | Run **Dev Containers: Rebuild Container** |
