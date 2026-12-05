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

### Set it up on a Mac, step by step

This starts from a Mac with nothing installed. Follow the steps in order the
first time. Each step says where it runs:

- **(Mac)**: the Mac's Terminal app.
- **(server)**: the k3s server, after you log in to it with `ssh`.
- **(container)**: VS Code's terminal, once the container is open.

#### Part A: Get the Mac ready

**Step 1 (Mac): Open Terminal.** Press `Cmd+Space`, type `Terminal` and press
Return. Keep this window open. You'll paste most commands into it.

**Step 2 (Mac): Check which chip the Mac has.** Click the Apple menu (top-left corner of the screen) →
**About This Mac**. Look at the **Chip** line:
- **Apple M1, M2, M3, M4…** means Apple Silicon.
- **Intel** means an Intel Mac.

You'll need this to pick the right Docker download.

**Step 3 (Mac): Install git.** Run:
```bash
xcode-select --install
```
A window asks to install the "command line developer tools". Click
**Install** and wait for it to finish (a few minutes). If it says they're
already installed, move on. Check it worked:
```bash
git --version
```

**Step 4 (Mac): Install Docker Desktop.** Docker runs the container.
1. Go to <https://www.docker.com/products/docker-desktop/> and click
   **Download Docker Desktop**. Pick **Mac – Apple Silicon** or
   **Mac – Intel** to match step 2.
2. Open the downloaded `Docker.dmg` (in your Downloads folder).
3. In the window that opens, drag the **Docker** icon onto the
   **Applications** folder.
4. Open Docker: press `Cmd+Space`, type `Docker` and press Return. If macOS asks
   whether you're sure you want to open an app from the internet, click **Open**.
5. Accept the Docker Subscription Service Agreement. It's free for personal use.
6. When asked, choose **Use recommended settings** and enter your Mac password.
   Docker needs it to finish setting up.
7. Signing in to a Docker account is optional. You can skip it.
8. Wait until the Docker Desktop window says **Engine running** in the
   bottom-left corner. A whale icon also appears in the menu bar at the top
   of the screen.
9. Optional: so you don't have to open Docker by hand each time, go to
   Docker's **Settings** (gear icon) → **General** and turn on
   **Start Docker Desktop when you sign in to your computer**.

Check that it works in Terminal:
```bash
docker run --rm hello-world
```
You should see `Hello from Docker!`. If you see `Cannot connect to the Docker
daemon`, Docker Desktop isn't running yet. Open it and wait for
**Engine running**.

> Docker Desktop must be running whenever you use the dev container.
> [OrbStack](https://orbstack.dev/) is a lighter alternative that works the
> same way. Install one or the other, not both.

**Step 5 (Mac): Install VS Code and the Dev Containers extension.**
1. Go to <https://code.visualstudio.com/>, download VS Code for Mac and open the
   downloaded file. Drag **Visual Studio Code** into the **Applications** folder
   if it isn't already there.
2. Open VS Code (`Cmd+Space`, type `Visual Studio Code`).
3. Turn on the `code` command for Terminal: press `Cmd+Shift+P`, type
   `shell command` and choose **Shell Command: Install 'code' command in PATH**.
4. Close and reopen Terminal, then install the extension:
   ```bash
   code --install-extension ms-vscode-remote.remote-containers
   ```

#### Part B: Connect the Mac to the cluster

**Step 6: Find the two IP addresses you'll need.**
- **(Mac)** Log in to the server the way you normally do (your router's app
  lists the server's IP if you don't know it):
  ```bash
  ssh SERVER_USER@SERVER_IP
  ```
- **(server)** Print the server's IP. Use the first address it shows:
  ```bash
  hostname -I
  ```
  Type `exit` to go back to the Mac.
- **(Mac)** Print the Mac's IP on your home network. If this prints nothing,
  try `en1` instead of `en0`:
  ```bash
  ipconfig getifaddr en0
  ```

**Step 7 (Mac): Save them for this Terminal window.** Replace the example
values with your own. They only last until you close the window, so do
steps 7–9 in the same window.
```bash
SERVER_IP=192.168.1.50      # the server's IP from step 6
SERVER_USER=yourname        # your login name on the server
MAC_IP=192.168.1.20         # the Mac's IP from step 6
```

**Step 8 (Mac): Copy the cluster login (kubeconfig) from the server.**
```bash
mkdir -p ~/.kube
scp "$SERVER_USER@$SERVER_IP:~/.kube/config" ~/.kube/homelab.yaml
sed -i.bak "s/127.0.0.1/$SERVER_IP/" ~/.kube/homelab.yaml && rm ~/.kube/homelab.yaml.bak
chmod 600 ~/.kube/homelab.yaml
```
Check that the server line now shows the server's IP, not `127.0.0.1`:
```bash
grep server: ~/.kube/homelab.yaml
```
This file is a full admin login to the cluster. It stays in `~/.kube` on the
Mac, outside the repo. **Never copy it into the repo or commit it.**

**Step 9: Let the Mac reach the cluster.**
- **(server)** Log in again with `ssh` and check whether the firewall is on:
  ```bash
  sudo ufw status
  ```
  If it says `Status: active`, allow the cluster's port (6443) from the Mac
  only. Type the Mac's IP from step 6 in place of `MAC_IP`, because the
  variables from step 7 only exist on the Mac:
  ```bash
  sudo ufw allow from MAC_IP to any port 6443 proto tcp
  ```
  Type `exit` to go back to the Mac.
- **(Mac)** Check that the port answers. It should say `succeeded`:
  ```bash
  nc -zv "$SERVER_IP" 6443
  ```

#### Part C: Open the dev container

**Step 10 (Mac): Get the repo.** First check whether the Mac has an SSH key
GitHub knows about:
```bash
ssh -T git@github.com
```
- If it says `Hi <your username>! You've successfully authenticated`, clone
  over SSH:
  ```bash
  git clone git@github.com:leenacodes848/app-homelab.git ~/app-homelab
  ```
- Otherwise, clone over HTTPS. Git will ask you to sign in to GitHub the
  first time you push:
  ```bash
  git clone https://github.com/leenacodes848/app-homelab.git ~/app-homelab
  ```

**Step 11 (Mac): Open the repo in VS Code.** Make sure Docker Desktop says
**Engine running**, then:
```bash
code ~/app-homelab
```
If VS Code asks whether you trust the authors of the files, click **Yes**.

**Step 12: Open the container.** VS Code shows a pop-up offering
**Reopen in Container**. Click it. If you miss the pop-up, press
`Cmd+Shift+P` and run **Dev Containers: Reopen in Container**.

The first build downloads and installs everything and takes a few minutes.
When it's done, the bottom-left corner of VS Code says
**Dev Container: app-homelab**.

**Step 13 (container): Check that everything works.** Open a terminal in
VS Code with `` Ctrl+` `` (Control and the backtick key, left of `1`). It
now runs inside the container:
```bash
kubectl version --client && helm version && flux --version
sops --version && age --version && shellcheck --version
kubectl get nodes
flux get kustomizations
```
The node should say `Ready`, and the Flux kustomizations should say `True`.
If something fails, see [Troubleshooting](#troubleshooting).

**Step 14 (container): Check who your commits will come from.** VS Code copies
your Mac's git settings into the container:
```bash
git config user.name && git config user.email
```
The email should be your GitHub no-reply address
(`...@users.noreply.github.com`), not a personal one, because this repo is
public. If it isn't, run these on the **Mac**, then run
**Dev Containers: Rebuild Container**:
```bash
git config --global user.name YOUR_GITHUB_USERNAME
git config --global user.email YOUR_ID+YOUR_GITHUB_USERNAME@users.noreply.github.com
```
GitHub shows your no-reply address under **Settings → Emails**.

#### Everyday use

- **Open:** start Docker Desktop, then open `~/app-homelab` in VS Code. It
  goes back into the container on its own.
- **Change the cluster:** edit files, then `git add`, `git commit` and
  `git push` from the container's terminal. Flux applies the change within a
  few minutes.
- **Watch it apply:** run `flux get kustomizations` and `kubectl get pods -A`.
- **Close:** close the VS Code window. You can quit Docker Desktop from the
  whale icon in the menu bar when you're done.
- **If the Mac's IP changes** (home routers can hand out new ones) and
  `kubectl` stops connecting, repeat step 9 with the new IP.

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
the container), replacing `SERVER_USER` with your login on the k3s server and
`SERVER_IP` with its IP:

```bash
mkdir -p ~/.kube
scp SERVER_USER@SERVER_IP:~/.kube/config ~/.kube/homelab.yaml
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
