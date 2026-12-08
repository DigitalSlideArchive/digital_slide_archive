# Using Podman instead of Docker

The Digital Slide Archive compose files in `devops/dsa` (Girder 3) and
`devops/ver5` (Girder 5) are written for Docker, but they can be run with
rootless Podman.  Three things differ from a Docker deployment:

1. Podman has no daemon, so there is no `/var/run/docker.sock` on the host.
   The DSA needs a Docker-compatible socket to pull and run `slicer_cli_web`
   analysis containers.  Podman provides one once its API socket service is
   enabled, and the compose files must mount that socket instead.
2. Rootless Podman maps user ids through a user namespace.  Without
   `--userns=keep-id`, files the DSA writes to `assetstore`, `db`, and `logs`
   are owned by a sub-uid rather than by you.
3. `podman build` uses `TMPDIR` for scratch mounts, and both that directory and
   Podman's image storage must be on a local filesystem.

Everything below assumes rootless Podman on Ubuntu.  Other distributions
differ only in package names.

## Install Podman and a compose tool

Podman 4.7 or later is required.  That is the first release with the
`podman compose` command, and its default netavark networking lets the
containers reach each other by service name (`mongodb`, `memcached`,
`rabbitmq`) without extra plugins.  Check with `podman --version` after
installing.

On Ubuntu 24.04 and later, the packaged Podman is recent enough:

```bash
sudo apt install -y podman passt uidmap
```

Ubuntu 22.04 packages an older Podman that does not meet this requirement.
Install Podman from the Alvistack repository on the openSUSE Build Service
instead.  That repository also publishes hundreds of unrelated packages with a
high epoch, so pin it to the container packages first; otherwise a later
`apt upgrade` would replace system packages such as `git` with its copies:

```bash
sudo install -d /etc/apt/keyrings
curl -fsSL https://download.opensuse.org/repositories/home:/alvistack/xUbuntu_22.04/Release.key \
    | gpg --dearmor | sudo tee /etc/apt/keyrings/home_alvistack.gpg >/dev/null
echo "deb [signed-by=/etc/apt/keyrings/home_alvistack.gpg] https://download.opensuse.org/repositories/home:/alvistack/xUbuntu_22.04/ /" \
    | sudo tee /etc/apt/sources.list.d/home_alvistack.list
sudo tee /etc/apt/preferences.d/home_alvistack <<'EOP'
Package: *
Pin: origin download.opensuse.org
Pin-Priority: -1

Package: podman buildah skopeo conmon crun catatonit containers-common containers-storage containernetworking containernetworking-plugins podman-netavark podman-aardvark-dns passt slirp4netns
Pin: origin download.opensuse.org
Pin-Priority: 500
EOP
sudo apt update
sudo apt install -y podman passt uidmap
```

On either release, install `podman-compose` with uv so that the version does
not depend on what the distribution packages:

```bash
uv tool install podman-compose
```

`podman compose` (with a space) is a wrapper that runs whichever compose
provider it finds, so it works once `podman-compose` is installed and the two
commands are interchangeable.  The rest of this document uses
`podman-compose`.

## One-time host setup

Rootless Podman needs sub-uid and sub-gid ranges for your user.  Check for an
entry and add one if it is missing:

```bash
grep -q "^$USER:" /etc/subuid || \
    sudo usermod --add-subuids 100000-165535 --add-subgids 100000-165535 "$USER"
podman system migrate
```

`podman system migrate` restarts Podman's per-user namespace so a changed
mapping takes effect.  It is harmless if nothing changed.

Enable the Docker-compatible API socket for your user and keep user services
running after you log out.  Run this from a normal login session, not through
`sudo` or `su`:

```bash
systemctl --user enable --now podman.socket
sudo loginctl enable-linger "$USER"
export PODMAN_SOCK="/run/user/$(id -u)/podman/podman.sock"
curl --unix-socket "$PODMAN_SOCK" http://d/v1.40/version
```

The `curl` should print a JSON version document.  If you run Podman as root
instead, the socket is `/run/podman/podman.sock` and the `systemctl` command
is run without `--user`.

Podman resolves unqualified image names such as `dsarchive/dsa_common` or
`girder/tox-and-node` only if a search registry is configured.  Ubuntu's
package normally configures Docker Hub; if a pull or build stops to ask which
registry to use, add this once:

```bash
mkdir -p ~/.config/containers
printf 'unqualified-search-registries = ["docker.io"]\n' \
    >> ~/.config/containers/registries.conf
```

## Adjust the compose file

Get the repository and pick the stack you want:

```bash
git clone https://github.com/DigitalSlideArchive/digital_slide_archive.git
cd digital_slide_archive/devops/dsa      # Girder 3
# or
cd digital_slide_archive/devops/ver5     # Girder 5
```

Replace every mount of the Docker socket with the Podman socket.  The Girder 3
file has two (`girder` and `worker`); the Girder 5 file has three (`girder`,
`worker`, and `logging`):

```bash
sed -i "s#- /var/run/docker.sock:/var/run/docker.sock#- $PODMAN_SOCK:/var/run/docker.sock#" docker-compose.yml
grep -n docker.sock docker-compose.yml
```

Alternatively, put the substitution in a compose override file so the tracked
`docker-compose.yml` stays unmodified.

Also tell `podman-compose` not to group the services into a pod.  By default
it creates one, and the worker then cannot start analysis containers: it asks
for `network: container:<worker id>` so the analysis container can reach
`girder:8080`, and Podman refuses to join a container to the network namespace
of a pod member unless the new container is in the same pod, which the Docker
API cannot express.  Append this top-level block to the compose file:

```bash
printf '\nx-podman:\n  in_pod: false\n' >> docker-compose.yml
```

The same effect is available per invocation with `podman-compose --in-pod=false`.

## Environment

Set these in every shell that runs `podman-compose`:

```bash
export DSA_USER="$(id -u):$(id -g)"
export PODMAN_USERNS=keep-id
export TMPDIR=/tmp
```

- `DSA_USER` is required by the start scripts and is what Docker deployments
  set too.
- `PODMAN_USERNS=keep-id` keeps your host uid the same inside the containers.
  Podman reads it for every container it creates, so it applies to all
  services without editing the compose file.  The equivalent file setting is
  `userns = "keep-id"` under `[containers]` in
  `~/.config/containers/containers.conf`.
- `TMPDIR` is the directory the worker shares with analysis containers.  It
  must exist on the host and be on local disk.

## Build (optional)

The compose files pull the published image by default.  If you want to build
it yourself, first make sure `TMPDIR` and Podman's image storage are both on a
local filesystem.  Builds fail with errors such as
`creating directory ".../buildah.../mnt/rootfs": permission denied` when
either is on NFS or another network or shared mount:

```bash
podman info --format 'graphroot={{.Store.GraphRoot}} driver={{.Store.GraphDriverName}}'
stat -f -c '%T' "$(podman info --format '{{.Store.GraphRoot}}')"
stat -f -c '%T' "$TMPDIR"
```

If either reports `nfs` or similar, move it.  For `TMPDIR`, export a local
path before building.  For storage, write `~/.config/containers/storage.conf`
with a local `graphroot` and then run `podman system reset` (this discards any
existing rootless images):

```ini
[storage]
driver = "overlay"
graphroot = "/var/tmp/<user>/containers/storage"
runroot = "/run/user/<uid>/containers"
```

If the driver reports `vfs`, install the `fuse-overlayfs` package and add
`mount_program = "/usr/bin/fuse-overlayfs"` under `[storage.options.overlay]`;
the `vfs` driver copies every layer and will run out of space on an image this
size.

Then build.  Allow roughly 30 GB of free space and up to an hour:

```bash
podman-compose -p dsa build
```

Do not run `podman-compose pull` afterwards; it would fetch the Docker Hub
image alongside the one you built.

## Start

```bash
podman-compose -p dsa up -d
podman logs -f dsa_girder_1
```

The first start provisions the database and pulls the HistomicsTK analysis
image through the Podman socket, which takes several minutes.  Wait for
`==== Starting Girder ===` in the log, then open `http://localhost:8080` and
log in as `admin` with password `password`.

To verify that analysis jobs reach Podman, run any HistomicsTK task on an
image and watch `podman ps` on the host: the `dsarchive/histomicstk` container
appears as a rootless container under your user.

Stop with:

```bash
podman-compose -p dsa down
```

## Troubleshooting

**`statfs /run/docker.sock: no such file or directory`** when starting.  The
socket mounts still point at the Docker path.  See "Adjust the compose file".

**Girder container restarts repeatedly, or a reverse proxy reports a dead
upstream.**  Read `podman logs dsa_girder_1`.  The usual cause is
`Failed to pull and load images`: provisioning could not reach a Docker API
socket, so it could not pull the HistomicsTK image, and the start script does
not run Girder after a failed provision.  Fix the socket mount.  Removing the
socket mount makes the container start but reproduces this failure.

**Analysis jobs fail with
`container dependency <id> is part of a pod, but container is not`.**
`podman-compose` created a pod for the stack.  Add `x-podman: in_pod: false`
as described under "Adjust the compose file", then recreate the stack with
`podman-compose -p dsa down` and `up -d`.

**`Set the DSA_USER before starting`** in the Girder log, or the `mongodb`
container fails with `PLEASE SET DSA_USER`.  Export `DSA_USER` as above.

**`mongodb` exits with a permission error on `/data/db`.**
`PODMAN_USERNS=keep-id` was not set when the stack was created, so the `db`
directory is owned by a sub-uid.  Bring the stack down, fix ownership with
`podman unshare chown -R 0:0 db logs assetstore`, export the variable, and
start again.

**`sysctl` or `iptables` errors at the top of the Girder log.**  The start
script uses these for the FUSE mount and for localhost routing used by tests.
Rootless Podman cannot grant the needed capabilities.  The script continues
past them and the FUSE mount is optional, so they can be ignored unless you
need the Girder FUSE mount.

**Log driver errors on `up`.**  The compose files set `max-size` logging
options.  If Podman rejects them for its default `journald` driver, add
`log_driver = "k8s-file"` under `[containers]` in
`~/.config/containers/containers.conf`.

**Short-name resolution prompt or error during pull or build.**  See the
`registries.conf` note under "One-time host setup".
