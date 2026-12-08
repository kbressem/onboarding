---
title: IKIM GPUs
subtitle: Kubeflow notebooks, SSH, VS Code and persistent environments
---

The IKIM GPUs are available as Kubeflow notebooks. A notebook is a container with VS Code (code-server) and a GPU. This page uses information from the IKIM Outline guide "Custom code server Python Image with SSH & Persistent Conda".

| Item | Value |
|---|---|
| Dashboard | [kubeflow.kite.ume.de](https://kubeflow.kite.ume.de) |
| User in each notebook | `jovyan` |
| SSH address of a notebook | `<notebook>-<namespace>.ssh.kubeflow.kite.ume.de` |
| Home directory | `/home/jovyan` (persistent workspace volume) |

<!-- TODO: login method for the dashboard (UME account?), who gives Kubeflow access, and whether the dashboard and SSH operate only in the UME network or through the VPN. -->

## How the connection operates

- Your namespace is your personal workspace. The namespace selector at the top of the dashboard shows it.
- Each notebook is a separate container. All notebooks use the user `jovyan`, but this is not a shared account.
- The cluster accepts only HTTPS traffic. `wstunnel` sends the SSH connection in a WebSocket over HTTPS.
- SSH uses your SSH key. There is no password.
- The dashboard login is necessary only for the procedures in the browser: make, start and stop notebooks, and add your SSH key. Daily SSH connections use only your SSH key.

Example: the notebook `pfm-gpu-test` in the namespace `maxmus` has the SSH address `pfm-gpu-test-maxmus.ssh.kubeflow.kite.ume.de`.

## Preparation on your computer

1. Install wstunnel. On a Mac, use `brew install wstunnel`. For other systems, refer to [github.com/erebe/wstunnel](https://github.com/erebe/wstunnel).
2. Find the path of wstunnel with `which wstunnel`. On a Mac, the path is usually `/opt/homebrew/bin/wstunnel`.
3. If you do not have an SSH key, make one with `ssh-keygen -t ed25519`.
4. For VS Code, install the extension "Remote - SSH" from Microsoft.

## Make a notebook

1. Log in to the [dashboard](https://kubeflow.kite.ume.de).
2. Make sure that the namespace selector shows your namespace.
3. Click "Notebooks", then "New Notebook".
4. Write a short name in lowercase letters, for example `pfm-gpu-test`. The name is part of the SSH address.
5. Select the type "VS Code". The custom code-server image is the default for this type.
6. Select the CPU, the memory and the GPU.
7. Set the size of the workspace volume. This volume is your home directory. For large datasets, for example whole slide images, add a data volume.
8. Click "Launch".
9. Wait for the green checkmark. Do not connect before the checkmark shows.

In the terminal of the notebook, the host name has the suffix `-0`, for example `pfm-gpu-test-0`. This is the name of the Kubernetes pod. Do not use the suffix in the SSH address.

### MIG GPUs

MIG (Multi-Instance GPU) divides one NVIDIA GPU into isolated parts. A "MIG 40 GB" option gives you one part with 40 GB of GPU memory.

- Each part has isolated GPU memory. If the job of a different user has no more GPU memory, only that job stops.
- The limit for your job is also 40 GB. If your job uses more, it stops with `CUDA out of memory`.
- A MIG part operates as one separate GPU. You cannot use more than one part for one training job.

To see the GPU model and the MIG part, use `nvidia-smi -L` in the notebook.

<!-- TODO: GPU models behind the MIG options (A100 80 GB or H100 80 GB). -->

## Add your SSH key to the notebook

Do this procedure one time for each notebook. Use the browser, because SSH does not operate before this procedure.

1. On your computer, show your public key with `cat ~/.ssh/id_ed25519.pub`. Copy the full line. The line starts with `ssh-ed25519`.
2. In the dashboard, click "Connect" for the notebook. VS Code opens in the browser.
3. Open a terminal (Terminal, New Terminal).
4. Write these commands. Replace the text in quotes with your public key.

```
mkdir -p ~/.ssh && chmod 700 ~/.ssh
echo "ssh-ed25519 AAAA... name@example.com" >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

`authorized_keys` is a file, not a folder. It is on the notebook, not on your computer. Do not copy your private key (the file without `.pub`) to a different location.

## Connect with SSH

### Test the connection

Replace `<notebook>` and `<namespace>`.

```
ssh -o "ProxyCommand=wstunnel client --http-upgrade-path-prefix / -L stdio://localhost:22 wss://<notebook>-<namespace>.ssh.kubeflow.kite.ume.de" jovyan@kubeflow
```

For the first connection, write `yes` to accept the host key. The prompt `jovyan@<notebook>-0` shows that the connection operates.

### SSH configuration

Add an entry to `~/.ssh/config` on your computer. The name after `Host` is only a label on your computer.

```
Host ikim-gpu
    HostName kubeflow
    User jovyan
    ProxyCommand /opt/homebrew/bin/wstunnel client --http-upgrade-path-prefix / -L stdio://localhost:22 wss://<notebook>-<namespace>.ssh.kubeflow.kite.ume.de
    ServerAliveInterval 30
    ForwardAgent yes
```

Obey these rules for the `ProxyCommand` line:

- The line starts only wstunnel. Do not put an `ssh` command or `jovyan@kubeflow` in the line.
- Do not use quotation marks.
- Keep the line as one line.
- Use the full path of wstunnel. If you use only `wstunnel`, VS Code often cannot find it.

Then connect with `ssh ikim-gpu`.

### One entry for all notebooks

The IKIM guide also gives an entry for all notebooks in your namespace. Then connect with `ssh kubeflow-<notebook>`.

```
Host kubeflow-*
    User jovyan
    ProxyCommand /opt/homebrew/bin/wstunnel client --http-upgrade-path-prefix / -L stdio://localhost:22 wss://$(echo %h | sed "s/^kubeflow-//")-<namespace>.ssh.kubeflow.kite.ume.de
    ControlMaster auto
    ControlPath ~/.ssh/master-%r@%h:%p
    ControlPersist 10m
    ServerAliveInterval 30
```

The VS Code list "Remote Explorer" does not show entries with `*`. For a notebook that you use frequently, add a separate entry above the `kubeflow-*` entry.

## Connect with VS Code

Desktop VS Code does not connect to the VS Code in the browser. Both connect to the same notebook, with the same files, terminals and GPU.

1. Make sure that `ssh ikim-gpu` operates in a terminal.
2. In VS Code, push F1. Select "Remote-SSH: Connect to Host", then `ikim-gpu`.
3. If VS Code shows a list of platforms, select "Linux".
4. Click "Open Folder" and select `/home/jovyan` or your project folder.

The bottom left corner shows "SSH: ikim-gpu" when the connection operates. The first connection takes about one minute, because VS Code installs a server in `~/.vscode-server`. Install the Python and Jupyter extensions one time for the notebook.

To select the Python environment, push F1 and select "Python: Select Interpreter". Select the interpreter with `persistent` in the path. For `.ipynb` files, select it in the kernel list.

## Persistent Python environment

The image has the script `setup_conda_env.sh`. The script makes a conda environment in your home directory. The environment stays after a restart of the notebook.

```
setup_conda_env.sh --packages numpy,pandas,pytorch
```

| Option | Function | Default |
|---|---|---|
| `-p`, `--packages` | Packages, with a comma between them | No packages |
| `-e`, `--env` | Name of the environment | `persistent` |
| `--python` | Python version | 3.11.10 |
| `-c`, `--channel` | Conda channel | conda-forge |

- Each new terminal and each tmux session activates the environment `persistent`. To activate it manually, use `conda activate persistent`.
- If you use a different name, change the variable `PERSISTENT_ENV` in `~/.bashrc`.
- To examine the active environment, use `conda env list` or `which python`.

To set exact package versions, first make the environment. Then open a new terminal and install the versions.

```
setup_conda_env.sh
conda install -c conda-forge numpy=1.26.4 pandas=2.2.2
pip install torch==2.4.1
```

To make sure that PyTorch can use the GPU, use `python -c "import torch; print(torch.cuda.is_available())"`. If the result is `False`, install the CUDA version of PyTorch from [pytorch.org](https://pytorch.org).

If the shell shows `setup_conda_env.sh: command not found`, do these steps:

1. Find the script with `find / -name "setup_conda_env*" 2>/dev/null`. If the script is in a different folder, start it with its full path.
2. Show the image version with `cat /version`. Make sure that the notebook uses the custom VS Code image.
3. If the image does not have the script, make the environment with `conda create -n persistent python=3.11`.

The environment is on the workspace volume of one notebook, not in the full namespace. A new notebook has an empty home directory. To use the same home directory, stop the old notebook. Then attach its workspace volume to the new notebook. To make the same environment again, keep a list of the packages with `conda env export > env.yml`.

## Long jobs with tmux

Start long jobs in tmux. The job continues if VS Code or SSH disconnects.

| Action | Command or keys |
|---|---|
| Start a session | `tmux new -s work` |
| Disconnect from the session | Ctrl+B, then D |
| Connect to the session again | `tmux attach -t work` |
| Show all sessions | `tmux ls` |
| Open a new window | Ctrl+B, then C |
| Scroll back | Ctrl+B, then [ (Q to stop) |
| Stop the session | `exit` or `tmux kill-session -t work` |

The tmux configuration of the image keeps the sessions after a disconnection. A stop of the notebook stops all tmux sessions. Write results and checkpoints to `/home/jovyan` during the job.

## GitHub access

Use agent forwarding. Your private key stays on your computer. The notebook uses the key only during the connection.

1. On your computer, make sure that GitHub accepts your key. Use `ssh -T git@github.com`. The result is "Hi \<username\>! You've successfully authenticated".
2. Add the key to the SSH agent on your computer, for example `ssh-add --apple-use-keychain ~/.ssh/id_ed25519`.
3. Make sure that `ForwardAgent yes` is in the SSH configuration of the notebook.
4. Close the VS Code window or the SSH connection. Then connect again.
5. On the notebook, use `ssh-add -l`. The result shows the key from your computer.
6. On the notebook, use `ssh -T git@github.com`.
7. On the notebook, set your name and email for git with `git config --global user.name` and `git config --global user.email`.

If step 1 shows `Permission denied (publickey)`, GitHub does not know the key. To compare your keys with GitHub, show the fingerprints with this command. Compare the `SHA256:` values with GitHub, Settings, SSH and GPG keys.

```
for f in ~/.ssh/*.pub; do printf "%s  " "$(basename "$f")"; ssh-keygen -lf "$f"; done
```

If the key file has a different name, add this entry to `~/.ssh/config` on your computer.

```
Host github.com
    User git
    IdentityFile ~/.ssh/<key file>
    IdentitiesOnly yes
```

To load the keys automatically after a restart of your Mac, add this entry at the top of `~/.ssh/config`.

```
Host *
    AddKeysToAgent yes
    UseKeychain yes
```

Agent forwarding operates only during the connection. A tmux job cannot push to GitHub after you disconnect.

If `ssh -T git@github.com` stops with a timeout on the notebook, the cluster possibly blocks port 22. Add this entry to `~/.ssh/config` on the notebook.

```
Host github.com
    HostName ssh.github.com
    Port 443
    User git
```

### Push a folder to a new repository

1. On GitHub, make a new repository without README, .gitignore or license.
2. On the notebook, go to the folder. Use `git init` and `git branch -M main`.
3. Make a `.gitignore` file for data, slides, embeddings and model weights. GitHub does not accept files larger than 100 MB.
4. Use `git add .` and `git status`. Make sure that the list has no data files.
5. Use `git commit -m "Initial commit"`.
6. Use `git remote add origin git@github.com:<user>/<repo>.git`.
7. Use `git push -u origin main`.

The image does not have the GitHub CLI `gh`. It is not necessary. To install it, use `conda install -c conda-forge gh`.

## Storage

| Location | After a restart of the notebook |
|---|---|
| `/home/jovyan`: files, conda environments, `~/.ssh`, `~/.vscode-server`, `~/.claude` | Stays |
| `/tmp`, packages from `sudo apt` | Lost |
| Processes and tmux sessions | Stopped |

- To show the size and the free space, use `df -h ~`.
- To show the largest folders, use `du -sh ~/* ~/.[!.]* 2>/dev/null | sort -h`.
- To remove conda package files that are not necessary, use `conda clean --all`.

When you stop a notebook, Kubeflow shows a warning about data loss without persistent storage. With a workspace volume, your home directory stays. To make sure, look at the volumes of the notebook in the dashboard. Or use `df -h /home/jovyan`. If the file system is `overlay`, the home directory is not persistent.

Usually, only one notebook at a time can use a workspace volume. If you delete a notebook, its volume usually stays on the "Volumes" page. If you delete a volume, you cannot get the data back.

Claude Code keeps its conversations in `~/.claude`. Make sure that `which claude` shows a path in `/home/jovyan`. To continue a conversation, go to the same project folder and use `claude --continue` or `claude --resume`. Claude Code deletes conversations after 30 days. To change this limit, set `cleanupPeriodDays` in `~/.claude/settings.json`.

## Stop, start and connect again

- To release the GPU, the CPU and the memory, stop the notebook. In the dashboard, click "Notebooks", then the stop button of the notebook.
- To start the notebook again, click the start button. Wait for the green checkmark.
- To connect again, use the same SSH configuration. In VS Code, use "Remote Explorer", "Remote-SSH: Connect to Host" or "File, Open Recent".
- If an old VS Code window is open, click "Reload Window".
- Delete a notebook only if you do not use it again. Before you delete it, push your code and copy your results.
