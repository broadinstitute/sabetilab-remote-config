# Legacy remote access and run upload: how it actually works (findings, Nov 2026)

These notes record what was verified on 2026-11-04 by reading this repo and the
uploader repo, checking public DNS and the cloud consoles, and examining the
running relay. They describe the system **as deployed**, which differs in places
from what the README implies. Account numbers, instance and key IDs, and other
operational identifiers are deliberately left out of this public repository.

For replacement options, see [`REMOTE_ACCESS_OPTIONS.md`](REMOTE_ACCESS_OPTIONS.md).

## 1. Components

| Component | Where the code lives | What it does |
|---|---|---|
| **Field node**: a lab-owned Ubuntu laptop next to a Windows MiSeq | This repo, `field-node/*.yml` | Serves an SMB share that the MiSeq writes runs to. Uploads the runs (historically to DNAnexus, via `roles/dx-streaming-upload`). Keeps a reverse SSH tunnel open to the relay. |
| **Relay ("manager")**: one EC2 VM, `manager.sabeti-aws.net` | This repo, `management-node/` (Vagrant plus Ansible) | Receives the reverse tunnels and is the SSH jump host for operators. |
| **Route53 zone** `sabeti-aws.net` | AWS console; populated by `field-node/files/update_route53.py.j2` | Holds an A record per node (its public IP) and a TXT record per node (its tunnel port). |
| **GCS uploader** `sequence-upload-to-gs` | Separate repo, [broadinstitute/sequence-upload-to-gs](https://github.com/broadinstitute/sequence-upload-to-gs) | A cron job that tars a run in increments, uploads the pieces, and joins them with `gcloud storage compose` at the end of the run. It runs **directly on Linux instruments** (the NextSeq 2000) and on companion laptops. |
| **This repo's `ct-gs-upload-playbook` branch** | Unmerged work in progress | An Ansible play to deploy that uploader onto *field nodes*. It is incomplete: it clones a `master` branch that doesn't exist (the repo's default branch is `main`), and its cron task depends on an undefined `mode`. **It is not what runs on the NextSeq.** |

## 2. How the reverse tunnel works

```
field node                                   relay (manager.sabeti-aws.net)
----------                                   ------------------------------
systemd: autossh-tunnel-client
  autossh -M 0 -N -R 0:127.0.0.1:6112 autossh@manager ...
        |  remote port 0  =>  the relay picks a free port N
        |  ssh prints "Allocated port N for remote forward"
        v
  | xargs update_route53.py   --> writes N to /var/run/autossh/...
                              --> UPSERTs TXT  <node>.sabeti-aws.net = "PN; Last update <UTC>."
cron :05/:35  update_route53.py   (refreshes the node's A record if its public IP changed)
cron 04:00    service autossh-tunnel-client restart   (daily; usually yields a new N)

operator: ./connect.sh <node>
  dig A manager.sabeti-aws.net @ns-491.awsdns-61.com          -> relay IP
  dig TXT <node>.sabeti-aws.net @ns-491.awsdns-61.com         -> port N
  ssh -o ProxyCommand="ssh -W %h:%p <you>@<relay>" <you>@localhost -p N
```

- **The TXT timestamp is not a heartbeat.** It changes only when the port or IP
  changes. To see whether a tunnel is live, check for a listener on the relay
  (README, "When connected to the manager...").
- **The tunnel survives relay IP changes without help.** The client refers to the
  relay by hostname, keeps retrying (`AUTOSSH_GATETIME=0`), and detects a dead
  connection in about 3 minutes (`ServerAliveInterval 60` with
  `ServerAliveCountMax 3`). It skips host-key checks.
- **The client config does not verify the relay.** `StrictHostKeyChecking=no`
  and `UserKnownHostsFile=/dev/null` mean a node would connect to whatever
  server answers at that IP.

## 3. How operator accounts and keys work (the main source of lockouts)

- Ansible creates an account for each GitHub username in `github_usernames_with_access`
  and `github_usernames_with_sudo_access`. It then copies `https://github.com/<user>.keys`
  into `authorized_keys` **once, when the playbook runs**. The relay and the nodes
  never look keys up on GitHub again.
  - **Consequence:** a key added to GitHub later is never accepted until someone
    re-runs the playbook or adds the key by hand.
  - The former maintainer confirmed in Slack (2023-11-17) that he did this by hand
    for new keys.
- `files/clear_and_expire_password.sh` deletes and expires the passwords of sudo
  users. The first SSH login is therefore forced to set a new password. That
  change can't happen through a non-interactive `ProxyCommand` hop, which is the
  README's "prompts repeatedly for a password change" problem. Log in to each
  host directly once first.
- `connect.sh` needs a login on **both** the relay and the node. Fixing only one
  of them doesn't help.
- The relay runs a very old OpenSSH (6.9).
  - ed25519 keys work from modern clients.
  - RSA keys need `-o PubkeyAcceptedAlgorithms=+ssh-rsa` on OpenSSH 8.8 and later,
    because the server predates rsa-sha2 signatures.

## 4. State as found on 2026-11-04

**Relay**
- It is a single VM launched in **April 2016**.
- Its OS is **Ubuntu 15.10**, which went end-of-life in 2016.
- It has no Elastic IP, no SSM, no serial console and no backups.
- Its firewall allowed **all TCP ports from anywhere**. With `GatewayPorts yes`
  (`management-node/manager-base.yml`), every tunnel port was reachable from the
  internet. That exposed each field node's sshd publicly.
- **No current maintainer could log in.**

**Live tunnels:** only **2 of the 13** node records in the zone had a listening
tunnel port: `kgh-uploader` and `sabeti-uploader-2`. The TXT records of the others
were last updated between 2018 and 2026-06.

**Field-node credentials:** each node's `update_route53.py` holds an AWS key whose
policy (README, "AmazonRoute53FullAccess") can modify **every** hosted zone in
that account, not just `sabeti-aws.net`.

**Changes made 2026-11-04**
1. Snapshot of the relay's root volume taken (first ever).
2. Relay firewall narrowed to **TCP 22 only**.
   - `connect.sh` and the Ansible inventory already connect to `localhost:<port>`
     *on* the relay, so they are unaffected.
   - Tunnel ports are no longer reachable from the internet.
3. Relay moved to a **static (Elastic) IP**. The `manager` and apex A records were updated.
   Future relay rebuilds can cut over by moving the IP, with no DNS change.
4. **Admin access restored** in a ~2-minute stop/start window, by editing the root volume
   from a rescue instance:
   - added current maintainer keys and a lab-owned break-glass key
   - removed the original EC2 keypair key
   - locked and expired former members' accounts, keeping them so the change is reversible
   - set `GatewayPorts no`, so tunnel listeners now bind to loopback only
5. **The field nodes' tunnels reconnected on their own** about 4 minutes after the
   relay restarted. Nothing had to be done at the sites.
6. **Current maintainer access restored on the two live field nodes** (`kgh-uploader`
   and `sabeti-uploader-2`): current GitHub keys added to the maintainer's
   `authorized_keys`, plus passwordless sudo. `connect.sh` now works end to end for them.

**Still open**
- **Field-node keys are otherwise stale.** The field nodes got the same one-time copy of
  GitHub keys as the relay. Former members' access on the two live nodes still needs
  removing, and the 11 unreachable nodes have only their original key snapshot. Refresh
  each node's `authorized_keys` once it is reachable, by console access or by re-running
  `field-node/node-users.yml`.
- **The relay OS is still Ubuntu 15.10.** Preferred fix: build a fresh LTS relay next to the
  old one, then move the Elastic IP over. The new relay must accept SHA-1 `ssh-rsa`
  signatures for the `autossh` user, because some field nodes run OpenSSH 6.9.

## 5. NextSeq 2000 (Sabeti lab, instrument serial VH01619): upload outage (resolved 2026-11-04)

**Summary:** automatic uploads stopped in mid-May 2026 because the instrument lost its
network connection. The LAN cable was in the wrong Ethernet port. Moving it on
2026-11-04 restored uploads for new runs. The uploader itself was never broken.

**Normal behaviour:** the instrument runs the `sequence-upload-to-gs` cron job as
`ilmnadmin` and writes to `gs://viral-sequencing/flowcells/sabeti-nextseq/`. Each
run produces three objects:
- `<run>/<run>.tar.gz`
- `<run>.tar.gz.README.txt`
- `<run>_RunInfo.xml`

**Evidence**

| Observation | Meaning |
|---|---|
| Runs up to and including **#148 (2026-03-26)** are in the bucket in uploader format | Automatic uploads worked until about April 2026 |
| Runs **#149–161 and #163** are absent | About 14 runs were not uploaded automatically |
| #162, #164 and #165 are in the bucket as *native directory trees* (hand-named sample sheets; `Autofocus/` included, which the uploader excludes), uploaded 2–4 days after each run | Someone uploaded these by hand |
| The uploader's service-account key is enabled and doesn't expire, but **last authenticated on 2026-05-17**, per IAM Policy Analyzer (activity observed through 2026-10-30) | The client stopped calling Google; the credential was not revoked |
| The uploader calls `gsutil` only when a run folder is under 7 days old | Runs after May 17 never triggered it |

**Cause: the instrument had no network.** A read-only diagnostic at the instrument
console on 2026-11-04 found:
- **The uploader was healthy.** The hourly cron job was still running as `ilmnadmin`,
  the scripts and gcloud were intact, and the service account was still the active
  credential. Each pass built local tar parts, and then every push to GCS failed.
- **The lab LAN port had no IPv4 address,** so DNS lookups failed and gsutil could not
  reach Google. This most likely began when the instrument was shut down on 2026-05-18
  and rebooted on 2026-05-20, which matches the last authentication on 2026-05-17.
- **The LAN cable was in the rear *left* Ethernet port.** Illumina designates that port
  for an optional second network (such as a NAS). The rear *right* port, which Illumina
  designates for internet, was empty.
- **The OS had not changed.** The instrument is still on control software 1.7.2 and
  CentOS 7.9. An earlier guess, that a control software 2.0 upgrade (CentOS 7 to
  Oracle Linux 9) had wiped the uploader, is ruled out.

**Fix (2026-11-04):** the cable was moved to the rear right port. The instrument got a
DHCP address, DNS and HTTPS to Google work, and the next cron pass reached the bucket.
New runs upload automatically.

**Missed runs:** restoring the network does not backfill on its own. The uploader
considers only runs from the last 7 days, and leftover staging directories from the
failed attempts make it skip runs 150–165 as "upload in progress". Lab staff have
already dealt with the runs missed during the outage, so no backfill is planned.

**Remaining cleanup**
- Delete the stale staging directories for runs 150–165 (about 285 GB).
- Rotate the uploader's log, which has never been rotated (about 1.2 GB).
- There is still no remote admin path to the instrument. It has no tunnel, and inbound
  SSH from the Broad LAN times out.

**Lesson:** nothing alerted. The cron job logged its failures locally for about five
and a half months. A check that alerts when a bucket receives nothing new for N days
would have caught this within a week.

## 6. Branch map (2026-11)

| Branch | Content |
|---|---|
| `master` | Legacy field-node, relay and DNAnexus setup |
| `ct-gs-upload-playbook` | Unfinished Ansible deployment of the GCS uploader to field nodes |
| `ct-cruft-removal` | One-line debug-output removal in `connect.sh` |
| `docs/modern-sequencer-gcp-plan` | Proposed GCP/IAP relay plus native-tree uploader plan |
| `docs/remote-access-findings` | This document and `REMOTE_ACCESS_OPTIONS.md` |
| others | Dormant (2016–2020) or Dependabot updates |
