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

In this part you copy the cluster's login file from the server to the Mac, and
open the server's firewall so the Mac can reach the cluster. Afterwards:

- **On the Mac:** one new file, `~/.kube/homelab.yaml`. The dev container uses it to talk to the cluster.
- **On the server:** one new firewall rule. Nothing else changes.
- **In the repo:** nothing. The login file stays outside the repo folder.

**Step 6: Write down two IP addresses.**

1. **The server's IP.** This is the address you type to log in to the server
   with `ssh`. For example, if you log in with `ssh alex@192.168.1.50`, the
   server's IP is `192.168.1.50` and your login name is `alex`. Write down both.

   <details>
   <summary>Not sure of the server's IP?</summary>

   Log in to the server however you normally do (or plug in a screen and
   keyboard), then run this **on the server**:
   ```bash
   ip -4 route get 1.1.1.1
   ```
   The number right after the word `src` is the server's IP.

   Avoid `hostname -I` for this. It lists every address the server has,
   including k3s's internal ones, which aren't the address you want:

   | Address looks like | What it is | Use it? |
   |---|---|---|
   | `192.168.x.x` (some routers use `10.0.x.x`) | The server on your home network | **Yes** |
   | `10.42.x.x` or `10.43.x.x` | k3s's internal network | No |
   | `172.17.x.x` and similar | Docker's internal network | No |
   | Anything with colons, like `fe80::…` | IPv6 addresses | No |

   </details>

2. **The Mac's IP.** Run this **on the Mac**:
   ```bash
   ipconfig getifaddr en0
   ```
   It prints one address, such as `192.168.1.20`. `en0` is usually Wi-Fi.
   If it prints nothing, the Mac may be on a wired connection, so try `en1`.
   Write this address down too.

   The Mac's IP usually starts with the same three numbers as the server's
   (for example `192.168.1.`). If they look very different, the two may not be
   on the same home network.

**Step 7 (Mac): Give Terminal the addresses.**

Open a **new Terminal window on the Mac**. Make sure you're not logged in to
the server: if the prompt shows the server's name, type `exit`. Then type
these three lines, using your own values from step 6:
```bash
SERVER_IP=192.168.1.50
SERVER_USER=alex
MAC_IP=192.168.1.20
```

These are **shell variables**: short labels this Terminal window remembers.
After `SERVER_IP=192.168.1.50`, anywhere a command says `$SERVER_IP`, Terminal
uses `192.168.1.50`. They save you retyping the addresses in the next steps.

- **No file is created.** Nothing is saved anywhere.
- **No spaces around `=`.** `SERVER_IP = 192.168.1.50` won't work.
- **They're forgotten when you close this window.** Do steps 7, 8 and the
  last check in step 9 in this same window. If you close it by mistake, type
  the three lines again.

Check that Terminal remembered them. Each line should print your value:
```bash
echo "$SERVER_IP"
echo "$SERVER_USER"
echo "$MAC_IP"
```

**Step 8 (Mac): Copy the cluster's login file to the Mac.**

When k3s was installed, it made a login file **on the server** at
`~/.kube/config`. It works like a key: anyone who has it is in full control of
the cluster. This step copies it **to the Mac**, under a new name, and adjusts
it so it works from the Mac. The server's copy isn't changed.

Run these **on the Mac**, in the window from step 7, one at a time:

1. Make a hidden `.kube` folder in your Mac's home folder. If it's already
   there, nothing happens:
   ```bash
   mkdir -p ~/.kube
   ```
2. Copy the server's login file to the Mac as `~/.kube/homelab.yaml`. `scp`
   copies files over SSH, so it may ask for your server password:
   ```bash
   scp "$SERVER_USER@$SERVER_IP:~/.kube/config" ~/.kube/homelab.yaml
   ```
3. Point the file at the server. On the server the file says to connect to
   `127.0.0.1`, which means "this same machine". On the Mac that would point at
   the Mac itself, so this swaps in the server's IP. `sed` keeps a backup
   (`.bak`) while it edits, and the `rm` part deletes it afterwards:
   ```bash
   sed -i.bak "s/127.0.0.1/$SERVER_IP/" ~/.kube/homelab.yaml && rm ~/.kube/homelab.yaml.bak
   ```
4. Make the file readable only by you:
   ```bash
   chmod 600 ~/.kube/homelab.yaml
   ```
5. Check the result:
   ```bash
   grep server: ~/.kube/homelab.yaml
   ```
   It should show the server's IP, like
   `server: https://192.168.1.50:6443`. If it still says `127.0.0.1`, check
   `echo "$SERVER_IP"` prints your IP, then run part 3 again.

**Never copy this file into the repo or commit it.** It stays in `~/.kube` on
the Mac. The repo's `.gitignore` also blocks the name `homelab.yaml`, as a
backstop.

**Step 9: Let the Mac reach the cluster.**

The cluster listens on port 6443 on the server. If the server's firewall is
on, it blocks the Mac until you allow it.

1. **(server)** Log in to the server with `ssh`, as you normally do, and check
   whether the firewall is on:
   ```bash
   sudo ufw status
   ```
   - If it says `Status: inactive`, skip to part 3.
   - If it says `Status: active`, do part 2.
2. **(server)** Allow port 6443, from the Mac only. The variables from step 7
   only exist on the Mac, so **type the Mac's IP yourself** in place of
   `MAC_IP`. For example, `sudo ufw allow from 192.168.1.20 to any port 6443 proto tcp`:
   ```bash
   sudo ufw allow from MAC_IP to any port 6443 proto tcp
   ```
   Then type `exit` to go back to the Mac.
3. **(Mac)** In the window from step 7, check that the Mac can reach the
   cluster:
   ```bash
   nc -zv "$SERVER_IP" 6443
   ```
   It should end with `succeeded!`. If it waits and then fails, check the
   firewall rule used the Mac's current IP.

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
