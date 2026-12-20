# Muster releases

Muster runs GitHub Actions jobs on a pool of machines you own. This repository publishes installation instructions and signed Linux amd64 executables; the source repository is private. The executable contains compiled code, dashboard files, Kubernetes manifests, and policies.

## Terms of use

Copyright Swenor Consulting. All rights reserved. Invited users may install and use the published releases on machines they own or control, free of charge until further notice. No redistribution. Provided as is, without warranty.

## Add a machine from Hosted Muster

On the machine, sign in as your normal user. For either method below, work
from a directory only you can write, such as a private directory in your
home. Do not run these commands from a shared writable directory.

In **Your machines**, choose **+ Add New Machine**. If Hosted shows **View the
script**, it should open the same versioned URL as the command, without the
key. Compare the entire command before pasting it on the machine:

```sh
curl -fsSL https://get.muster.swenor.app/vX.Y.Z | sh -s -- <KEY>
```

Use the exact published version shown by Hosted. For an existing pool this is
the version serving that pool, not necessarily the newest one. The path must
be exactly `/vX.Y.Z`: three decimal numbers, no leading zeroes except `0`, and
no extra path, escaping, query or fragment. After `--` there must be one space
followed by one 32-character key made only of ASCII `A–Z` and `2–7`, with
nothing else. Do not edit the command to force a different version.

### Supported Hosted installers

- [v0.7.0](https://get.muster.swenor.app/v0.7.0)
- [v0.6.0](https://get.muster.swenor.app/v0.6.0)
- [v0.5.0](https://get.muster.swenor.app/v0.5.0)
- [v0.4.0](https://get.muster.swenor.app/v0.4.0)
- [v0.3.0](https://get.muster.swenor.app/v0.3.0)

### Download and inspect first

Replace `vX.Y.Z` with the exact version from Hosted and run:

```sh
(
  set -eu
  work=$(mktemp ./.muster-install.XXXXXXXX)
  trap 'rm -f -- "$work"' EXIT
  status=$(curl --disable -fsS --proto '=https' --write-out '%{http_code}' \
    --output "$work" https://get.muster.swenor.app/vX.Y.Z)
  if [ "$status" != 200 ]; then
    printf 'Installer download returned HTTP %s, expected direct HTTP 200.\n' "$status" >&2
    exit 1
  fi
  ln -T -- "$work" muster-install.sh
)
```

Proceed only if the command succeeds. It leaves `muster-install.sh` only
after a successful direct download and refuses to replace an existing file.
Read the new file, then run `sh ./muster-install.sh <KEY>` as your normal user,
substituting the same single key. The script verifies the binary's signed
checksum before using `sudo` for `muster add`. The signature covers the
binary, not the script; the script itself can access your files.

Keep normal HTTPS certificate checks enabled. The short command follows
redirects and uses your curl settings, but the official URL must serve the
script directly. Do not use an unexpected URL, a redirect or settings that
weaken certificate checks.

Do not share the command or its key. The key can appear in shell history or the
process list. It can add one machine and expires after 15 minutes. A complete
piped script can start setup even if curl later reports an error. Check the
terminal output and **Your machines** before trying again; if setup is already
recorded, use the local recovery instructions instead of redeeming another key.

## First native install

Use a dedicated amd64 Ubuntu 24.04 LTS or newer server with kernel 6.8 or newer, systemd, cgroup v2, AppArmor, and the nft-backed iptables alternatives. Use a directly reachable DNS name for the server, allow outbound HTTPS for GitHub and image downloads, and restrict TCP 6443 to trusted clients. The server needs `curl`, `openssh-client`, `ipset`, and kernel-matched `bpftool` 7.3 or newer. On Ubuntu 24.04 install the matching `linux-tools-$(uname -r)` package; on Ubuntu 26.04 install `bpftool`.

Use a pool only for machines and projects under the same owner. Do not assign fork-triggered jobs to organization-level Muster runners, even with GitHub fork workflow approval. Exclude indirect triggers, including `pull_request_target` and downstream `workflow_run`. If you cannot exclude all fork paths before assignment, do not give that repository access to the runners.

Create and install a GitHub App on the organization you want to serve. Grant it organization-level **Self-hosted runners: Read and write** and repository-level **Actions: Read**. Save its private key on the server in a mode-0600 file. Create `pool.yaml` with your organization, App ID, and installation ID:

```yaml
scope:
  organizations: [my-org]
sizes:
  3c-16g: { memory: 16Gi, processors: 3, upTo: 8, disk: 24Gi }
githubApp:
  id: 123
  installations:
    my-org: 456
  keyFile: /etc/muster/github-app.pem
```

Once [v0.1.0 is published](https://github.com/swenor-consulting/muster-releases/releases/tag/v0.1.0), run this from a directory only you can write, alongside `pool.yaml`. Replace `muster.example.com` with your control server's DNS name. The public key is pinned below; do not download another key with the release.

```sh
(
  set -eu
  release=v0.1.0
  base="https://github.com/swenor-consulting/muster-releases/releases/download/$release"
  work=$(mktemp -d ./.muster-release.XXXXXXXX)
  trap 'rm -rf -- "$work"' EXIT
  download() {
    curl --disable --fail --silent --show-error --location \
      --proto '=https' --proto-redir '=https' --max-time 300 --max-filesize 268435456 \
      --output "$work/$1" "$base/$1"
  }
  download SHA256SUMS
  download SHA256SUMS.sig
  printf '%s\n' 'muster-release ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIFe4DJqo3z0Q9RKp5Q3r8XgbKLP9QVbeRrGJ9DRysoTS' \
    > "$work/allowed_signers"
  ssh-keygen -Y verify -f "$work/allowed_signers" -I muster-release \
    -n "muster-release-$release" -s "$work/SHA256SUMS.sig" < "$work/SHA256SUMS"
  download muster-linux-amd64
  (cd "$work" && sha256sum muster-linux-amd64) > "$work/observed"
  cmp "$work/SHA256SUMS" "$work/observed"
  chmod 0755 "$work/muster-linux-amd64"
  ln -T -- "$work/muster-linux-amd64" ./muster
  sudo ./muster install --address muster.example.com --config pool.yaml
)
```

Keep the verified `./muster` for status and reconciliation. The bootstrap does not replace an existing `./muster`.

## Upgrade a joined pool

These steps apply to an enrolled native pool without an artifact store, cache
budget, or cache reservation. Before preparing maintenance credentials, stop
if a dedicated privileged Docker worker is still joined, even if withdrawn.
Remove it using the serving release's procedure before upgrading. Never copy a
pool kubeconfig to that worker.

Use these steps only when the target release supports an in-place upgrade from
your installed release and retains the installed k3s and Cilium versions.
Complete any target release prerequisites before the first `install`. If you
cannot confirm the upgrade path, or an upgrade is already open, stop before
running an install or join. This is not a migration or reinstall procedure.

1. Keep the serving binary and a verified backup. Keep the same `pool.yaml`,
   install arguments, and worker settings throughout. Do not add or remove
   nodes or run cache maintenance until the upgrade finishes.
2. On each machine, in a directory only trusted users can write, fetch the
   target binary using the serving build. Replace `vX.Y.Z` with the exact
   supported target version:

   ```sh
   ./muster release fetch vX.Y.Z --output ./muster-next
   ```

   Fetch verifies the signed release and checksum and does not replace
   an existing file or run the target binary.
3. On the main machine, run `sudo ./muster-next install` with the same
   arguments and configuration as the serving install. Wait for it to finish.
4. On each worker, one at a time, run the target build with the pool's
   authorized maintenance kubeconfig:

   ```sh
   sudo ./muster-next join --kubeconfig /root/muster-pool.kubeconfig
   ```

   For this uncached native procedure, use a delegated kubeconfig with the
   pool CA. It needs to list Nodes and pods, get the control and worker Nodes,
   patch the worker Node, and read the machine-agent DaemonSet and
   `muster-overlay-probe` Deployment. In namespace `muster`, allow get and
   update on the `muster-upgrade` Lease. Keep the kubeconfig root-owned with
   mode `0600`; delete the worker copy immediately after the command. No join
   token is needed. Wait for each worker's step to finish before starting the next.
5. On the main machine, repeat the target `install` with those same arguments
   to change the dashboard revision.

Use `muster status` to see the recorded phase. If a command stops before its
step finishes, preserve that phase and both binaries. Resolve the interrupted
step before retrying; do not run `install` or `join` from the older binary.
