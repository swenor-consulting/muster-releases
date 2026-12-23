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

### Before you paste the command

Use an amd64 machine running Ubuntu 24.04 LTS or newer, with kernel 6.8 or
newer, systemd, cgroup v2, AppArmor, and the nft-backed iptables alternatives.
You need `curl`, `sudo`, and outbound HTTPS. Existing Kubernetes or another
CNI is not supported. No DNS name is needed.

Before adding, configure and enable UFW yourself with default-deny incoming.
For stock OpenSSH, run `sudo ufw allow OpenSSH` before `sudo ufw enable` to keep
remote access; for a custom SSH service, allow its actual endpoint instead.
The command stops before using your one-time key if UFW is inactive.

For **v0.9.0 and later**, that is all you need to do in UFW. The command also
checks that the incoming default is deny. The Hosted installer adds the
narrow IPv4 rules it needs for the pool, and local
uninstall or leave removes only rules added by Muster. Existing rules,
including equivalent rules you added for an older release, stay in place.
Pause other tools that change UFW while adding, upgrading, or removing a
machine. Manual native install and join still use operator-managed firewall
rules.

#### Extra UFW rules for v0.8.0 and earlier

If the Hosted command is pinned to v0.8.0 or earlier, add the following
rules yourself. Do not remove them just because you upgrade.

On the main machine, permit system pods from `10.42.0.0/16` to reach the local
API and kubelet, and allow pod forwarding. Keep UFW and its existing rules enabled:

```sh
sudo ufw allow proto tcp from 10.42.0.0/16 to any port 6443,10250
sudo ufw route allow from 10.42.0.0/16
```

On each later machine, allow required system pods from `10.42.0.0/16` to reach
the kubelet on TCP 10250 and allow their forwarding on the actual Cilium pod
paths. With UFW:

```sh
sudo ufw allow proto tcp from 10.42.0.0/16 to any port 10250
sudo ufw route allow from 10.42.0.0/16
```

Prevent spoofed Pod CIDR sources on the physical network. On the main machine
and each later machine, also allow inbound VXLAN only after Cilium has
decrypted it:

```sh
sudo ufw allow in on cilium_wg0 proto udp to any port 8472
```

Do not allow UDP 8472 on `muster0` or on a physical interface.

#### Main and worker requirements

The main machine needs at least two CPUs, room for a 1 GiB job after system
reservations, and at least 4 GiB of allocatable temporary storage for the
starting job size. For first-time GitHub App setup, use a physical main machine
or a VM with hardware virtualization.

A later machine needs a hostname of at most 63 characters, and the same Ubuntu,
kernel and AppArmor setup as the main machine. Check for `ipset`, `iproute2`,
`nftables`, `iptables`, `apparmor`, `curl` and `wireguard-tools`. For `bpftool`,
use `linux-tools-$(uname -r)` on Ubuntu 24.04 or `bpftool` on Ubuntu 26.04 and
newer. Existing Docker bridges, published ports and containers can stay in use.
You do not copy a join credential or run a command on the main machine to add
a later machine.

### Check the GitHub pages

Compare the pool's App with GitHub's Install page:

- Organization — Self-hosted runners: Read and write
- Repository — Actions: Read
- Repository — Metadata: Read
- Repository — Contents: Read (only if the pool needs it for a Kamal deploy size or the compiler cache writer)

Install only your own pool's App. Start from **Add GitHub App** (or **Connect
GitHub** on first visit) for a pool whose first machine you added yourself,
or from the address printed by the install command on your own machine.
On GitHub, check that you are installing the App you just created for this pool
on the organization you chose, not an existing App someone else tells you to
install. Matching permissions alone do not identify the App. Do not approve any
other permissions. This list is for an organization App, not a separately
configured personal-account App.

GitHub sign-in asks only for read-only access to organizations and teams.
Do not approve a sign-in page that asks for anything else.

Compare commands with this README before running them. The add-machine command
is the only one with a version and a one-time value supplied by the site.
Never enter a secret, token, password, code, or an address shown by a command
or your browser into a page that asks for it. Hosted Muster does not ask you
to paste any of those.

### Add GitHub organization

Use **Add GitHub organization** in Hosted Muster to connect a further
organization to a pool on v0.8.0 or later. Compare the permissions above before
approving the App on GitHub.

In the steps below, use the verified `muster` binary currently serving the
pool. If you have not upgraded since setting the main machine up from Hosted,
run `sudo /var/lib/muster-machine-add/muster confirm-github-app` and use the
same absolute path for `install`. The Hosted installer does not put `muster`
on your PATH.

After installing a further organization's App on GitHub, run
`sudo muster confirm-github-app` in a terminal on the main machine. Check
the organization, App, and installation it displays before typing `yes`.
The pool cannot take jobs for that organization until you confirm it.
To remove it later, remove the organization from `scope.organizations` and
its entry from `githubOrganizationApps`, then run `sudo muster install` with
the updated pool configuration. This does not disconnect the other Apps.

### Supported Hosted installers

- [v0.9.0](https://get.muster.swenor.app/v0.9.0)
- [v0.8.0](https://get.muster.swenor.app/v0.8.0)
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

### Continue an interrupted Hosted setup

If local setup stops after Hosted confirmed admission, run
`sudo /var/lib/muster-machine-add/muster add` with no key if prompted to
continue. If the command could not confirm the one-off NetBird login, continue
only once the peer connects. Neither one-off key is submitted again. If Hosted
admission is uncertain, check **Your machines** before requesting a new command.

### Remove a machine added from Hosted Muster

Remove the other machines before removing the main machine.

For a reachable worker, use **Let it finish, then remove** if the removal
guide offers it. Run the `withdraw` step below on the main machine when
prompted. Wait for the guide to confirm that assigned jobs have finished.
Stop and disable `k3s-agent.service` on the worker when prompted, then choose
**Confirm guided removal**. After Hosted confirms removal, run the local
cleanup command below. If the guide cannot get a current check-in, do not
follow earlier stop instructions. Use the README steps below if guided
removal is not available.

- **Main machine:** save any changes to the generated pool file, then run
  `uninstall` with sudo from the verified build currently serving the pool.
  Run `sudo /var/lib/muster-machine-add/muster uninstall` only if you have not
  upgraded since setup. Uninstall the main machine before removing it in
  **Your machines** or rebooting it during offboarding.
- **Reachable Hosted worker:** on the main machine, run `withdraw --node NODE`
  with sudo from the verified build currently serving the pool. If the main
  machine has not been upgraded since setup, run
  `sudo /var/lib/muster-machine-add/muster withdraw --node NODE`.
  Use the exact Kubernetes Node name.
  Keep the worker agent running while its jobs finish. On the main machine,
  wait until this shows no unfinished runner pods:

  ```sh
  sudo k3s kubectl get pods -A -l app.kubernetes.io/component=runner \
    --field-selector spec.nodeName=NODE,status.phase!=Succeeded,status.phase!=Failed
  ```

  Stop and disable the worker agent with
  `sudo systemctl disable --now k3s-agent.service`. Use **Remove machine** in
  **Your machines**, then run
  `sudo /var/lib/muster-machine-add/muster leave --local-cleanup` on the worker.
  Coordinated leave is not available for Hosted-added workers. If local cleanup
  reports remaining runtime processes, reboot with the old agent disabled and
  retry local cleanup.
- **Unreachable worker or incomplete setup:** use **Remove machine** in
  **Your machines**. If the machine becomes reachable before removal, drain it
  first if it has joined the pool. If a lost worker's runner Pods are stuck
  terminating, verify the host is powered off and follow the
  [non-graceful shutdown steps](#non-graceful-shutdown-steps) before retrying
  **Remove machine**. Before reusing a forgotten worker, stop and disable its
  old agent and run the local cleanup above.

If removal is pending, bring every other machine in that pool online and retry.
If another machine is permanently lost, remove it too, then retry the original
removal once the lost machine's Node is gone. An unverified offline machine
still in the pool cannot count as confirmation.

#### Non-graceful shutdown steps

If a dead worker's pods stay terminating, first verify that the host is
powered off, not just unreachable or rebooting, and keep it off. Then use
Kubernetes' [non-graceful shutdown procedure](https://kubernetes.io/docs/concepts/cluster-administration/node-shutdown/#non-graceful-node-shutdown)
to let Kubernetes terminate its pods and detach their volumes:

```sh
sudo k3s kubectl taint node NODE node.kubernetes.io/out-of-service=nodeshutdown:NoExecute
```

Wait for Kubernetes and ARC to finish reconciliation before retrying. Do not
clear ARC finalizers.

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

### Restore Hosted board reads after upgrading to v0.8.0

When you upgrade from a version without the site's wait comparison for adding
a machine or memory, or without workflow file links for finished jobs,
check-ins continue, but Hosted Muster cannot read your live board until you
accept the new notice. On the main machine, run `link --enable-reads` with sudo
using the verified v0.8.0 binary that serves your pool, then type `yes`.
For example, if you installed from a verified `./muster-next` and still use
that file, run `sudo ./muster-next link --enable-reads` from its directory.
Pools newly linked on v0.8.0 use the new notice when they link.

## Recover an interrupted upgrade

If an upgrade command stops before its step finishes, do not restart the
upgrade. Keep both verified executables, the same pool file and install
arguments, and the worker settings. On the main machine, run `muster status`
using the verified serving executable and note the recorded phase, the node
and the prior and target revisions it reports. A recorded phase alone does
not tell you whether the command is still running.

If the former command may still be running, the Kubernetes API is offline,
or you cannot confirm the exact failed step, stop. Keep the existing pool and
its data intact. Ask the person who invited you to Muster, or
[open an issue in this repository](https://github.com/swenor-consulting/muster-releases/issues/new)
with the versions, the affected machine and redacted status output. Never post
keys, access files or links from setup. Do not clear the recorded phase, rerun
`install` or `join` from the older executable, or change pool membership to
get around a refusal. After the interrupted step is resolved, follow the
[upgrade procedure](#upgrade-a-joined-pool) for that exact supported pair.

## Restore a personal GitHub App after reinstall

If your pool used a personal repository App, keep it installed on GitHub until
you know no other pool uses it. In GitHub App settings, compare the App ID
with `id` under `githubRepositoryApps` in the configuration of every pool that
might use it. If you cannot verify that none uses it, leave it installed.

To restore the same App after reinstall, restore the intended repositories
under `scope.repositories` and the App ID, installation ID and original
private-key file path under `githubRepositoryApps` from your saved pool file.
Keep the key readable only by the operator who needs it; restore any previous
explicit opt-in for a public repository and keep the App's exact selected
repositories on GitHub. On the main machine rerun the `install` command for
that pool using the verified serving executable and restored file. Check that
the intended repositories can run jobs. If the original key, App identity or
grant cannot be verified, stop; do not substitute a different account's App or
delete the old App to clear the error.
