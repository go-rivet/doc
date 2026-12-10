# Sandbox

A sandbox runs tasks in an isolated environment, limiting the files and
resources that a task can access.

Sandbox configurations are located under `{working_dir}/.rivet`. If a configuration file
is not found in that location, then a default configuration file is created. This file can be edited as required.

!!! info

    The `.rivet` directory is mounted into the running sandbox as a read-only directory. This protects the sandbox configuration from modification by the sandboxed task.

## Example

This example works with either backend. Create the following files:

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

Change into the `project` directory. Run either command to read a file in the
working directory:

```bash title="Run with Bubblewrap"
rivet --sandbox=bwrap inside
```

```bash title="Run with Docker"
rivet --sandbox=docker inside
```

Both print:

```text title="Expected output"
Inside the sandbox
```

Run either command to try to read a file outside the working directory:

```bash title="Run with Bubblewrap"
rivet --sandbox=bwrap outside
```

```bash title="Run with Docker"
rivet --sandbox=docker outside
```

Both fail because the file is not available in the sandbox:

```text title="Expected output"
cat: ../outside/message.txt: No such file or directory
```

## Bubblewrap

### Install

Bubblewrap is available on Linux. On Ubuntu or Debian, install it with:

```bash
sudo apt-get install bubblewrap
```

!!! info

    **Ubuntu 24.04+ users:** Ubuntu restricts unprivileged user namespaces by default, which causes `bwrap` to fail with `bwrap: setting up uid map: Permission denied`.

    To allow `bwrap` to create sandboxes, add an AppArmor profile for it and reload AppArmor.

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


## Docker

### Install

Install [Docker Engine](https://docs.docker.com/engine/install/) or Docker
Desktop, and make sure the `docker` CLI is available in your `PATH` and can
connect to a running Docker daemon.

### Configuration

Rivet creates a default configuration file at `.rivet/docker.yml` in the
current working directory if one does not already exist. Edit this YAML file
to customize the Docker sandbox; Rivet reuses it on subsequent runs.

```yaml title=".rivet/docker.yml"
image: ghcr.io/go-rivet/rivet:latest-alpine
entrypoint: /usr/local/bin/rivet
network: bridge
pass_environment: true
mounts:
  # - source: ../shared-data
  #   target: /shared-data
  #   read_only: true
run_args: []
```

The default image includes Rivet and common command-line tools. Use an image
that contains a compatible Rivet binary and any commands required by your
tasks. Set the `RIVET_SANDBOX_DOCKER_IMAGE` process environment variable to
override the configured image; values in task environment files do not
override it.

!!! info

    The (default) sandbox docker image can be set via the `RIVET_SANDBOX_DOCKER_IMAGE`
    environment variable, and overridden in the configuration file. This environment
    variable cannot be adjusted by the task running in the sandbox.

Configuration options:

- `image`: Docker image to run. Defaults to `ghcr.io/go-rivet/rivet:latest-alpine`.
- `entrypoint`: Rivet executable inside the image. Defaults to
  `/usr/local/bin/rivet`.
- `network`: Docker network mode. Defaults to `bridge`; set it to `none` to
  disable network access.
- `pass_environment`: pass the host process environment into the container.
  Defaults to `true`. Disable it if tasks should not inherit host environment
  variables, including secrets.
- `mounts`: additional bind mounts. Each mount requires a host `source` and
  an absolute container `target`; relative sources are resolved from the
  working directory. Mounts are writable unless `read_only: true`.
- `run_args`: extra arguments appended to `docker run`, for example
  `["--user", "1000:1000"]` to override the default host UID and GID.

With the default configuration:

- The working directory is mounted read/write. The root Taskfile directory
  and Taskfile location are mounted read-only when available; later mounts at
  the same target replace earlier ones.
- The container runs with the host user's UID and GID, and the working
  directory must be writable by that user.
