# Muster releases

Muster runs GitHub Actions on a pool of Linux machines you own. Start with one main machine; add workers when you need more room. This guide covers pool setup and API jobs in v1.7.0.

## Contents

- [Start a pool](#add-a-machine-from-hosted-muster) · [Run your first job](#run-your-first-job) · [Connect GitHub](#connect-github)
- [Job sizes](#choose-job-sizes) · [More machines](#add-more-machines) · [Storage](#set-up-storage-and-pass-a-file-between-jobs) · [Deploy](#deploy-runners)
- [Run jobs from an agent](#run-jobs-from-an-agent) · [`muster run`](#run-a-command-on-the-pool) · [Watch and troubleshoot](#watch-the-pool-and-solve-common-problems) · [Pause or remove a machine](#pause-resume-or-take-out-a-machine)
- [Upgrade](#upgrade-a-joined-pool) · [Uninstall](#uninstall-the-pool) · [Upgrade recovery](#recover-an-interrupted-upgrade) · [Main machine lost](#bring-a-pool-back-on-another-machine) · [Personal App recovery](#restore-a-personal-github-app-after-reinstall)
- [Limits](#limits) · [Verify downloads](#verify-a-download-by-hand) · [Terms of use](#terms-of-use)

## Your first hour

1. Check [what you need](#what-you-need).
2. [Prepare your main machine](#before-you-paste-the-command).
3. Sign in to [Muster Hosted](https://muster.swenor.app/).
4. [Add the main machine](#add-a-machine-from-hosted-muster).
5. [Find its serving command](#use-the-serving-command).
6. [Connect your organization](#add-github-organization) or [a personal repository](#connect-personal-repositories).
7. [Copy a native job-size label](#choose-job-sizes).
8. [Commit and run your first job](#run-your-first-job).
9. Have the pool owner [enable development runs and issue access](#pool-owner-enable-runs-and-give-access).
10. On your Linux amd64 development machine, [run a command](#developer-get-the-program-and-run-a-command).

## What you need

Check these before you create a pool.

1. Open [Muster Hosted](https://muster.swenor.app/) and choose **Sign in with GitHub** using the account your inviter expects. If you see **Waiting for approval**, ask the inviter to activate that account.
2. Choose a machine you control: Ubuntu 24.04 LTS or newer, Linux amd64, kernel 6.8 or newer, systemd, cgroup v2, AppArmor, and nft-backed iptables. It must not be running Kubernetes or another CNI.
3. Have outbound HTTPS and `sudo`, `curl`, `openssh-client`, `coreutils`, `diffutils` and UFW. The signed setup command needs `ssh-keygen`, `sha256sum` and `cmp` before it can run Muster. On a minimal Ubuntu image, also check `iproute2`, `nftables`, `iptables` and `apparmor`; Ubuntu usually includes them. During setup Muster checks for missing host tools and installs the packages it identifies: `ipset`, `wireguard-tools`, the kernel's `bpftool` (`linux-tools-$(uname -r)` on Ubuntu 24.04; `bpftool` from Ubuntu 26.04), and any missing packaged networking or AppArmor tools. If APT cannot supply a package, fix the package error and follow the printed resume command.
4. Reserve at least two CPUs, space for a 1 GiB job after system reservations and 4 GiB of allocatable temporary storage. `uname -r`, `stat -fc %T /sys/fs/cgroup` (expect `cgroup2fs`), `sudo aa-status` and `iptables --version` (expect `nf_tables`) help check the host. For first-time GitHub App setup, use a physical main machine or a VM with hardware virtualization, even for native jobs. Only isolated Docker needs about 100 GB free on `/` to fit its first slot on a typical small disk; check `df -h /`. If that slot will not fit, v1.0.1 Hosted setup continues with native jobs automatically on the main machine or a worker. Choose **Add without isolated Docker** if you want native jobs regardless of disk space. If the first command is already on screen, open **Trouble with the command?**, select that option, and choose **Make a new command** before using it.
5. Pick a GitHub repository you can manage or ask the organization owner to make the connection.

**You should see:** a working Hosted sign-in and a usable shell with sudo on the machine.

**If not:** ask your inviter for Hosted access or choose another machine. The setup command is not a way to request an invitation.

## Add a machine from Hosted Muster

Use this to start a new pool; to extend an existing pool, [add a worker](#add-more-machines).

1. [Prepare the main machine](#before-you-paste-the-command).
2. Open **Your machines** in Hosted.
3. Choose **+ Add New Machine**.
4. Choose **New pool** or **Start a new pool** if selections are shown. On a first enrollment with no pools and only **Add machine**, you are adding the first main; don't choose an existing pool's **Add machine**.
5. [Run the copied command on the main machine](#run-the-command-on-the-main-machine).

**You should see:** **Machine added** and a current **Ready** report in **Your machines**.

**If not:** read the terminal result before getting another command. **Waiting for a machine check-in** means Hosted has no current report; **Your machine is not ready yet** means it has a report but readiness is pending. A transfer error does not prove setup did not start. If given a key-free resume command, [continue the interrupted setup](#continue-an-interrupted-hosted-setup).

### Before you paste the command

Prepare the host firewall without losing your shell access.

1. If UFW is missing, install it with `sudo apt-get install ufw`.
2. Allow your actual SSH endpoint first. On stock OpenSSH: `sudo ufw allow OpenSSH`. For a custom port, use the port in your current SSH command (or ask your machine administrator); for example, `sudo ufw allow 2222/tcp` only if you really use 2222.
3. Run `sudo ufw default deny incoming`.
4. Run `sudo ufw enable`.
5. Verify your SSH access from another terminal before closing the original one.
6. Pause any other tool that changes UFW during add, upgrade or removal.

**You should see:** `sudo ufw status` reports active and your SSH endpoint remains reachable. Hosted setup on v0.9.0 and later manages the narrow IPv4 rules it needs. Keep existing UFW rules in place.

**If not:** fix SSH or UFW from the console before continuing. Setup refuses inactive UFW before it uses the one-time key.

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

### Run the command on the main machine

Run this on the machine you intend to add, not on your laptop or the current main when adding a worker.

1. Choose **View the script** if shown.
2. Choose **Copy command**.
3. On the machine, sign in as your normal user and use a directory only you can write.
4. If jobs should later [read files from each machine's own disk](#read-files-from-each-machines-own-disk), add its option to the command now. On the main machine this cannot be done later.
5. Check the command's shape before pasting. For a new pool, Hosted offers v1.7.0. Use the exact version on the page and its actual key; `<KEY>` is a placeholder:

   ```sh
   curl -fsSL https://get.muster.swenor.app/v1.7.0 | sh -s -- <KEY>
   ```

6. Run the exact command once. The version has three decimal components and the official URL has no query or fragment. The value after `--` is 32 characters of `A–Z` or `2–7`. The site's copied command uses `curl -L`; to require a direct 200 without redirects, [use the saved-file procedure](#download-and-inspect-the-installer) instead.

**You should see:** release verification before privileged setup starts, followed by terminal success.

**If not:** do not change the offered version or weaken HTTPS. The one-time key can be visible in command history and expires after 15 minutes. Keep it private and follow the reported recovery before requesting another one.

If an older main-machine setup already stopped because isolated Docker needed more disk, enlarge the disk and its root filesystem and run the printed key-free `add` command. To start over without isolated Docker, first run `sudo /var/lib/muster-machine-add/muster uninstall` on the incomplete main machine, then use **Remove machine** for that entry in **Your machines**, select **Add without isolated Docker**, and make or create a new command as offered. If v1.0.1 stops for a different disk or setup error, follow the terminal instructions; native fallback does not bypass other checks.

### Use the serving command

Use the executable which installed the pool or joined the machine for further administration.

1. For the first setup, run `sudo muster version` on the main machine you just added.
2. If setup named a different executable, run that full path with `version`; if `muster` is not on PATH on a site-added machine and no other path was named, run `sudo /var/lib/muster-machine-add/muster version`.
3. Substitute that path for `muster` whenever a later step refers to the serving executable.

**You should see:** the same version as **Muster version** in the current Hosted report. `version` is sufficient. If you later need to reconcile the main, ordinary `sudo muster install` uses the saved inputs and prints the recorded pool file.

**If not:** stop before maintenance. Setup leaves an existing executable it does not own alone; a new download or an unrelated `muster` on PATH does not administer the running pool.

### Repeat an install that was refused or stopped

**Is it the first install of a pool with a `store`, and did it stop halfway?** Then don't repeat it: [get help](#watch-the-pool-and-solve-common-problems) first.

**Did you give that install a new file with `--config`, or another new option such as `--site`?** Then correct what it refused and run its full original command again, not the short one below.

In all other cases, from v1.7.0, if `sudo muster install` refuses something in your pool file, or stops halfway because of a power failure, correct the file if needed and run the short command again:

```sh
sudo muster install
```

It goes on with the pool file and options of that install and prints the path of the file it uses. If the refused install had not yet begun to apply its settings, it uses those of the last finished install. Run it with the version that is installed: another version changes nothing and prints the full command for it.

**If not:** if the printed path is not the file you corrected, run your original command again with its `--config` and its other options. If the very first install of the pool stopped and the short command has nothing to go on with, run the original command again with the same program file. For a machine added on the website, use [the next section](#continue-an-interrupted-hosted-setup).

### Continue an interrupted Hosted setup

Use this when setup stopped after Hosted confirmed that the machine was admitted.

1. Return to the machine's setup page under **Your machines**. A key-free continuation or pending private network notice means you should not request a new command.
2. On the affected machine, if the page tells you to continue, run `sudo /var/lib/muster-machine-add/muster add` or the displayed key-free command.

**You should see:** setup resumes without resubmitting either one-time key.

**If not:** for a network-login failure, restore that machine's connection to the pool's private network and use the key-free check once; the setup page should advance when it confirms the link. If it still cannot be confirmed, follow the page's cleanup and fresh-command instructions.

## Run your first job

Run an ordinary native job to prove the GitHub connection and size work together.

1. Connect the repository through [your organization](#add-github-organization) or [your personal account](#connect-personal-repositories).
2. Wait for **Run your first job**, or choose an available native size in **Job sizes**.
3. Copy the `runs-on:` line exactly as shown in Hosted (for example `runs-on: 2c-5g` if that is what Hosted shows).
4. Add `.github/workflows/muster-first-job.yml` to the connected repository. Replace the entire sample `runs-on:` line, keeping its YAML indentation; do not use `ubuntu-latest`. For `muster run` later, you use only the size name, not the `runs-on:` line.

   ```yaml
   name: First Muster job
   on: workflow_dispatch
   jobs:
     hello:
       runs-on: REPLACE_WITH_MUSTER_SIZE
       steps:
         - run: echo 'Hello from Muster'
   ```

5. Commit the file to the repository's default branch.
6. In GitHub open **Actions → First Muster job → Run workflow** and select that branch.

**You should see:** a runner assignment and `Hello from Muster` in the GitHub job log. Check that the run appears in the intended pool's **History** when that view has live reads.

**If not:** if the workflow or **Run workflow** is missing, confirm the file is on the default branch, GitHub Actions are enabled on that repository and you have write access. For a queued job, check the exact label, App installation, eligible size, and a Ready machine with room.

## Connect GitHub

Use organization scope for organization jobs or personal scope for selected repositories; read the grants before approving either.

1. Check [the GitHub pages](#check-the-github-pages).
2. Choose [organization](#add-github-organization) or [personal](#connect-personal-repositories).
3. Verify with [a native job](#run-your-first-job).

**You should see:** the intended organization or personal repositories on the connected pool, not unselected scopes.

**If not:** confirm the selected owner, installation and the main machine's current check-in before starting another installation.

### Check the GitHub pages

Check which App and installation you are authorizing, not just the permission names.

1. Verify GitHub's Install page names the App you just created from this pool's **Create GitHub App** flow and the exact installation owner you chose. There is no shared App name to look up.
2. For ordinary organization setup, approve organization **Self-hosted runners: Read and write** and repository **Actions: Read** and **Metadata: Read**.
3. Approve repository **Contents: Read** on the existing organization App only for a feature you explicitly enabled, such as a Deploy runner.

**You should see:** only the stated scopes; GitHub sign-in asks for read-only access to organizations and teams.

**If not:** do not approve unexpected permissions or another App. If setup tells you to delete an unconfirmed App, remove only the App created by that attempt.

### Add GitHub organization

Use this when you're connecting repositories owned by a GitHub organization.

1. Open the pool's **Machines** page and choose the intended **GitHub organization**. If prompted, sign in again to allow read-only organization lookup.
2. Choose **Connect GitHub** or **Add GitHub App** for the first organization; for another choose **Add GitHub organization**.
3. Choose **Create GitHub App** and complete creation on GitHub.
4. Follow the return to installation, check the owner and install the App on that organization. Before dispatching, confirm the intended repository is allowed to use its runners in GitHub.
5. For an additional organization, run `sudo muster confirm-github-app` on the main.
6. Verify the named organization, App and installation before typing `yes` there.

**You should see:** **Waiting for you to finish setup on GitHub** while pending, then **Connected GitHub App** with the correct organization. An additional organization needs the local confirmation.

**If not:** wait for a current check-in. To remove an organization, drain its work, remove only its entries in `scope.organizations` and `githubOrganizationApps` in the active pool file, run `sudo muster install`, then verify registrations are gone before changing the grant in GitHub.

### Remove a GitHub organization

From v1.7.0, you can remove an organization from a running pool on the website. The pool must have been added on the website, and only its owner sees the button.

1. Open the pool page and choose **Remove organization** next to the organization.
2. Read the list: it names what goes, such as its deploy runners, levels and storage settings, and what stays, such as its stored files. Then confirm.
3. Wait until the page says that the organization was removed. Within about a minute no new job of it starts, and running jobs finish first. Jobs of other organizations go on.
4. Only then delete its App at GitHub, and only if nothing else uses it: an App can also serve an organization that stays.

**You should see:** the organization is gone from the pool page.

**If not:**

- **A job runs longer than 30 minutes:** the removal is undone and the organization stays. The page names the job size and the machine. Let the job finish, then remove the organization again.
- **The website refuses:** the page says why, for example because it is the last organization of the pool, or because a machine with one of its runners is switched off. Turn that machine on or remove it first.
- **The App at GitHub is already gone:** the removal still works. It waits for the last job and is not undone. Only a job size made with a version before v1.0.0, or one whose first install was cut off, still needs its App: the removal cannot finish without it. GitHub may list its job sizes as offline for some time; they do nothing.

To connect the organization again, it needs a new App: use [Add GitHub organization](#add-github-organization). The website can do this only while an organization with an App made by Muster is left in the pool. Otherwise [add it by hand](#use-a-hand-made-organization-app); an App you made by hand can be used again.

### Use a hand-made organization App

Use this to add an organization in the pool file when the pool page can't connect it: if every connected App was made by hand, or if the pool was linked by hand.

1. In the organization's GitHub settings, create a GitHub App with the organization permission **Self-hosted runners: Read and write** and the repository permission **Actions: Read**. Turn its webhook off. An App you made by hand before can be used again if no other entry in the pool file uses it.
2. Install the App on the organization. Note its App ID and the installation ID, the number at the end of the installation page's address.
3. Generate a private key for the App, copy the file to the main machine and store it there. The command replaces a file of the same name, so give each organization's key its own name and check with `sudo ls /etc/muster` that it isn't taken:

   ```sh
   sudo install -D -m 600 another-org.pem /etc/muster/another-org.pem
   ```

4. In the active pool file, add the organization to `scope.organizations` and its App to `githubOrganizationApps`. On a pool made on the website the file is `/var/lib/muster-machine-add/pool.yaml`. Keep all other lines, an existing `githubApp` too; if `githubOrganizationApps` is already there, add only the new entry.

   ```yaml
   scope:
     organizations: [my-org, another-org]
   githubOrganizationApps:
     another-org:
       id: 123456
       keyFile: /etc/muster/another-org.pem
       managedByMuster: false
       installations: {another-org: 7891011}
   ```

5. On the main machine, run `sudo muster install`.

**You should see:** the install ends without an error. Then [run a job](#run-your-first-job) from a repository of that organization, with an ordinary native size. The pool page does not list an App made by hand under **Connected GitHub App**.

**If not:** if the install refuses the organization with "no local confirmation", its entry says `managedByMuster: true`. That works only for an App that Muster made and that was confirmed on this machine.

### Connect personal repositories

Use this to run selected repositories owned by your personal GitHub account.

1. In Hosted choose **Connect personal repositories**.
2. On the Hosted form check the pool and account, and enter the exact repository names one per line.
3. For a public personal repository, set GitHub **Settings → Actions → General → Fork pull request workflows from outside collaborators → Require approval for all external contributors**. Then repeat that name in Hosted's **Allow public repositories** field. An approved fork workflow can run on your machines; approve only code you trust.
4. Check the selection confirmation and choose **Continue to GitHub App setup**.
5. Choose **Create GitHub App**, then create the App **Only on this account** in GitHub.
6. Approve **Administration: Read and write**, **Actions: Read**, and **Metadata: Read** on repositories.
7. Install it with **Only select repositories** and match the Hosted selection.
8. When Hosted shows **Personal repositories connected**, use **Back to the pool**.

**You should see:** those repositories in **Used by this pool**, with a native size. Extra GitHub selections are not connected automatically.

**If not:** check the intended account and GitHub grant. Do not select all repositories to work around a refusal.

### Add another personal repository

Use this after the first App is connected.

1. In **Repositories** choose **Choose repositories on GitHub**.
2. Add the intended repository to the GitHub installation selection.
3. Return to Hosted and choose **Check again**.
4. Under **Selected on GitHub, not used by this pool**, choose the repository and review any public-repository choice.
5. Choose **Add repository**.

**You should see:** the repository moves to **Used by this pool**, then accepts a native job.

**If not:** use **Continue** for the saved addition. Before registration starts, **Cancel** or `sudo muster install --cancel-repository-add` removes only the new entry; after local cancellation run `sudo muster install`. If cancellation refuses because registration started, restore the intended grant, finish the addition, then remove it as below.

### Remove a personal repository

1. Open the pool's **Repositories** tab. Under **Used by this pool**, select **Remove** next to the repository, then **Remove repository**. No new jobs start; running jobs can finish. Stored build data stays.
2. While it says **Closing**, choose **Keep this repository** to reopen it, or leave and return to check. **Removing** means Muster is applying the change.
3. **Removed** means the pool no longer uses the repository. If it is still selected for the App, you can now unselect it on GitHub. Muster does not change that selection. On a later visit, look for **Last removed** below the lists.

**If not:** if the page says **This page is out of date. Check again.**, review the refreshed list before trying again. **Removal not started** means you can choose **Remove** again. If it says **Removal unavailable**, update Muster on the main machine before using the website for removal.

A deleted, transferred, renamed or unselected repository may say **Not available on GitHub**. You can still select **Remove**. To keep it, restore the original repository's name and App access; a new repository with the old name is not the same one. A missing repository can block other pool changes until it is taken out. If a runner remains with no job after you unselect its repository, select the repository for the App again until that runner is gone.

If two repositories are gone at once, remove their entries together by hand. Follow the main machine's message for other cases it won't remove from the website, such as the last personal repository in a pool that also has organizations. Edit the pool file on the main machine: remove the named entries from `scope.repositories` and their matching settings, then run `sudo muster install` with the serving executable. If you use another file, run `sudo muster install --address YOUR_CONTROL_ADDRESS --config /absolute/path/to/pool.yaml`, keeping the original network, site and isolated Docker options. Follow any refusal to remove other references before applying; don't delete the App or its local records to force it. If GitHub is temporarily unavailable, wait. If the App itself is gone, see [personal App recovery](#restore-a-personal-github-app-after-reinstall) or [uninstall](#uninstall-the-pool).

**If the repository uses a GPU size and the App no longer has access:** restore App access on GitHub, then remove the repository from **Repositories**. If the repository is gone and the App no longer lists its name or ID, v1.1.1 can remove it by hand using the pool-file steps above. On v1.0.x, restore access before removing it.

## Choose job sizes

Choose the label that matches the job's resources and isolation.

1. Open **Job sizes**.
2. Select an offered **Native** or **Isolated Docker** size (personal repositories use native sizes).
3. Copy the exact workflow label.
4. Run a workflow with the new label before changing existing workflows.

**You should see:** the expected size and a matching runner. Native shares the host kernel; isolated Docker needs a Ready Kata machine. A location pin restricts where a job runs. While site changes are off, Hosted does not show machine locations. They still apply.

**If not:** wait while **Applying**; check capacity, eligible machines and location. A clean site setup offers a starting native size when ready. If you want to permit Hosted changes after turning them off locally, run `sudo muster site-changes on` on the main. Don't loosen restrictions just to clear a pending status.

### Change the disk or the job limit on the website

On a pool added from Hosted Muster that runs v1.3.1 or later:

1. Open **Job sizes** and find the size.
2. Choose **Change disk**, enter the new disk in GiB and choose **Save disk**. New jobs use it.
3. Choose **Change GitHub job limit**, enter how many GitHub jobs of that size may run at once in each organization and choose **Save limit**. Leave it empty for no limit.

Running jobs are not touched. An agent with an operate key can do the same with `change_sizes` through MCP.

**You should see:** the new value on the size once it is applied.

**If not:** the disk of an isolated Docker size cannot be changed; add a new size instead. If the page says no eligible machine has enough disk space, choose a smaller disk. The limit cannot be changed on the website while a personal GitHub account is connected. If a size has no such choices on a pool set up through the website, they may be back later, for example once site changes are on again. Do not edit that pool's file to get around it: the website may then stop managing the size. On a pool installed by hand, edit the pool file as shown below.

### Choose which jobs start first

From v1.6.0, each job size can have a level: **first**, **normal** or **last**.
The pool tries waiting jobs of a higher level first. It is a preference, not a
strict order: when a whole machine becomes free, a small job of a lower level can
still start before a large one of a higher level.

1. Open **Job sizes** and choose **Change level** for the size.
2. To set the level only for one organization or connected repository, choose **Change level for one organization or repository**. It counts before the level of the size.

As soon as one level is set anywhere, a job that has waited longer than
5 minutes for processors or memory can also get a place kept free. The pool
keeps at most one place: for the highest level first, then for the job that has
waited longest. A place that is already kept stays with its job, also when a
job of a higher level comes. Smaller jobs can then wait although that machine
has some room.
Running jobs are never stopped for this, and you don't have to do anything for
it. API jobs come after all GitHub jobs. A
**last** job can wait for a long time while others keep coming.

On a pool installed by hand, add `priority: first`, `normal` or `last` to the
size's line in `pool.yaml`, or `projectPriority: {my-org: last}` to the same line
for the jobs of one organization in this size:

```yaml
sizes:
  4c-16g: {memory: 16Gi, processors: 4, upTo: 8, projectPriority: {my-org: last}}
```

Then run `sudo muster install`. Remove all these
settings to go back to the order without levels.

### Keep a size on certain machines

From v1.6.0, the main machine can have a location too. Under **Your machines**
set a **Location** on the machines that should run the size, then pin the size
to it under **Job sizes**. Its jobs wait for a machine at that location, also
while another machine is idle. If the website offers no change for a machine,
its location was set on the machine itself with `--site`: change it there. While
an upgrade is running, the page may show no location; the pin still applies.

### Limit simultaneous jobs of a size

On a hand-installed pool on v1.1.5 or later, edit the existing size in `pool.yaml` on the main machine and add `atMost`. Keep its other settings. To change the disk, set `disk` on the same line. For example, 20 GiB of disk and at most two jobs at once:

```yaml
sizes:
  3c-16g: {memory: 16Gi, processors: 3, upTo: 8, disk: 20Gi, atMost: 2}
```

Run `sudo muster install` to apply the change. The limit is per organization or connected personal repository, not a single pool-wide limit. Repositories in an organization share its limit. Extra jobs wait at GitHub. Removing `atMost` removes the limit; it must be a positive whole number if set. Deploy sizes are already limited to one. The compiler cache writer and kept build disk do not accept `atMost`.

Changing the limit keeps running jobs in place. The affected listener is replaced, so new jobs of that size briefly wait at GitHub.

## Add more machines

Use a new worker for capacity, another location or isolated Docker.

1. [Prepare the new host](#before-you-paste-the-command) with the same platform prerequisites and a hostname at most 63 characters. Existing Docker bridges, ports and containers can stay.
2. In the main machine's pool choose **Add machine**, not **New pool**.
3. Choose **Add without isolated Docker** if the worker should stay native-only.
4. If the copied command is for v0.8.0 or earlier, [add the extra UFW rules](#extra-ufw-rules-for-v080-and-earlier) before running it.
5. [Run the copied command](#run-the-command-on-the-main-machine) on the new worker. It uses the pool's serving version, not the version offered for new pools.
6. Optionally select **Primary** or **Overflow 1–3** in **Worker settings** for new jobs.

**You should see:** the worker Ready at the pool's version, with the expected location and capacity. No separate join credential is copied.

**If not:** v1.0 setup installs missing host packages it identifies. If APT fails or an older installer asks you to install a package, fix the package error and follow the printed retry instructions. A worker without suitable virtualization or room does not offer isolated Docker.

## Set up storage and pass a file between jobs

The compiler-cache pilot is separate from files passed between jobs. In v1.1.5, the approved writer workflow can fill the compiler cache on a schedule from the protected default branch. The existing runner group and workflow restrictions still apply. A manually dispatched run cannot read or write this compiler cache.

Use Cloudflare R2 for files shared by jobs in the same allowed workflow run.

1. Prepare an R2 bucket with a bucket-scoped **Object Read & Write** credential.
2. On the main run `sudo muster store key` or open its private **Storage fingerprint** page.
3. In Hosted open **Storage** on an eligible site-added pool with site changes on.
4. Compare the machine fingerprint before entering the account endpoint, bucket and R2 credentials into that form.
5. Under **Files between jobs**, turn access on for the connected repository.
6. In an allowed workflow, give the producer and consumer `permissions: {id-token: write}`; set `needs: build` on the consumer.
7. Use the Bash examples below in both jobs. Use a permitted push or manual dispatch on the configured protected/default branch, its merge queue, or a same-repository pull request. Keep fork write-token access off unless explicitly required and allowed.

**You should see:** **Storage is ready**, then the switch applied. The consumer verifies the exact archive from its producer job.

**If not:** reload after correcting a bad clock, expired form or named bucket error. Stop on a fingerprint mismatch. A presign denial can mean the switch is off or applying, the branch changed, or the job has no permission. Never log the credential or a signed URL.

### Upload and download with Bash

Use this example in both jobs with `curl`, `jq` and coreutils available. Keep tracing off. The URL in the function is available inside an admitted job; don't use it from a browser or development command.

1. Define this function in each of the two job steps before you call it:

   ```bash
   set +x
   set -o pipefail
   artifact_url() {
     local token payload
     token=$(
       printf 'header = "Authorization: Bearer %s"\nurl = "%s&audience=muster"\n' \
         "$ACTIONS_ID_TOKEN_REQUEST_TOKEN" "$ACTIONS_ID_TOKEN_REQUEST_URL" |
         curl -q -fsS --max-time 10 --config - | jq -er .value
     ) || return
     payload=$(jq -cn --arg op "$1" --arg name "$2" '{operation:$op,name:$name}') || return
     printf 'header = "Authorization: Bearer %s"\n' "$token" |
       curl -q -fsS --noproxy '*' --max-time 10 --config - --json "$payload" \
         http://muster-artifact-signer.dashboard-muster.svc.cluster.local:8081/v1/presign |
       jq -er .url
   }
   ```

2. In the `build` job, create `build.tar` and run this producer code in a step with `id: upload`:

   ```bash
   url=$(artifact_url put build.tar) || exit 1
   printf 'url = "%s"\n' "$url" |
     curl -q -fsS --config - --header 'If-None-Match: *' --upload-file build.tar || exit 1
   printf 'digest=%s\n' "$(sha256sum build.tar | cut -d ' ' -f1)" >> "$GITHUB_OUTPUT"
   ```

3. Set `outputs: {digest: '${{ steps.upload.outputs.digest }}'}` on the `build` job.
4. Set `EXPECTED_DIGEST: ${{ needs.build.outputs.digest }}` in the consumer step's `env`. Use separate environment data, not an interpolation inside shell code.
5. In that consumer step after the function, run:

   ```bash
   url=$(artifact_url get build.tar) || exit 1
   printf 'url = "%s"\n' "$url" |
     curl -q -fsS --config - --max-time 120 --output build.tar.part || exit 1
   printf '%s  build.tar.part\n' "$EXPECTED_DIGEST" | sha256sum --check || exit 1
   mv -- build.tar.part build.tar
   ```

**You should see:** the checksum passes before the archive is used. If you also declare byte size, check it before moving or extracting.

**If not:** HTTP 412 means the file already exists; choose an attempt-specific name in both jobs for a rerun. A failed verification means don't use the archive. Turning access off stops new URLs after apply; old URLs expire and R2 lifecycle rules can expire objects.

<a id="read-through-the-node-local-cache"></a>

### Read files from each machine's own disk

From v1.6.0, a machine can keep copies of these files on its own disk. A job
that asks for a file the machine already has does not download it again.

Every machine of the pool must keep disk free for the copies. You choose the
amount when you add a machine: add a space and `--cache-reserve 100Gi`, with
your amount, to the end of its setup command (from v1.5.0 also for the first
machine). A worker without it can be removed and added again. A main machine
cannot be changed later: if it was added without an amount, this pool cannot use
the read cache.

1. On the **Storage** page, set up storage first.
2. There, switch on the read cache. Choose the disk space on each machine and the job sizes that use it. The page names each machine that keeps no disk free, or less than the others, and what to do there.
3. In a consumer job of such a size, ask the machine first and download as before if that fails. Replace step 5 above with this code, after the same function:

   ```bash
   token=$(
     printf 'header = "Authorization: Bearer %s"\nurl = "%s&audience=muster-store-cache"\n' \
       "$ACTIONS_ID_TOKEN_REQUEST_TOKEN" "$ACTIONS_ID_TOKEN_REQUEST_URL" |
       curl -q -fsS --max-time 10 --config - | jq -er .value
   ) &&
     printf 'header = "Authorization: Bearer %s"\n' "$token" |
       curl -q -fsS --noproxy '*' --connect-timeout 5 --max-time 120 --config - \
         --json '{"name":"build.tar"}' --output build.tar.part \
         http://muster-store-cache.muster-store-cache.svc.cluster.local/v1/artifact &&
     printf '%s  build.tar.part\n' "$EXPECTED_DIGEST" | sha256sum --check || {
       url=$(artifact_url get build.tar) || exit 1
       printf 'url = "%s"\n' "$url" |
         curl -q -fsS --config - --max-time 120 --output build.tar.part || exit 1
       printf '%s  build.tar.part\n' "$EXPECTED_DIGEST" | sha256sum --check || exit 1
     }
   mv -- build.tar.part build.tar
   ```

**You should see:** the checksum passes. The first job on a machine still reads from your storage; later jobs there read the copy as long as it is still on the disk.

The **Storage** page also shows how much is stored, counted once an hour. To
send no count, add the line `usage: false` under `store:` in the pool file on
the main machine and run `sudo muster install`. The count then disappears from
the page.

## Deploy runners

Use a dedicated Deploy runner for a private organization repository with protected `main` and approved production SSH targets.

1. In GitHub create a non-Default runner group restricted to the repository and exact workflows at `refs/heads/main`, e.g. `my-org/app/.github/workflows/deploy.yml@refs/heads/main`.
2. In **Settings → Environments → production → Deployment branches and tags**, choose **Selected branches and tags**.
3. Add exactly one **Branch** rule for `main`, not a tag rule.
4. Set up narrowly scoped SSH access and pinned host keys. Keep a separate key in the protected GitHub environment and limit the target firewall to eligible machines and ports. Target Docker access is root-equivalent; don't forward an SSH agent.
5. In Hosted choose **Deploy runners → New deploy runner**.
6. Enter the repository, runner size, pinned machine, group, environment, exact workflow paths and allowed production IPv4 addresses with ports.
7. Choose **Review production access**.
8. Check the summary and confirm **Create deploy runner**.
9. If prompted, approve only **Contents: Read** on the existing organization App.
10. Run a harmless workflow on protected `main`, using the actual displayed group and size in place of these example names and the protected environment:

   ```yaml
   runs-on:
     group: my-app-deploy
     labels: app-deploy
   environment: production
   ```

**You should see:** the expected group and size, strict host-key checking, and connection to only the approved target.

**If not:** wait while **Applying**. For **Closed to new jobs**, restore the named GitHub protection; existing assignments may finish. Don't use Deploy if your GitHub plan cannot enforce those controls. To move it, choose **Review removal**, wait for deregistration, then separately create it on the new machine.

## Run a command on the pool

Use `muster run` for a native development command in a fresh copy of the Git worktree.

### Pool owner: enable runs and give access

Set up access on a main machine with an installed private network and private IPv4 address. Here “private” describes the pool network, not the visibility setting of the developer's Git repository.

1. In the shell, set `SIZE` to the name of an ordinary native job size shown under **Job sizes**; for example `SIZE=2c-5g` if that exact size exists. Omit the `runs-on:` prefix.
2. Set `BUNDLE` to a new absolute file path outside any Git worktree, for example `BUNDLE="$HOME/muster-developer.json"`.
3. Enable the size with `sudo muster dev-run on --size "$SIZE"`.
4. Check `sudo muster dev-run status`.
5. Issue a private file with `sudo muster dev-run access issue --name developer --out "$BUNDLE"`. Use a distinct name per developer.
6. Transfer the bundle from the main to the developer's Linux machine over authenticated SSH, under the intended recipient's account (an administrator can read the original with sudo if root owns it). Keep the destination outside Git with mode `0600`; don't make the original world-readable. It is a credential with a private address and certificate pin.
7. Confirm the developer can read the received private file, then remove the source copy from the main.
8. Tell them the exact size name and release tag from `sudo muster version`. If direct network access isn't available, also provide a noninteractive SSH login to the main or an approved host that can reach the private listener and permits forwarding. That login is separate from whichever account you used to deliver the file.

**You should see:** status enabled with the intended size and an access entry under `sudo muster dev-run access list`.

**If not:** resolve the named eligibility issue or choose another native size. Revoke a lost credential for new requests with `sudo muster dev-run access revoke --name developer`. Use `sudo muster dev-run off` to stop new and existing development runs.

### Developer: get the program and run a command

Use Linux amd64. From a Git worktree, a run sends tracked files including uncommitted changes, plus unignored untracked files. `.git`, `target/` and `node_modules/` are omitted; `.gitignore` does not hide tracked secrets. Review your snapshot first. The default limit is 30 minutes from acceptance.

1. Get the exact enabled size, release tag and private access file from the pool owner.
2. [Verify and install the download](#verify-the-linux-amd64-program) in a private directory outside the Git worktree.
3. Set `MUSTER` to the downloaded program's absolute path, e.g. `MUSTER="$HOME/muster-tools/muster"`.
4. Set `BUNDLE` to the access file's absolute path, e.g. `BUNDLE="$HOME/muster-access/developer.json"`, outside the Git worktree.
5. Set its mode with `chmod 600 "$BUNDLE"`.
6. Set `SIZE` to the exact size your pool owner gave you.
7. Change to the root of any Git worktree you want to run from; it need not be the pool's connected GitHub repository. Review the files that could be sent with `git ls-files --cached --others --exclude-standard --deduplicate`; tracked files can appear even if ignored. For extra exclusions, place a quoted Git glob such as `--exclude 'private/**'` before `--`, relative to the worktree root.
8. Run:

   ```sh
   "$MUSTER" run --credential-file "$BUNDLE" --size "$SIZE" -- sh -c 'pwd; ls'
   ```

**You should see:** `/muster-dev/work`, a known non-hidden file from your project (for example `README.md` if present), and live stdout/stderr. `echo "$?"` in your local shell immediately afterwards shows the command's exit code. Ctrl-C cancels the command.

**If not:** a binary on another operating system or architecture may report an executable format error; move to Linux amd64. If the private listener is unreachable, set `CONTROL_LOGIN` to the `USER@HOST` the owner provided. Check `ssh -o BatchMode=yes "$CONTROL_LOGIN" true` first (known host and key already set up). A working login does not itself prove forwarding; try:

```sh
"$MUSTER" run --credential-file "$BUNDLE" --ssh "$CONTROL_LOGIN" --size "$SIZE" -- sh -c 'pwd; ls'
```

If SSH refuses forwarding, check the agreed login and forwarding policy with the owner. If Muster rejects the credential after connection, ask for a new bundle. If there's no room, wait. If the connection broke and you don't know the result, repeat only if safe to run twice.

## Run jobs from an agent

Muster v1.2.1 and later can run jobs through Hosted without installing the Muster CLI
on the client. A submitted job continues after the client disconnects.
GitHub Actions jobs take priority and can interrupt API jobs. Interrupted
jobs are not retried automatically. API jobs run without Docker or GPU for now.

First [upgrade the pool](#upgrade-a-joined-pool). You need an
installed private network and a connected GitHub scope. Use a root-owned
pool file and GitHub App key under a protected directory. If you installed
by hand and those files are still in your home directory, move them before
turning Jobs on. For example, replace the source paths, pool address and
interface below with yours:

```sh
sudo install -d -o root -g root -m 0700 /etc/muster
sudo install -o root -g root -m 0600 "$HOME/.config/muster/github-app.pem" /etc/muster/github-app.pem
sed "s|$HOME/.config/muster/github-app.pem|/etc/muster/github-app.pem|" \
  "$HOME/.config/muster/pool.yaml" |
  sudo install -o root -g root -m 0600 /dev/stdin /etc/muster/pool.yaml
```

Check that the new pool file's `keyFile` points to `/etc/muster/github-app.pem`
before you run `install`. Keep any other options used to install the pool:

```sh
sudo muster install --address YOUR_CONTROL_ADDRESS --private-interface YOUR_INTERFACE \
  --config /etc/muster/pool.yaml
```

Once `install` succeeds, remove the obsolete copies from your home directory.

1. If your pool isn't linked, open **Connect an existing installation** on
   the Hosted home page and select **Get a connection code**. On the main
   machine, run `sudo muster link`, enter the code at the hidden prompt,
   and confirm only if it displays your GitHub login. Keep the code private.
2. On the main machine, run `sudo muster jobs on` and confirm with `yes`.
   All ordinary native sizes are available on first enablement. Repeat
   `--size NAME` to limit them. `sudo muster jobs status` shows what is
   enabled and whether the pool is connected to Hosted.
3. In [Muster Hosted](https://muster.swenor.app/), open **Pool API keys**, select
   the pool, and enable **Run jobs**. Pick sizes, concurrency, duration and
   expiry. Save the key in your secret store when it appears; it is shown
   once. Wait for the pool to confirm it before submitting a job.

### Submit from a shell or an MCP client

For a shell with `curl` and `jq`, set `POOL_ID` to the ID on **Pool API keys**,
`SIZE` to an allowed size, `REQUEST_ID` to a new unique ID for this
submission, and `MUSTER_POOL_API_KEY` from your secret store:

```sh
jobs="https://muster.swenor.app/api/v1/pools/$POOL_ID/jobs"
jobs_curl() {
  printf 'header = "Authorization: Bearer %s"\n' "$MUSTER_POOL_API_KEY" |
    curl --config - --fail-with-body --silent --show-error "$@"
}
job=$(jobs_curl -H "Idempotency-Key: $REQUEST_ID" \
  -H 'Content-Type: application/json' \
  --data "$(jq -nc --arg size "$SIZE" '{size: $size, command: ["echo", "hello"]}')" \
  "$jobs" | jq -er .id) &&
  jobs_curl "$jobs/$job" &&
  jobs_curl -i "$jobs/$job/logs?offset=0&wait_seconds=25"
```

For the next log chunk, use `Muster-Log-Next-Offset` until
`Muster-Log-Complete` is `true`. Check `Muster-Log-Truncated` and
`Muster-Log-Expired` separately: reaching the end does not mean you got the
whole log. If the job has ended, `Muster-Log-Complete` is `false` and the
offset no longer advances, stop reading and treat the output as incomplete.
Cancel with `POST` to `"$jobs/$job/cancel"`.
If you did not get confirmation, retry only the identical submission
with the same `Idempotency-Key`. Do not submit a second job to check on the first.

For MCP, follow the agent setup on **Pool API keys** or connect to
`https://muster.swenor.app/mcp` with the same bearer key. Use `list_pools`
to find the pool, `run_job` with an `idempotency_key` to submit, `read_job`
for status and output, `list_jobs` to find jobs, or `cancel_job`.

The Hosted pool page shows API jobs and their logs. The pool's own dashboard
shows waiting and running API jobs and recent interruptions in **Queue**,
without logs.

GitHub jobs get capacity first. If a GitHub job stops a running API job,
the API job is `interrupted`, even if its command returns exit code 0 on
shutdown. An API job waiting for that capacity keeps its job ID and place
in the queue. A `refused` job includes a reason.

If a machine restarts or loses a running job before recording its exit,
the result is `unknown`: the exit code is not known. Use the same job ID
to check its status; don't assume that the job finished or ran again.

### Change a size that API jobs use

From v1.3.1, a change to the resources of a size on the website, such as its
disk, also reaches new and waiting API jobs shortly after the pool has applied
it. Running API jobs keep the size they started with. The GitHub job limit does
not count API jobs. If you changed the
pool file by hand, run `sudo muster install`. If the pool also allows
[`muster run`](#run-a-command-on-the-pool), website changes reach API jobs only
after `sudo muster install`; run it when no `muster run` command is active.

A new size is not open to API jobs by itself, and the website does not remove a
size that API jobs may use. Set the sizes for API jobs on the main machine:
name every size you want to keep, for example
`sudo muster jobs on --size 2c-8g --size 4c-16g`. Add `--private` if API jobs
may use private repositories; without it that is turned off.
**Let running API jobs and `muster run` commands finish first:** changing the
sizes can stop them. GitHub jobs keep running.
`sudo muster jobs status` shows the enabled sizes. It also says so if API jobs
do not use an applied size yet. While a website change is still being applied,
it can answer `cannot establish serving Jobs settings`; try again in a minute.

### Run a job from a repository

Supply `repo` as `owner/name` and either `ref` (a branch or tag) or
`base_sha` (a full commit SHA). Jobs get the selected source without Git
history or submodules. Muster does not fetch Git LFS objects separately.

Private source is opt-in for connected organizations. Approve **Repository
Contents: Read** on the pool's GitHub App and its installation, then run
`sudo muster jobs on --private` on the main machine. Name each private
repository the key may use when you create the key. A key with a repository
list can use only the named repositories; a key without a list can use
public source only. A job can send any source it reads elsewhere. Personal
private repositories are not supported.

### Stop accepting API jobs

Revoke a single key on **Pool API keys**, or run `sudo muster jobs off` on
the main machine to stop accepting new API jobs even when Hosted is
unreachable. This attempts to stop active API jobs and can interrupt
`muster run` commands. If a worker is unreachable, a command on it can
continue until its timeout; check the worker before assuming it stopped.
If `jobs off` reports an error, fix the problem and rerun it before
another install so Jobs doesn't come back on.
Unexpired keys that were not revoked work again when you re-enable Jobs on
the same link. To turn off only private source, run `sudo muster jobs on`
without `--private`. Waiting private-source jobs are refused; private-source
jobs that already started continue.

## Watch the pool and solve common problems

Use Hosted for a current view, or check locally when contact is stale.

1. Open **Your machines** and check the report time, version and Ready state.
2. On a main machine set up on the website, run `sudo muster status` on v1.1.1 or later. On v1.0.x, use `sudo muster status --config /var/lib/muster-machine-add/pool.yaml`. If you installed by hand, `sudo muster status` works on v1.3.1 or later; on older versions pass your own file with `--config`.
3. If you want optional live reads of selected private repository and workflow names, job details, timing and machine history, run `sudo muster link --enable-reads` on the main.
4. Read the notice and type `yes` only if you want to grant those reads.

**You should see:** ordinary check-ins with or without optional access; after consent, the selected live views. Losing site contact alone does not stop jobs.

**If not:** before assignment check GitHub's queue and App scope; after assignment check the exact size, storage, machine, location and available capacity. Ask the person who invited you to Muster, or [open an issue in this repository](https://github.com/swenor-consulting/muster-releases/issues/new) with versions, affected machine and redacted status. Never post keys, access files or links from setup.

### A machine ran out of memory

From v1.7.0, if the jobs on a machine together use more memory than it has, Muster tells you for the next 24 hours: under **Problems** on the website and with `sudo muster status` on the main machine. It names the machine, the time and the job sizes that ran there, and how many runners were ended, if any. The job of an ended runner fails.

Choose one of these, then start the failed jobs again:

- Give the job size that needs it more memory. `sudo muster status` shows how much memory the jobs of each size used at the last reading, if it is known.
- Run fewer jobs at once on that machine.
- If the message names **Host RAM reserve** or `--keep-memory`, that machine can also keep more memory for its own system.

A job that only reaches the limit of its own size is not reported here.

### GitHub refuses the App

If **Problems** says GitHub refuses the pool's App, check the named organization or account. Choose **Connect GitHub again** if GitHub no longer accepts the App. If the installation is suspended, lift the suspension on GitHub. If permissions are missing, accept the required permissions on GitHub. New jobs for that account wait until access works again.

## Pause, resume or take out a machine

Pause a worker temporarily; remove it only if it is leaving the pool.

1. In **Your machines** choose **Pause** for the intended worker.
2. Wait for confirmation before starting maintenance.
3. Choose **Resume** after the machine is ready for new work.

**You should see:** no new assignments after Pause applies; existing assignments do not move. A development run on that machine can stop.

**If not:** if site changes are off, follow the serving command's local guidance. Use [worker removal](#remove-a-machine-added-from-hosted-muster) only to retire the machine.

### Change settings while a machine is away

From v1.6.0, most changes also go through while a worker is switched off or cut
off from the pool. When it is back, it gets the changes and then takes jobs again
by itself. An organization can only be taken out completely once the worker is
back if a job of that organization was still on it: `sudo muster install` then
stops while it deletes the namespace. Run the same command again when the worker
is back. An upgrade needs every machine; one that is broken for good
[can be removed](#recover-an-interrupted-upgrade).

### Remove a machine added from Hosted Muster

Remove workers before the main; use the guided drain for a reachable worker.

1. In Hosted select the worker's **Let it finish, then remove** if offered.
2. When directed, or if the guided drain is unavailable, run `sudo muster withdraw --node NODE` on the main using the serving executable and exact Kubernetes Node name. Withdraw before checking for unfinished jobs so new jobs cannot take their place.
3. Wait until the worker has no unfinished runner pods. If the guided drain is unavailable, check on the main:

   ```sh
   sudo k3s kubectl get pods -A -l app.kubernetes.io/component=runner \
     --field-selector spec.nodeName=NODE,status.phase!=Succeeded,status.phase!=Failed
   ```

4. On that worker run `sudo systemctl disable --now k3s-agent.service` after its jobs finish.
5. Use **Confirm guided removal** or **Remove machine** as shown in Hosted.
6. On the worker run `sudo /var/lib/muster-machine-add/muster leave --local-cleanup` or use the site's identified serving executable for `leave --local-cleanup`.

**You should see:** the worker is gone from the pool and its local cleanup succeeds; your own firewall rules remain.

**If not:** don't reuse a stale stop instruction. For remaining runtime processes, keep the old agent disabled, reboot as directed and retry local cleanup. For an unreachable host choose **Remove machine**. If an upgrade is unfinished, do not remove a machine that can still be switched on: the upgrade needs it. For one that is broken for good, read [what to do first](#recover-an-interrupted-upgrade). If it comes back, drain it normally. If you're retiring the main, [uninstall the pool](#uninstall-the-pool) before removing it from Hosted.

#### Non-graceful shutdown steps

Use Kubernetes' [non-graceful shutdown procedure](https://kubernetes.io/docs/concepts/cluster-administration/node-shutdown/#non-graceful-node-shutdown) only if the intended worker is confirmed powered off and will stay off, not just unreachable or rebooting.

1. Verify power state independently.
2. On the main set `NODE` to that exact worker's Kubernetes Node name.
3. Mark it out of service:

   ```sh
   sudo k3s kubectl taint node "$NODE" node.kubernetes.io/out-of-service=nodeshutdown:NoExecute
   ```

4. Wait for Kubernetes and GitHub's runner controller to finish cleanup before retrying removal.

**You should see:** completed cleanup. If a development run is already terminating on that worker, `sudo muster dev-run off` names the run and machine and exits successfully while Kubernetes cleans it up.

**If not:** don't force-delete finalizers. If you re-enable development runs before cleanup, terminating objects still count against quota. Stop and clean up a forgotten worker before putting it back online in the pool.

## Upgrade a joined pool

**Keep all machines on, and don't restart any of them until the upgrade is
finished.** On the main machine, `sudo muster status` then says
`Upgrade to vX.Y.Z completed.` An upgrade waits until each machine has room for
its own steps; it does not stop running jobs for that. On a pool that is full
of jobs, allow 30 minutes or more per machine. If a machine loses power during
the upgrade, turn it on again and
[finish the upgrade](#recover-an-interrupted-upgrade).

### From v1.3.1, v1.4.0, v1.5.0 or v1.6.0 to v1.7.0

If **Machines** offers v1.7.0, follow the [website steps below](#when-a-website-upgrade-is-offered).
For a supported pool installed by hand, run `sudo muster upgrade v1.7.0` on the
main machine. If `cache.budget` is positive, its store read cache must already
be running. Keep any cache disk reservations unchanged during the upgrade.

- Running GitHub jobs go on. The upgrade stops API jobs and commands started
  with `muster run`; start them again afterwards. A stopped API job shows
  `unknown`.
- There is no way back to an older version. Older programs refuse a pool that
  runs v1.7.0.

When the upgrade is finished and you installed the pool by hand, put the
[verified v1.7.0 executable](#verify-a-download-by-hand) at your usual `muster`
path. Then run `sudo muster install` once, check `sudo muster status` and run a
fresh GitHub job.

To see the [level](#choose-which-jobs-start-first) of a waiting job, the place
kept free for it and the processor names on the website, run
`sudo muster link --enable-reads` on the main machine once, read the notice and
type `yes`. Without it, everything you saw before stays.

### From v1.1.5 or v1.2.1 to v1.3.1

The website offers only the newest version, and v1.7.0 cannot be reached in one
step from here. So run `sudo muster upgrade v1.3.1` on the main machine first,
also on a pool set up on the website. When `sudo muster status` says
`Upgrade to v1.3.1 completed.`, go on
[to v1.7.0](#from-v131-v140-v150-or-v160-to-v170). If you installed by hand, the
older program needs your pool file for this: `sudo muster status --config FILE`.
If `cache.budget` is positive, its store read cache must already be running.
Keep any cache disk reservations unchanged during the upgrade.

Once the upgrade finishes, put the [verified v1.3.1 executable](#verify-a-download-by-hand)
at your usual `muster` path if you installed by hand, then run `sudo muster install`
once. Keep the prior executable for recovery. Check `sudo muster status`
and run a fresh GitHub job. If the upgrade stops, see
[upgrade recovery](#recover-an-interrupted-upgrade).

### From v1.1.4 to v1.1.5

If **Machines** offers the upgrade, follow the website steps below for the offered version. For a supported pool installed by hand, run `sudo muster upgrade v1.1.5` on the main machine. If your pool has a cache reservation, its store read cache must already be running.

After the pool finishes upgrading, check `sudo muster version` on the main. A
pool installed by hand may still have the older executable at `muster`. Keep
that copy for recovery and put the [verified v1.1.5 executable](#verify-a-download-by-hand)
at your usual `muster` path. Then run `sudo muster install` once to apply
the machine-agent repair. Check `sudo muster status` (use `--config FILE`
for your own pool file) and run a fresh GitHub job.

### When a website upgrade is offered

Use the version **Machines** offers your pool. The documented sources are v1.1.2 or v1.1.3 for v1.1.4, v1.1.4 for v1.1.5, v1.1.5 or v1.2.1 for v1.3.1, and v1.3.1, v1.4.0, v1.5.0 or v1.6.0 for v1.7.0.

1. Open **Machines** for your pool and choose **Upgrade**. After a release, the button can take up to an hour to appear.
2. Check the version and machine order, then choose **Start upgrade**.
3. Muster verifies the release on each machine and updates the main machine, then the workers one at a time. Running GitHub jobs keep going. Allow about a minute per machine when all goes well, and 30 minutes or more per machine when the pool is full of jobs; new jobs may wait while a machine switches.
4. The page shows the current step, the machine and the versions it has verified. You can close it at any time and come back. When it shows **Done**, check the versions and run a fresh GitHub job.

If the upgrade stops at a machine and the page offers **Upgrade** again, fix the reason shown and confirm again. Machines already verified at the new version are skipped. If the page says **Interrupted**, follow [upgrade recovery](#recover-an-interrupted-upgrade) instead.

The website can upgrade eligible pools with one machine or several, including isolated Docker and existing cache reservations. It does not change those reservations or install a different isolated Docker helper. It cannot skip an intermediate version the page says is required. A joined privileged Docker worker blocks the upgrade, even if withdrawn; never give it pool credentials. A pool installed by hand uses the command for its supported target from the main machine. Linking its reports to the website does not enable website upgrades.

#### A worker is not set up for upgrades from the site

If the page names a worker that is not set up for upgrades from the site, run `sudo muster add` without a key on a worker added through the site; for a worker joined by hand, use its `join` command instead. After the worker checks in, choose **Upgrade** again when offered. If an upgrade is already in progress, follow the page's instructions for the target instead.

### From v1.0.x to v1.1.4: upgrade by hand

Use an existing website pool with a current report that lists every machine. Start with all machines on the same supported v1.0.x version. Keep membership, pool settings, k3s and Cilium unchanged. Enrolled isolated Docker machines must be Ready with a free slot and keep their runtime, helper and disk reservations. If you added a runner cache by hand or still have a privileged Docker worker joined, don't use the copied commands.

1. Back up the serving executable, active pool file, address and worker settings. Stop development runs.
2. Open **See upgrade commands** when **Machines** offers v1.1.4. If the page does not offer that version, these steps do not apply. The new-machine installer does not upgrade a pool.
3. Run the fetch block on **every** machine. Wait for `Verified v1.1.4` on each one. Keep the old binaries.
4. Run the target `install` block on the main. Run the access and `join` blocks for each worker, one at a time, on the machines named on the page.
5. Run the final `install` block on the main. When the main and all workers report v1.1.4 and are Ready, run `sudo /var/lib/muster-machine-add/muster-v1.1.4 status` on the main and run a fresh GitHub job. Use that verified target path if the final step warns it could not update the usual `muster` executable. The upgraded machines are set up for future website upgrades, subject to the limits above.

Use fresh temporary access for each worker. Keep the file private and delete the main's original after each `join`. If a step stops, delete any remaining copies and withdraw unused access on the main with the target executable: `sudo /var/lib/muster-machine-add/muster-v1.1.4 upgrade-access --worker WORKER_NODE --withdraw`. Use the worker's exact node name. Follow [upgrade recovery](#recover-an-interrupted-upgrade) before rerunning any step.

If a machine loses power during a supported manual isolated Docker upgrade, bring it back online and rerun the same `install` or `join --kubeconfig` command with its original options.

## Uninstall the pool

Use this to retire the pool without deleting the data you keep outside it.

1. Stop submitting jobs and wait for existing work.
2. [Remove workers](#remove-a-machine-added-from-hosted-muster).
3. Back up the pool file, App key, wanted history and any stored configuration; keep bucket credentials separately.
4. On the main run `sudo muster uninstall` using the serving executable.
5. Check GitHub for remaining registrations.
6. After successful cleanup, remove the machine in Hosted.

If you intend to permanently delete managed isolated Docker storage, v1.1.1 keeps the purge program after uninstall. Run the exact purge command printed after successful teardown. If teardown says it could not keep the program, follow its fetch instructions.

**On v1.0.x only:** save the serving executable outside the uninstall paths first (for a site-installed binary, `sudo cp /var/lib/muster-machine-add/muster /root/muster-purge`). After uninstall succeeds, use `/root/muster-purge` in the printed purge command without changing any arguments. Delete the saved executable after purge succeeds.

**You should see:** local components and runner registrations removed; your GitHub App, bucket, original pool file and operator firewall rules remain.

**If not:** preserve the state and executable and follow the reported resume instructions. Don't delete isolated-Docker backing or tear down Kubernetes to force a check. If the App or grant is permanently gone, follow the offline path.

### Uninstall when the App is gone

Use the offline path only when the original App or grant cannot be restored and ordinary uninstall offers it.

1. Drain jobs and remove workers just as for ordinary uninstall.
2. Run the exact command it prints. For the usual site-installed path:

   ```sh
   sudo /var/lib/muster-machine-add/muster uninstall --without-github
   ```

3. Note the offline registrations it reports.
4. After regaining access, check their **Settings → Actions → Runners** pages; remove only registrations you own.

**You should see:** local cleanup succeeds, and reachable registrations that Muster can verify are removed.

**If not:** a temporary GitHub outage or rate limit calls for retrying ordinary uninstall. If the offline run was interrupted, use its existing mode and executable; don't switch binaries or tear down Kubernetes to bypass a refusal.

## Recover an interrupted upgrade

Use this after a power failure or a restart during an upgrade, or when the page says **Upgrade interrupted**. If the pool still runs v1.6.0 or older, start with [the section for it](#if-the-pool-still-runs-v160-or-older). If you upgraded step by step with `install` and `join`, use [the section for that](#continue-an-upgrade-made-by-hand-with-install-and-join).

1. Turn on every machine of the pool. Wait until `sudo muster status` answers on the main machine.
2. If the website shows **Finish upgrade**, choose it. Or run the same command once more on the main machine:

   ```sh
   sudo muster upgrade vX.Y.Z
   ```

   Replace `vX.Y.Z` with the version you were upgrading to. No other options are needed.
3. Follow it with `sudo muster status`.

This works whether the main machine, another machine or all of them lost power. GitHub jobs on machines that stayed on keep running. API jobs and commands started with `muster run` may be stopped; start them again afterwards. If another machine restarts while the main machine stays on, the upgrade names it and stops: run the command once more when it is back.

- **The command says** `read serving executable`**:** the main machine has only just started. Wait a minute and run it again.
- **A machine is still off:** Muster names it and waits 5 minutes. Turn it on, then run the command again.
- **A machine is broken for good:** keep it off. Do not remove a machine that can still be switched on. The command above waits 5 minutes for it and then prints the command that removes it. Run that one with the same program as the upgrade: if you used `./muster-vX.Y.Z`, write that where the printed command says `muster`. Then run the same upgrade command again. If it says the machine must have been away for at least 5 minutes, try again after a minute. If a job was running on it, the command prints one more command for that; run it and try again after a minute.
- **Muster names a time:** a machine may still be loading the new version. The upgrade waits for that, at most 15 minutes. If the command ended with `run the same upgrade command again after` and a time, run it again then.
- **A newer version is out:** ask for that one. Muster first finishes the interrupted version (step 1 of 2), then goes on to the newer one by itself (step 2 of 2). Keep all machines on until both are done.

**You should see:** `Upgrade to vX.Y.Z completed.` in `sudo muster status`, and **Done** on the website.

**If not:** if Muster cannot prove that it is safe to go on, it stops and says what is different, for example that a machine has another disk. Don't reinstall the pool or the machine. [Get help](#watch-the-pool-and-solve-common-problems) with the output of `sudo muster status`, with private names removed.

<a id="the-main-machine-stopped-while-another-machine-was-being-upgraded"></a>
<a id="the-main-machine-stopped-while-it-restarted-the-signer"></a>

### If the pool still runs v1.6.0 or older

Use this if an upgrade to v1.3.1, v1.4.0, v1.5.0, v1.6.0 or v1.7.0 stopped. If you were upgrading to an older version, [get help](#watch-the-pool-and-solve-common-problems).

**Is a machine broken for good, is it the only one for isolated Docker, and does the pool have Docker job sizes?** Then [get help](#watch-the-pool-and-solve-common-problems) before you remove it. An upgrade to v1.6.0 or older cannot be finished in such a pool without that machine, and a new one cannot be added in the middle. Until then, it is possible that no machine of the pool takes new jobs.

First turn on every machine of the pool and wait until `sudo muster status` answers on the main machine. If you installed by hand and came from v1.1.5 or v1.2.1, use `sudo muster status --config FILE` with your pool file, also if the command prints only its usage. Then run the same `upgrade` command once more, or press the button if the page shows one. That is enough if the power failed during the main machine's own part. If an older program than that version refuses, run the command with the [verified program of that version](#verify-a-download-by-hand) instead, for example `sudo ./muster upgrade v1.6.0` in the directory where you verified it. If it prints a command that removes a broken machine, run that one with the same verified program too. If the command names a time, wait until then and run it again. If it says `recorded native upgrade: phase=control-agent`, let the jobs on the main machine finish, restart it and run the command again.

The program of v1.6.0 and older cannot go on alone if the power failed during the part of another machine, or while the main machine restarted the program that signs stored files. Then the page shows two commands, or the program says for example `recover the interrupted worker upgrade on` or `recover the interrupted artifact signer on` and the name of a machine, or `recorded native upgrade: phase=artifact-signer`. In these cases go on with the program of v1.7.0:

1. Leave every machine on. Do not remove a machine that can still be switched on, and do not reinstall the pool.
2. On the main machine, in your own home directory, get a fresh copy of v1.7.0. The command checks its signature:

   ```sh
   sudo rm -f ./muster-v1.7.0 && sudo muster release fetch v1.7.0 --output ./muster-v1.7.0
   ```

   If it says that the release is not newer, v1.7.0 is already installed: in the steps below, write `muster` instead of `./muster-v1.7.0`. After any other error, do not go on with a file of this name; run the command again.
3. When it has ended without an error, run in the same directory:

   ```sh
   sudo ./muster-v1.7.0 upgrade v1.7.0
   ```

4. Follow it with `sudo muster status`. The pool first finishes the version it was on its way to, then goes on to v1.7.0. If a machine is broken for good, the command waits 5 minutes for it and prints the command that removes it. Run that one with the program of v1.7.0, so with `./muster-v1.7.0` where it says `muster`, then step 3 again.
5. When the status says that the upgrade to v1.7.0 is completed, run `sudo muster version`. On a pool that you set up by hand it still shows the old version, because Muster does not replace a program that you put there. Put the new one in its place, here the usual path:

   ```sh
   sudo install -m 0755 ./muster-v1.7.0 /usr/local/bin/muster
   ```

   On a pool made on the website, run `sudo ./muster-v1.7.0 install` instead if it still shows the old version.

**If the command says** `read serving executable`**:** the main machine has only just started. Wait a minute and run it again.

**If the command says** `can go on only after a restart of the main machine`**:** let the jobs on the main machine finish, restart it and run step 3 again.

**If the upgrade stopped with** `cannot change artifact signer inputs or ingress rules`**:** the usual reason is that Ubuntu updated the system's certificate list. v1.6.0 and older cannot go on then; steps 2 to 4 can. If `sudo muster status` says that the last install did not finish, first run `sudo muster install` once with the program that is still installed, your pool file and its original options. If step 3 stops with the same words, something else was changed: get help.

**If a machine is broken for good and the program says** `unfinished runner Pod`**:** v1.6.0 and older do not print the command for it. It is the one under [non-graceful shutdown](#non-graceful-shutdown-steps). Use it only for a machine that is switched off and stays off.

**You should see:** `Upgrade to v1.7.0 completed.` in `sudo muster status`.

**If not:** [get help](#watch-the-pool-and-solve-common-problems) with the output of `sudo muster status`, with private names removed, and the time of the power failure.

### Continue an upgrade made by hand with install and join

Use this when the page says **Interrupted** or a by-hand step stops. Do not start another upgrade just to clear it.

1. Keep both versions of the executable, the active pool file, worker settings and recorded phase.
2. On the main, check [local status](#watch-the-pool-and-solve-common-problems) with the serving executable. Make sure the old upgrade process is no longer running. A recorded step does not prove it has exited.
3. Compare the step, machine and versions with the page. Follow the local recovery instructions for that exact state. For a by-hand upgrade, use **Continue** or **Review the final upgrade step** only if the page offers it for that state.
4. After by-hand recovery, if you use your own pool file and every machine is serving the target, run `install` once more on the main with the same verified target executable, pool file and install options. This lets Muster report the finished upgrade. Wait for the next current report.

If you were upgrading a machine with isolated Docker **by hand** with `install`
or `join --kubeconfig`, not with `upgrade`, wait until that machine and its k3s
service are back. Then run the same command on it again with the same verified
target program and its original options. If it asks you to run a command again,
repeat exactly that one.

**You should see:** the expected version on Ready machines. Once the main reports completion, the website can show **Done**.

**If not:** stop and [get help with redacted status](#watch-the-pool-and-solve-common-problems) if status only links back here, the old process may still be running, the API is offline or the instructions do not match. Don't clear the recorded step, run an older `install` or `join`, reuse a temporary credential or change membership to bypass a refusal.

## Bring a pool back on another machine

Use this when the main machine is gone for good: broken, stolen or sold. If only
another machine of the pool is gone, [take it out](#pause-resume-or-take-out-a-machine)
instead. If the main machine was only off for a while, switch it on and do nothing else.

This needs a backup, so turn backups on while everything works.

### Turn on the backup of the main machine

The pool needs Muster v1.8.0 or newer and [storage](#set-up-storage-and-pass-a-file-between-jobs),
and it must be connected to Hosted Muster. A pool that was installed by hand gets storage only at its
first installation, from `store` in its pool file.

1. On the main machine run:

   ```sh
   sudo muster backup recovery-file
   ```

2. Copy the text it shows into your password manager, outside this pool. Then type its last 6 characters.

**You should see:** within an hour, **Last good backup** with a time on the pool's page in Hosted.

**If not:** the page says why there is none. `sudo muster status` on the main machine says more.

From then on the main machine saves an encrypted backup in your own storage each day, and within
an hour after you change settings. Nobody can read it without the recovery text. We cannot either,
and Hosted never asks for it. Whoever has the text and can read your storage also has the keys of your
GitHub Apps.

Muster cannot show the text again. If you lost it, run the same command again: it makes a new one. Do that too after you
change the storage of the pool, or after you disconnect the pool from Hosted and connect it again. Backups made before
still need the old text, so keep both until there are new backups from seven days.

If you set an expiry rule on the bucket, leave out `_muster-backup/`.

### Too little free memory for a backup

The pool's page says **The last try failed because the main machine had too little free memory**, and `sudo muster status`
says `not enough free memory on this machine`. Jobs are not affected, and the last good backup stays.

This is rare. The backup is made in memory and may use a quarter of the free memory and half of the free space in `/run`, a
folder in memory. In our test the backup of a pool with 137,000 jobs in the last 30 days took 132 MB. On the main machine give
the folder more room, then make a backup:

```sh
sudo mount -o remount,size=2G /run
sudo muster backup now
```

**You should see:** `Backup of this main machine: last one` with the time of now, and soon the same time on the page.

The larger folder lasts until the main machine restarts.

**If not:** other programs use the memory of the main machine. Stop some, or give the machine more.

### What you need for the restore

- Your recovery text, and a key that can read the storage.
- A machine with a fresh Ubuntu, prepared like [a new main machine](#before-you-paste-the-command), with UFW on.
  If the lost machine ran isolated Docker, the new one needs hardware virtualization too.
  The restore unpacks the backup in `/run`, which has a tenth of the memory. The history of 137,000 jobs in our test
  takes 1.2 GB there. With less room the command shows one line that makes more.
- No spare machine? [Use one of the pool](#use-a-machine-of-the-pool).

These are lost in any case: jobs that ran on the lost machine; jobs that started after the backup, on
every machine; changes of the settings and job history since the backup; the past of the charts; kept build disks.

A machine added after the backup does not come back by itself. The restore names it, except in a network of
your own: clean it up and add it again.

### Restore a pool that Hosted set up

1. Switch the lost machine off and keep it off. Two main machines of one pool damage it.
2. In Hosted open the pool. About two minutes after its last report it says that it has not heard from the main
   machine. From ten minutes on it also offers **The main machine is gone for good**: choose that.
3. Read what comes back and what is lost. Tick **The lost machine is off and stays off** and choose **Show the command**.
4. Run the command on the new machine. The page says until when it works. On that machine it asks for the recovery text and the
   storage key. Never enter them in Hosted.
5. Check the time of the backup, then type the name of the lost machine to confirm. Nothing is changed before.
6. Leave the other machines on. You run nothing on them. From here it takes five to ten minutes.

**You should see:** **The pool is back.** in the terminal, and every step on the page with a time. The next job runs.

**If not:**

- **The command says that the backup does not fit in `/run`:** run the line that it shows, then the same command again.
- **The old main machine still counts as connected:** after a power failure wait as long as the page says. If it
  still says so then, that machine is on. Switch it off.
- **The command was cut off, or the new machine lost power:** run the same command again on the same machine. If its
  time is over, choose **Show a new command** and run that one.
- **You want to use yet another machine:** switch the one you began with off first. Then choose **Show a new command**.
- **A machine of the pool is not back after ten minutes:** the end of the command says what that machine needs. If you no longer have it,
  [remove it](#remove-a-machine-added-from-hosted-muster).

### Restore a pool that you installed by hand

A pool that uses a NetBird server of your own cannot be restored yet.

1. Switch the lost machine off and keep it off. Take it out of your own network.
2. Give the new machine the name and the address of the lost one in that network. The page
   **The main machine is gone for good** in Hosted shows the name. If the address or the name of the network
   interface is not right, the command below says what to change and changes nothing itself.
3. On the new machine [get the program](#verify-the-linux-amd64-program) in the version that the page names. Another version cannot read the backup.
4. Run `sudo ./muster restore` and go on with step 5 above.

### Use a machine of the pool

A machine of the pool can become the main machine. Its running jobs stop.

1. On that machine run `sudo systemctl disable k3s-agent && sudo reboot`, and after the restart
   `sudo /var/lib/muster-machine-add/muster leave --local-cleanup`.
2. Run the restore on it as above.
3. Afterwards [remove](#remove-a-machine-added-from-hosted-muster) the entry it had as another machine of the pool. The end of the
   restore names it.

### After a theft or a sale

Whoever has the lost machine also has the keys on it. If it is broken and nobody else gets it, skip this.

1. GitHub: for each App that the page names, make a new private key on the App's page at GitHub, copy the file to the main
   machine and run:

   ```sh
   sudo muster github-app-key FILE
   ```

   It starts to use the new key and then names the old one. On the App's page, delete every private key but the one you just
   made. The pool knows only the keys from the backup, and the lost machine can have a newer one. If another pool or program
   uses the same App, give it a new key too before you delete the others.

   Did you connect an organization after the backup? The restored pool does not know that App, and the page does not name it.
   Delete it at GitHub yourself, and connect the organization again.
2. Storage: make a new key at your storage provider. On the main machine, put it into the file that `store.credentialsFile`
   in your pool file names; the pool file of a website pool is `/var/lib/muster-machine-add/pool.yaml`. Then run
   `sudo muster install`, and after it `sudo muster backup now` to see that the key works. Then delete the old key at the
   provider. Does `store` or `store.compilerCache` name another key file, such as `lifecycleCredentialsFile`? Do the same for
   each of these keys: the lost machine has them all.
3. Runner proof, if the pool has it: with its key somebody can sign false statements in the name of your pool. To get a new key,
   switch off every repository on the **Runner proof** page (site changes must be on) and wait until the page says off. Then run
   `sudo rm /var/lib/muster-machine-add/site-runner-attestation.pem` on the main machine, and switch the repositories on
   again. Replace the public key in every project that checks the statements. Statements signed before no longer count there.
   If your pool file names the key itself (`store.runnerAttestation.keyFile`), put a new key into that file and run the install again.
4. The pool's own key for Hosted cannot be changed yet. Somebody who has it can pretend to be this pool there and read what
   Hosted sends to it, such as the jobs of an API key. If that matters to you, set up a new pool.

**You should see:** the page says that no old GitHub key that the pool knows works any more. That can take an hour. At GitHub,
each App has only its new key.

## Restore a personal GitHub App after reinstall

Use this if you are restoring an original personal App or reconnecting an empty bound pool.

1. Before deleting an old App, compare its GitHub App ID with `githubRepositoryApps` in every pool that might use it. If unsure, keep the App. A site-added main records the active file path in `/var/lib/muster-hosted-app/install.json`.
2. If the original App still works, restore the exact intended `scope.repositories`, `githubRepositoryApps` App ID, installation ID and root-readable private-key path from your saved file. Restore any per-repository public opt-in if applicable.
3. Check on GitHub that the original installation still grants exactly those repositories.
4. Run `sudo muster install` on the main if you restored the file.
5. If the old App or key is unavailable and Hosted offers **Reconnect personal repositories** for an eligible empty pool, sign in with the same bound GitHub account and use the offer to make a new private App with only the intended repositories selected.
6. Run a fresh native workflow before deleting anything else on GitHub.

**You should see:** the same bound account, restored intended repositories and a successful new job.

**If not:** don't install a different account's App or delete an old one while its use is uncertain. Check the reason in Hosted and [get help](#watch-the-pool-and-solve-common-problems) with redacted status if needed.

## Limits

- Use Linux amd64 and machines you control. Keep a pool for your own projects; use a different pool for another owner. Hosted Add does not attach a pool installed by hand. Don't route fork jobs to organization-level Muster runners (including indirect `pull_request_target` and `workflow_run` triggers). Personal public repositories use the explicit opt-in and approval above.
- Development runs are native commands, not GitHub jobs: no Docker, local environment, workflow setup, persistent workspace or result-file downloads. One run at a time; upload and output total 256 MiB. GitHub jobs get room first. Revoking a bundle prevents new requests; it doesn't stop an existing run. SSH mode does not answer prompts or forward your agent.
- Files between jobs is not a shared build cache and v1.0 uses R2, not general S3. Ordinary GitHub artifact actions and GitHub caches still work. Deploy is a dedicated protected-repository route, not a general production runner.
- Eligible website pools on v1.3.1 or later can upgrade to v1.7.0 when **Machines** offers it. For older pools, follow the [version-by-version instructions](#upgrade-a-joined-pool) first. Hosted does not offer v1.1.0 or v1.1.1 as upgrade targets. There is no general in-place upgrade from v0.x or automatic isolated Docker helper rotation on release. A signed release or visible machine is not a compatibility guarantee.

## Verify a download by hand

Choose the installer only for adding a machine; choose the verified program for an existing Linux amd64 development machine.

For an existing pool, Hosted can still use the matching installer for a pool on the v1.1.0 or v1.1.1 preview. Neither preview is offered for new pools.

### Supported Hosted installers

- [v1.7.0](https://get.muster.swenor.app/v1.7.0)
- [v1.6.0](https://get.muster.swenor.app/v1.6.0)
- [v1.5.0](https://get.muster.swenor.app/v1.5.0)
- [v1.4.0](https://get.muster.swenor.app/v1.4.0)
- [v1.3.1](https://get.muster.swenor.app/v1.3.1)
- [v1.2.1](https://get.muster.swenor.app/v1.2.1)
- [v1.1.5](https://get.muster.swenor.app/v1.1.5)
- [v1.1.4](https://get.muster.swenor.app/v1.1.4)
- [v1.1.3](https://get.muster.swenor.app/v1.1.3)
- [v1.1.2](https://get.muster.swenor.app/v1.1.2)
- [v1.1.1](https://get.muster.swenor.app/v1.1.1)
- [v1.1.0](https://get.muster.swenor.app/v1.1.0)
- [v1.0.1](https://get.muster.swenor.app/v1.0.1)
- [v1.0.0](https://get.muster.swenor.app/v1.0.0)
- [v0.9.0](https://get.muster.swenor.app/v0.9.0)
- [v0.8.0](https://get.muster.swenor.app/v0.8.0)
- [v0.7.0](https://get.muster.swenor.app/v0.7.0)
- [v0.6.0](https://get.muster.swenor.app/v0.6.0)
- [v0.5.0](https://get.muster.swenor.app/v0.5.0)
- [v0.4.0](https://get.muster.swenor.app/v0.4.0)
- [v0.3.0](https://get.muster.swenor.app/v0.3.0)

### Download and inspect the installer

Use this instead of piping the installer into the shell directly.

1. Replace `vX.Y.Z` with the exact offered version and run in a private directory:

   ```sh
   (
     set -eu
     work=$(mktemp ./.muster-install.XXXXXXXX)
     trap 'rm -f -- "$work"' EXIT
     status=$(curl --disable -fsS --proto '=https' --write-out '%{http_code}' \
       --output "$work" https://get.muster.swenor.app/vX.Y.Z)
     [ "$status" = 200 ]
     ln -T -- "$work" muster-install.sh
   )
   ```

2. Read `muster-install.sh` before running it: the signature authenticates the binary, not the script itself.
3. As your normal user run `sh ./muster-install.sh <KEY>` with the exact one-time setup key from Hosted.

**You should see:** a direct HTTP 200 without redirects, followed by the same verification and setup as the copied command.

**If not:** stop on an unexpected change or failed download. The command doesn't overwrite a local file; use a different private directory.

### Verify the Linux amd64 program

Use `curl`, OpenSSH `ssh-keygen` and coreutils to verify the exact published tag linked from [Muster releases](https://github.com/swenor-consulting/muster-releases/releases).

1. Make a directory outside the Git worktree that only you can write, for example `mkdir -m 700 "$HOME/muster-tools"`.
2. Change to that directory, for example `cd "$HOME/muster-tools"`.
3. Set `release` in this block to the exact tag approved for your pool. Keep the signer below; don't use a replacement key from the download.

   ```sh
   (
     set -eu
     release=v1.1.4
     base="https://github.com/swenor-consulting/muster-releases/releases/download/$release"
     work=$(mktemp -d ./.muster-release.XXXXXXXX)
     trap 'rm -rf -- "$work"' EXIT
     for file in SHA256SUMS SHA256SUMS.sig muster-linux-amd64; do
       curl --disable -fsSL --proto '=https' --proto-redir '=https' --max-time 300 \
         --max-filesize 268435456 --output "$work/$file" "$base/$file"
     done
     printf '%s\n' 'muster-release ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIFe4DJqo3z0Q9RKp5Q3r8XgbKLP9QVbeRrGJ9DRysoTS' \
       > "$work/allowed_signers"
     ssh-keygen -Y verify -f "$work/allowed_signers" -I muster-release \
       -n "muster-release-$release" -s "$work/SHA256SUMS.sig" < "$work/SHA256SUMS"
     (cd "$work" && sha256sum muster-linux-amd64) > "$work/observed"
     cmp "$work/SHA256SUMS" "$work/observed"
     chmod 0755 "$work/muster-linux-amd64"
     ln -T -- "$work/muster-linux-amd64" ./muster
   )
   ```

4. Run `./muster version` and check it matches the tag.

**You should see:** successful signature verification and a new executable at `./muster` reporting the exact version.

**If not:** don't execute a temporary or unverified download. Use a different directory if a `muster` file already exists. If you also need a runner catalog or Kata helper, use the same release's signed assets; don't mix versions.

## Terms of use

Copyright Swenor Consulting. All rights reserved. Invited users may install and use the published releases on machines they own or control, free of charge until further notice. No redistribution. Provided as is, without warranty.
