# Stash FileMonitor Docker

Run the Stash [FileMonitor](https://github.com/David-Maisonave/Axter-Stash) plugin as an always-on container on Unraid. FileMonitor watches your media folders and tells Stash to scan when files are added, renamed, or deleted. You do not have to wait for a scheduled library scan.

> **This project is only a wrapper.** It does not include, fork, or change FileMonitor. FileMonitor is created and maintained by David Maisonave in [Axter-Stash](https://github.com/David-Maisonave/Axter-Stash) and published through [stashapp/CommunityScripts](https://github.com/stashapp/CommunityScripts). Report plugin bugs upstream. Report container or template bugs [here](https://github.com/stephondoestech/stash-filemonitor-docker/issues).

## Why a separate container?

FileMonitor can run as a Stash task, but it then stops when Stash restarts. In service mode it needs Python and its packages on the machine that runs it. Unraid has no Python on the host, and the official Stash image does not keep extra packages between updates.

This image supplies Python and the FileMonitor packages. It runs the `filemonitor.py` that Stash already installed. When Stash updates the plugin, the container uses the new version after a restart. You do not need to rebuild the image.

## How it works

```
Unraid share ──bind mount (ro)──▶ stash-filemonitor ──GraphQL──▶ Stash
/mnt/user/Media                   /data                           library: /data
                                  watchdog (inotify) events        metadataScan / clean
```

1. On start, FileMonitor asks Stash for its library paths.
2. It watches those paths **inside this container**.
3. On a change, it calls the Stash API to scan or clean that path.

The paths must therefore be the same in both containers. If Stash sees your media at `/data`, this container must also mount it at `/data`.

## Requirements

- Unraid 6.12 or later, with Stash running in Docker.
- The FileMonitor plugin installed in Stash: **Settings → Plugins → Available Plugins → CommunityScripts → FileMonitor**.
- A Stash API key (**Settings → Security → API Key**) if Stash has a username and password set.

## Install on Unraid

### Option 1: Community Applications

> Pending CA approval. Until then, use option 2.

1. Go to **Apps** and search for `stash-filemonitor`.
2. Click **Install**. Then do the configuration steps below.

### Option 2: Template URL

1. Open a terminal on Unraid and download the template:

   ```sh
   wget -O /boot/config/plugins/dockerMan/templates-user/my-stash-filemonitor.xml \
     https://raw.githubusercontent.com/stephondoestech/stash-filemonitor-docker/main/unraid-template.xml
   ```

2. Go to **Docker → Add Container** and choose **stash-filemonitor** from the **Template** list.

### Configure the template

| Setting | What to enter |
|---|---|
| **FileMonitor Plugin Directory** | The plugin folder that Stash created. With the default Stash template this is `/mnt/user/appdata/stash/plugins/community/filemonitor`. It must contain `filemonitor.py`. |
| **Media Path** | Host: your media share, for example `/mnt/user/Media`. Container: **the same path your Stash container uses**, for example `/data`. Click **Edit** on the path to change the container side. |
| **Stash URL** | `http://127.0.0.1:9999` for most installs. Do not add `/graphql`. |
| **Stash API Key** | Your Stash API key, if Stash needs a login. |
| **Allow Docker Runtime** | `true`. See [Docker guard](#docker-guard). |

If Stash has more than one library folder, add one **Path** for each folder. Use **Add another Path, Port, Variable, Label or Device**. Give each path the same container path that Stash uses.

Click **Apply**.

### Find the paths Stash uses

- In Stash, go to **Settings → Library**. The paths listed there are the container paths to use.
- On Unraid, go to **Docker → Stash → Edit**. Each path mapping shows the host side and the container side.

## Verify it works

1. Open the log: **Docker → stash-filemonitor → Logs**, or run `docker logs -f stash-filemonitor`.
2. Look for the start lines, which include `Starting FileMonitor with STASH_URL=...` and `Docker guard shim: true`.
3. Copy a test video into your media share.
4. Make sure the log shows the event and Stash shows the new scene within about a minute.
5. Rename the file and then delete it. Make sure Stash updates and then removes the scene.

FileMonitor also writes `filemonitor.log` in the plugin directory.

## Docker guard

Upstream FileMonitor stops when it detects Docker. In some Docker setups, file events do not reach the container, for example Docker Desktop on macOS or Windows, or network mounts.

On Unraid, local shares are bind-mounted into the container and inotify events work. When `FILEMONITOR_ALLOW_DOCKER=true`, the container runs FileMonitor through a small shim. The shim turns off only the Docker check. The default is `false`, so you must turn it on yourself and test file events with the steps in [Verify it works](#verify-it-works).

## Unraid notes

- **Use `/mnt/user/...` paths, not `/mnt/diskX/...`.** inotify sees only changes made through the mount that the container watches. If a tool writes straight to `/mnt/disk1`, the change does not reach a watch on `/mnt/user`.
- **The mover does not cause rescans.** The mover moves files between cache and array, and the `/mnt/user` path stays the same.
- **Large libraries can use up inotify watches.** Each folder uses one watch. If the log shows `inotify watch limit reached` or `No space left on device`, increase the limit. Add this line to `/boot/config/go` so it stays after a reboot:

  ```sh
  sysctl -w fs.inotify.max_user_watches=1048576
  ```

  The **Tips and Tweaks** plugin can also set this value.
- **SMB and NFS writes work.** Unraid writes them through `/mnt/user`, so the container sees them.

## Settings reference

| Variable | Default | Description |
|---|---|---|
| `STASH_URL` | *(required)* | Base URL of Stash. If the port is missing, the wrapper adds `:80` or `:443`. |
| `STASH_API_KEY` | *(empty)* | Stash API key. The log shows it as `[redacted]`. |
| `FILEMONITOR_ALLOW_DOCKER` | `false` | Set `true` to turn off the upstream Docker check. |
| `FILEMONITOR_DOCKER_CONFIG` | *(empty)* | Path inside the container to a compose file for FileMonitor `--docker` path translation. Use it only if you cannot make the paths match. |
| `FILEMONITOR_TRACE` | `false` | Set `true` to pass `--trace` for debug logs. |
| `FILEMONITOR_DIR` | `/filemonitor` | Plugin path inside the container. You rarely need to change it. |

| Container path | Mode | Description |
|---|---|---|
| `/filemonitor` | rw | The FileMonitor plugin folder that Stash installed. |
| `/data` (or your Stash path) | ro | The media to watch. |

FileMonitor reads its other settings, such as scan delay, excluded paths, and scheduled tasks, from `filemonitor_config.py` in the plugin folder. Edit that file and then restart the container. Upstream documents these settings in the [FileMonitor README](https://github.com/David-Maisonave/Axter-Stash/tree/main/plugins/FileMonitor).

## Troubleshooting

| Symptom | Cause and fix |
|---|---|
| `filemonitor.py was not found` | The plugin path is wrong, or the plugin is not installed. Install FileMonitor in Stash and check the **FileMonitor Plugin Directory** path. |
| The container exits right after it starts and the log mentions Docker | The upstream Docker check stopped FileMonitor. Set **Allow Docker Runtime** to `true`. |
| `STASH_URL must start with http:// or https://` | Add the scheme, for example `http://127.0.0.1:9999`. |
| Connection refused or timeout | Stash is not reachable from the host network. Open the URL in a terminal on Unraid with `curl -I http://127.0.0.1:9999`. If Stash runs on a custom bridge without a published port, use its LAN IP and port. |
| 401 or 403 from Stash | The API key is missing or wrong. |
| The container runs but no events appear | The container path does not match Stash, the file was written to `/mnt/diskX`, or the inotify limit was reached. See [Unraid notes](#unraid-notes). |
| Scans start but Stash says the path is not in the library | The container path does not match the Stash library path. Fix the **Media Path** container side. |

To get more detail, set **Trace Mode** to `true` and check both the container log and `filemonitor.log`.

## Run without the template

```sh
docker run -d \
  --name stash-filemonitor \
  --restart unless-stopped \
  --network host \
  -e STASH_URL="http://127.0.0.1:9999" \
  -e STASH_API_KEY="YOUR_API_KEY" \
  -e FILEMONITOR_ALLOW_DOCKER="true" \
  -v /mnt/user/appdata/stash/plugins/community/filemonitor:/filemonitor:rw \
  -v /mnt/user/Media:/data:ro \
  stephondoestech/stash-filemonitor:latest
```

Or use the Makefile on the Unraid host:

```sh
cp .env.example .env   # set STASH_URL, STASH_API_KEY, and the paths
make run               # make logs, make restart, make shell
```

## Build locally

```sh
docker build -t stash-filemonitor:local .
```

Set `IMAGE=stash-filemonitor:local` in `.env` to use the local build with the Makefile.

## Publishing (maintainers)

`.github/workflows/dockerhub.yml` builds `linux/amd64` and `linux/arm64` images on pull requests. It pushes to Docker Hub on `main`, on `v*.*.*` tags, and on manual runs. Set these repository secrets:

- `DOCKER_USERNAME`
- `DOCKER_TOKEN`

Tags: `latest` (default branch), `sha-<commit>`, and semantic versions from `vX.Y.Z` tags.

## License

MIT for this wrapper. FileMonitor has its own license upstream.
