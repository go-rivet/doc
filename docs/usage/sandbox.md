# Sandbox

A sandbox runs tasks in an isolated environment, limiting the files and
resources that tasks can access.

## Bubblewrap

### Install

Bubblewrap is available on Linux. On Ubuntu or Debian, install it with:

```bash
sudo apt-get install bubblewrap
```


!!! info

    **Ubuntu 24.04+ users:** Ubuntu restricts unprivileged user namespaces by default, which causes `bwrap` to fail with `bwrap: setting up uid map: Permission denied`.

    To allow `bwrap` to create sandboxes, add an AppArmor profile for it and reload AppArmor.



### Example

The following example shows how the Bubblewrap sandbox operates.
Create the following files:

```yaml title="project/Taskfile.yml"
version: 42

tasks:
  inside:
    cmds:
      - cmd: cat message.txt
  outside:
    cmds:
      - cmd: cat ../outside/message.txt
```

```text title="project/message.txt"
Inside the sandbox
```

```text title="outside/message.txt"
Outside the sandbox
```

Change into the `project` directory and run the tasks.

Access a file inside the sandbox:

```bash title="Run the Bubblewrap example 'inside'"
rivet --sandbox=bwrap inside
```

```text title="Expected output"
Inside the sandbox
```

Access a file outside the sandbox:

```bash title="Run the Bubblewrap example 'outside'"
rivet --sandbox=bwrap outside
```

```text title="Expected output"
cat: ../outside/message.txt: No such file or directory
```


### Configuration

Rivet creates a default configuration file at `.rivet/bwrap.args` in the current directory if one does not already exist. The file contains Bubblewrap arguments, one token per line. You can edit this file to customize the sandbox; Rivet will reuse it on subsequent runs.


With the default configuration:

- The current working directory is mounted read/write. The root Taskfile
  directory and Taskfile location are also made available read-only, except
  where a later mount, such as the working directory, overrides them.
- Existing system directories such as `/usr` and `/etc`, and existing
  absolute directories in `PATH`, are mounted read-only. This makes system
  binaries such as `/usr/bin/cat` available.
- Other host paths are not mounted by default, though files in your home directory
  will still be accessible if they fall under an included mount (such as ~/.local/bin
  via PATH, or if your current working directory is inside $HOME).
- The sandbox has its own `/tmp`, `/proc`, and `/dev`.
- Network access is not blocked. Environment variables are passed through, so
  tasks can access inherited secrets even when their files are not mounted.

Review the generated arguments and adjust them for your needs. The sandbox
does not, by default, protect network access or environment secrets.
