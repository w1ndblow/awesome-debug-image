# awesome-debug-image

A Docker image packed with tools for debugging Kubernetes workloads and nodes
via [`kubectl debug`](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_debug/).

`kubectl debug` lets you debug without touching manifests or restarting pods:
a debug container starts next to your application (ephemeral container) or on
the node itself, with profilers, tracing and networking tools immediately
available — which is exactly what this image is built for.

The image is published to Docker Hub (`windblow/awesome-debug`) and GitHub
Container Registry (`ghcr.io/<owner>/awesome-debug`); release builds are
triggered automatically by `v*` tags.

**Documentation:** [README.ru.md](README.ru.md) — Russian version of this document.

## What's inside

| Category | Tools |
|---|---|
| Tracing & profiling | `bpftrace`, BCC tools (`bpfcc-tools`), `perf` (linux-perf), FlameGraph (`flamegraph.pl` and friends), `pmc-cloud-tools` |
| System monitoring | `sysstat` (`iostat`, `mpstat`, `pidstat`, …), `irqtop` |
| Misc | `git`, `curl`, `bc`, `fish` (default shell), `systemtap-sdt-dev`, `libboost-all-dev` |
| Cloud / S3 | AWS CLI v2, `s3_bench.sh` — S3 bucket latency and throughput benchmark |

## Building

Build locally from source:

```bash
docker build -t awesome-debug:local .
```

Build a multi-arch version and publish it (for manual publishing; in CI this
is done by `release.yml`):

```bash
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t <registry>/awesome-debug:v0.1.0 \
  --push .
```

## Testing

The tests are written with [pytest](https://docs.pytest.org/) +
[testinfra](https://testinfra.readthedocs.io/). They build the image from the
local `Dockerfile`, start a container from it and verify that all the required
utilities (`aws`, `curl`, `dd`, `awk`, `bc`) are available in `$PATH`.

```bash
pip install pytest testinfra
pytest tests/ -v
```

> A running Docker daemon is required on the machine where the tests run.

## Usage

### Debugging a pod (ephemeral container)

Starts a debug container inside an already running pod — no application
restart needed:

```bash
# Interactive debug session in pod mypod
kubectl debug mypod -it --image=windblow/awesome-debug:v0.1.0

# Same, with an explicit debug container name
kubectl debug --image=windblow/awesome-debug:v0.1.0 -c debugger mypod

# Debug container sharing the process namespace with the app container
# (application processes are visible; perf/strace work by PID)
kubectl debug mypod -it --image=windblow/awesome-debug:v0.1.0 --target=app -c debugger

# Pass environment variables (e.g. AWS credentials)
kubectl debug mypod -it --image=windblow/awesome-debug:v0.1.0 \
  --env AWS_ACCESS_KEY_ID=... --env AWS_SECRET_ACCESS_KEY=... --env AWS_DEFAULT_REGION=...
```

> Ephemeral containers are available in Kubernetes since v1.23 (GA). On older
> clusters use the `--copy-to` variant below.

### Debugging via a pod copy

```bash
# A copy of mypod with an added debug container
kubectl debug mypod -it --image=windblow/awesome-debug:v0.1.0 --copy-to=my-debugger

# A copy of mypod with all containers replaced by the debug image
kubectl debug mypod --copy-to=my-debugger --set-image=*=windblow/awesome-debug:v0.1.0

# A copy with an added debug container and a replaced image of specific containers
kubectl debug mypod -it --copy-to=my-debugger \
  --image=windblow/awesome-debug:v0.1.0 \
  --set-image=app=app:debug,sidecar=sidecar:debug
```

Useful `--copy-to` options: `--same-node` (schedule the copy on the same node),
`--replace` (delete the original pod), `--share-processes` (enabled by default).

### Node debugging

The container runs in the host namespaces (network, pid), and the node
filesystem is mounted at `/host`:

```bash
kubectl debug node/mynode -it --image=windblow/awesome-debug:v0.1.0

# examples inside: inspect node logs, CPU/IRQ load
ls /host/var/log/pods
pidstat 1 10
irqtop
```

> Access to the kernel (`perf`, bpftrace, etc.) may require an elevated
> profile: `--profile=sysadmin` or `--profile=netadmin`. Available values:
> `general` (default), `baseline`, `restricted`, `netadmin`, `sysadmin`.

### Example: CPU flame graph of a process

```bash
# 1. Start a debug container sharing the process namespace
kubectl debug mypod -it --image=windblow/awesome-debug:v0.1.0 --target=app -c debugger

# 2. Inside the container: record a profile and build a flame graph
PID=$(pgrep -f my-app)
perf record -F 99 -p "$PID" -g -- sleep 30
perf script | stackcollapse-perf.pl | flamegraph.pl > /tmp/flame.svg

# 3. Copy the file to your local machine
kubectl cp mypod:/tmp/flame.svg ./flame.svg -c debugger
```

### Example: S3 benchmark

Inside the debug container (configured AWS credentials required, see `--env`
above):

```bash
s3_bench.sh --bucket my-bucket:eu-west-1 --bucket other-bucket:us-east-1 --sizes 1,10,100
```

The script measures latency (HEAD requests), upload/download speed for each
file size and writes the results to CSV. Running it from different hosts with
different `--label` values lets you compare regions/clients (see
`s3_bench.sh --help` and the comments in `scripts/s3_bench.sh`).

## CI and releases

There are two workflows in `.github/workflows`:

- `docker-image.yml` — builds the image on pushes to `main` and in pull requests.
- `release.yml` — triggered by a pushed `v*` tag: runs the tests, builds the
  image and publishes it with that tag and `latest` to Docker Hub and ghcr.io.

Cutting a new release:

```bash
git tag v0.2.0
git push --tags origin
```

To publish to Docker Hub, the `DOCKERHUBPASS` secret must be configured in the
repository secrets (publishing to ghcr.io works automatically via
`GITHUB_TOKEN`).

## License

The materials are distributed under the [CC BY 4.0](./LICENSE) license.

You are free to use, modify and distribute this image and its parts, but when
using/distributing it you are asked to give credit and link to the source
repository — this is a requirement of the license (Section 3(a)), and it is
also the preferred behavior from the author's perspective.
