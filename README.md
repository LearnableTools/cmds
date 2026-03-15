# Commmonly-Used Commands on Linux

---

## tmux

**Session**

```bash
tmux new -s <n>
```
> Create and open a new session named `<n>`

```bash
tmux new -s <n> -d
```
> Create a new session in the background (detached)

```bash
tmux ls
```
> List all active sessions

```bash
tmux attach -t <n>
```
> Reconnect to an existing session

```bash
tmux kill-session -t <n>
```
> Permanently close and delete a session

---

**Shortcuts** — prefix: `Ctrl+b`

| Action                | Keys              |
|-----------------------|-------------------|
| Detach session        | `Ctrl+b` → `d`    |
| New window            | `Ctrl+b` → `c`    |
| Next / Prev window    | `Ctrl+b` → `n/p`  |
| Split vertical        | `Ctrl+b` → `%`    |
| Split horizontal      | `Ctrl+b` → `"`    |
| Close pane            | `Ctrl+d`          |

---

## rclone

**Install**

```bash
curl https://rclone.org/install.sh | sudo bash
```
> Download and install rclone on your system

---

**Setup — Configure Google Drive remote**

```bash
rclone config
```
> Launch the interactive setup wizard to add a new remote

When prompted, follow these steps:

```
n
```
> Start adding a new remote

```
name> gdrive
```
> Name this remote `gdrive` (used in all commands below)

```
Storage> drive
```
> Select Google Drive as the storage type

```
client_id>
```
> Press Enter to skip (use rclone's default)

```
client_secret>
```
> Press Enter to skip (use rclone's default)

```
scope> 1
```
> Grant full read/write access to Google Drive

```
Use auto config? > y
```
> Opens your browser for Google account login — sign in and allow access

```
Configure as Shared Drive? > n
```
> Select `n` unless you are using a Google Shared/Team Drive

```
y
```
> Confirm and save the remote configuration

```
q
```
> Quit the config wizard

---

**Verify connection**

```bash
rclone lsd gdrive:
```
> List top-level directories on your Google Drive — confirms auth is working

---

**Upload — local → Google Drive**

```bash
rclone copy <local_path> gdrive:<remote_path> --progress
```
> Copy files from your machine to Google Drive, showing live transfer progress

**Download — Google Drive → local**

```bash
rclone copy gdrive:<remote_path> <local_path> --progress
```
> Copy files from Google Drive down to your local machine, showing live transfer progress

**Verify sync integrity**

```bash
rclone check <local_path> gdrive:<remote_path>
```
> Compare local and remote files to confirm they are identical (no upload/download needed)

---
