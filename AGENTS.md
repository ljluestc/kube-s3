# kube-s3 — Agent Guide

## Project overview

This repository provides a Kubernetes pattern for **mounting an S3 bucket into pods using FUSE** (`s3fs-fuse`).

The core idea (as shown by the manifests in `yaml/`) is:

- Run a privileged DaemonSet that mounts S3 into a hostPath (`/mnt/data-s3-fs`).
- Use `mountPropagation: Bidirectional` so the mount becomes visible to other pods that also mount the same hostPath.

## Repository contents

- `Dockerfile`
  - Builds an Alpine-based image that compiles and installs `s3fs-fuse` (default `S3FS_VERSION=v1.93`).
  - Sets `MNT_POINT=/var/s3` and runs `/docker-entrypoint.sh`.
- `docker-entrypoint.sh`
  - Mounts `${S3_BUCKET}` to `${MNT_POINT}` using `s3fs`.
  - Supports credentials via env vars or IAM role.
- `yaml/daemonset.yaml`
  - DaemonSet `s3-provider` running the `s3fuse` container.
  - Runs privileged, mounts `/dev/fuse`, and mounts `/mnt/data-s3-fs` to `/var/s3` with `mountPropagation: Bidirectional`.
  - Loads env vars from a Secret named `s3-config`.
- `yaml/secret.yaml`
  - A sample `Secret` named `s3-config` (uses `stringData`).
- `yaml/example_pod.yaml`
  - A sample pod that mounts `/mnt/data-s3-fs` to `/var/s3` and runs a simple `ls /var/s3` liveness probe.
- `build.sh`
  - A helper script intended to build/push the image (push is commented out) and apply YAML manifests via `kubectl`.

## Key configuration / environment variables

### Container env vars

From `Dockerfile` / `docker-entrypoint.sh`:

- `MNT_POINT` (default `/var/s3`)
- `IAM_ROLE` (default `none`)
- `S3_REGION` (default empty string; passed to `s3fs` via `-o endpoint=...`)
- `S3_BUCKET` (required)
- `AWS_KEY`, `AWS_SECRET_KEY` (required when `IAM_ROLE=none`)
- `S3_ACL` (default `private`)

Behavior:

- If `IAM_ROLE == "none"`, the entrypoint writes `${AWS_KEY}:${AWS_SECRET_KEY}` to `/etc/passwd-s3fs` and mounts using credentials.
- Otherwise it mounts with `-o iam_role=${IAM_ROLE}`.

### Kubernetes mount propagation

This is the critical part of the pattern:

- `mountPropagation: Bidirectional`
- DaemonSet mounts a hostPath:
  - Host: `/mnt/data-s3-fs`
  - Container: `/var/s3`

Other pods can then mount the same hostPath and see the S3 filesystem.

## Build / deploy commands

### Deploy the example to a cluster

From the repo’s own README and scripts:

```bash
kubectl apply -f ./yaml/secret.yaml
kubectl apply -f ./yaml/daemonset.yaml
kubectl apply -f ./yaml/example_pod.yaml

kubectl get pods
kubectl exec -ti test-pd -- sh
ls -la /var/s3
```

### Using `build.sh`

`build.sh` is intended to be called with a version:

```bash
./build.sh 1.0
```

Notes:

- The `docker build` and `docker push` lines are currently commented out in `build.sh`.
- `build.sh` applies `./yaml/configmap_secrets.yaml`, but the repo contains `yaml/secret.yaml` and does not contain `yaml/configmap_secrets.yaml`.
  - `.gitignore` includes `configmap_secrets.yaml`, suggesting you may generate it locally.

## Testing

There are no tests in this repository as checked into the tree (no `pytest`, `go test`, etc.).

## Development conventions

- The DaemonSet requires elevated privileges (`privileged: true`) and access to `/dev/fuse`.
- The container relies on env vars for credentials. Do not hardcode secrets in YAML.

## Security considerations

- Credentials are passed via Kubernetes Secrets and environment variables.
- `.gitignore` includes:
  - `kubeconfig.yaml`
  - `configmap_secrets.yaml`

Treat any locally-generated kubeconfig or secret manifests as sensitive.

## Operational notes

### K3S + containerd mount propagation

The repository README includes a troubleshooting section for cases where the mount is visible inside the container but not on the host. It suggests making the host mountpoint shared:

```sh
sudo mkdir -p /mnt/data-s3-fs
sudo mount --bind /mnt/data-s3-fs /mnt/data-s3-fs
sudo mount --make-rshared /mnt/data-s3-fs
```

Then re-apply the manifests and verify the mount on the host.

## AI Agent Workflow

### 1. Requirements Discovery
- **Primary Source**: `PRD.md` (Always prioritize this if present).
- **Secondary**: `requirements.txt`, `README.md`, or specific task files.
- **Goal**: Understand the full scope before writing code.

### 2. Implementation Protocol
- **Branching**: Work on a dedicated feature branch (e.g., `feat/implementation-details`).
- **Development**:
  - Analyze code structure.
  - Implement changes in `src/` or relevant directories.
  - Adhere to existing code style.
- **Verification**:
  - Run build commands (see above).
  - Run test suite (see above).
  - Ensure no regressions.

### 3. Delivery
- **Commit**: Use conventional commits (e.g., `feat: ...`, `fix: ...`).
- **PR Creation**:
  - Push branch: `git push -u origin <branch-name>`
  - Create a Pull Request against the main branch.
  - Summary: Link to `PRD.md` requirements solved.

## Task Implementation
1. **Analyze Requirements**: Refer to `README.md` for detailed feature specifications and system design.
2. **Implementation**: Modify source code in the respective directories (e.g., `src/`, `internal/`).
3. **Verification**: Run provided build and test commands (see above) to ensure correctness.
4. **Push Changes**:
   - Commit changes: `git commit -m "feat: implement <feature>"`
   - Push to remote: `git push origin <branch-name>`
