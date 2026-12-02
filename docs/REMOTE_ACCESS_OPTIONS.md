# Remote access for West African field sites: replacement options

> **Status:** this is a research recommendation, not an adopted decision. For how the
> legacy system works and what was found on 2026-11-04, see
> [`LEGACY_SYSTEM_FINDINGS.md`](LEGACY_SYSTEM_FINDINGS.md).

Prepared 2026-11-04. Writing this report changed nothing in any system. Vendor facts were read from the cited pages on 2026-11-04. Where a page shows its own "last updated" or "validated" date, that date is given in brackets. Anything marked **UNVERIFIED** is inference or comes from secondary sources and needs confirming before anyone relies on it.

## 1. Recommendation

**Primary: Tailscale (SaaS) on the Standard plan, asking for Tailscale's nonprofit and education pricing.**
- Sign-in goes through Broad's Okta (or Google Workspace). Okta SCIM handles per-user deprovisioning.
- The admin policy file lives in this repo.
- Every lab-owned Linux field node runs `tailscaled`, with Tailscale SSH replacing the snapshot of GitHub keys.
- The same field-node laptop (or a small new companion box) acts as a **subnet router** for each site LAN. It uses 4via6, because site LANs will overlap. This is how operators reach Windows MiSeqs, the IRM web UIs and router admin pages without installing anything on those devices.
- By default, nothing is installed on Illumina instruments. They are reached through the site subnet router. On a NextSeq, put an agent directly on the instrument only if Illumina accepts it in writing.
- Tailscale meets the hard criteria: it works with outbound TCP 443 only, it falls back to its relays (DERP) when links are bad, it uses SSO with revocation, it opens no inbound ports, and the client is packaged for CentOS 7 and Oracle Linux 9. At 5 admins the list price is about $40/month.
- It runs alongside the legacy autossh relay, so there is no flag day.

**Fallback: Headscale**, a self-hosted control plane, on a small VM with OIDC sign-in.
- It uses the same Tailscale clients and the same tags, grants and SSH policy model. Moving over means pointing each node at a new login server, not redeploying agents.
- Choose it if Broad IT rejects Tailscale SaaS, if there is a conflict over who owns the `broadinstitute.org` tailnet, or if pricing is unacceptable.
- The cost is that the team again runs an internet-facing server. That is the same kind of system that decayed last time.

**Before either:** harden the legacy relay now (Phase 0). It stays in service for months during the migration.

**The GCP IAP plan:** do not pursue its relay and tunnel half. Keep its native GCS uploader design, which works the same over any remote-access method.

## 2. Comparison

Costs assume about 15 nodes and 5 operators. "C7 / U15.10 / OL9" means CentOS 7, Ubuntu 15.10 and Oracle Linux 9.

| Option | Outbound 443 only, CGNAT | Bad-link behavior | SSO and per-user revocation | Inbound exposure | Agentless LAN devices | Agent on C7 / U15.10 / OL9 | Cost per month | Ops burden | Verdict |
|---|---|---|---|---|---|---|---|---|---|
| **Tailscale** | Yes: DERP relays over TCP 443 | Reconnects on its own; tries direct paths first, then relays | Okta or Google; SCIM on Standard | None | Subnet router plus 4via6 | Package / static binary, best effort / package | ~$40 list, nonprofit discount available | Low | **Primary** |
| **Headscale** | Yes: built-in DERP plus Tailscale's public DERPs | Same client | OIDC (Okta or Google) | One public VM (443, plus UDP 3478) | Same as Tailscale | Same (client v1.80 or later) | One small VM | Medium | **Fallback** |
| NetBird | Yes: WebSocket relay on 443 | Reconnects; relays | Free tier: social login only. Team (€6/user): enterprise IdP, SCIM, audit log | None | Network routes | Not listed / tarball / RHEL 9 repo | €0, or €30 on Team | Low to medium | Viable alternative |
| ZeroTier | Mostly UDP; TCP 443 fallback is slow and meant as a last resort | Fine when UDP works | SSO only on paid plans; no SSH identity | None | Managed routes | Broad support | ~$38 ($18 base, $2 per extra device) | Low | No |
| Cloudflare Zero Trust | **No**: cloudflared needs outbound 7844 TCP/UDP | Good | Okta or Google; 3-minute SSH certificates; 24 h log retention on Free | None | WARP-to-Tunnel routes; browser SSH only on public hostnames | Go binary (**UNVERIFIED** on old OSes) | $0 up to 50 users | Medium | Runner-up if 7844 is open |
| GCP IAP plan (in repo) | Yes | SSH nested inside IAP; idle sessions dropped after 1 h; custom restart logic | Humans good (OS Login); instruments use service-account key files | None (relay is private) | Only through one reverse forward per port | Needs gcloud (bundled Python 3.10+); does not cover legacy nodes | VM plus NAT, ~$15–25 (estimate) | **High** | Not for transport |
| AWS SSM hybrid | Yes | Agent reconnects (anecdotal reports of long port-forwards dropping) | IAM Identity Center | None | Port-forward to a remote host | **C7 not listed; U18.04+ only**; OL9 yes | $0 per node; $0.05 per session | Low to medium | Option for modern hosts only |
| Teleport Community | Yes | Good | Community license excludes organizations of 100+ staff | Public proxy | Yes | Broad support | Enterprise only (price not published) | Medium to high | No (license) |
| Plain WireGuard hub | **No** (UDP only) | Keepalive works | None | Hub UDP port | Yes | No in-kernel WireGuard on C7 or U15.10 | VM | Medium to high | No |
| frp / rathole | Yes (TLS on 443) | Reconnects | Shared tokens only | Relay ports | One port at a time | Static binaries | VM | Medium | No |
| Hardened autossh | Yes, if the relay listens on 443 | autossh retries; stale ports | GitHub keys fetched live (not SSO) | Relay sshd | `-L` through the node | OpenSSH everywhere | Existing VM | Medium | **Do now as a stopgap** |

## 3. Notes on each option

### Tailscale (primary)

**Price and plans**
- Current plans: Personal $0, Standard $8 per user per month, Premium $18, Enterprise custom ([pricing](https://tailscale.com/pricing)).
- The old Starter plan has been folded into Standard.
- The page says "50 tagged resources included; add more for $1/month each". Tagged servers don't use user seats. **UNVERIFIED** whether the 50 also applies on Standard; the comparison table shows that wording only for Personal.
- Personal is ruled out:
  - The FAQ says it "is only suitable for non-commercial use".
  - Tailnets on a custom domain are treated as business use.
  - It lists Tailscale SSH as "Up to 5 hosts".
- Tailscale "offers special pricing for eligible not-for-profit organizations and educational institutions". You apply through Support; the discount amount isn't published.
- Network flow logs and log streaming require Premium. Configuration audit logs come with every plan.

**Connectivity and OS support**
- Only TCP 443 is needed. DERP relays "use HTTPS on port 443". When UDP is blocked, traffic is relayed, which is slower ([firewall ports](https://tailscale.com/kb/1082/firewall-ports), [validated 2026-02-02]).
- Africa DERP regions are Johannesburg and Nairobi. **None was found in West Africa**, so relayed latency from Lagos, Freetown or Dakar is **UNVERIFIED**. Run `tailscale netcheck` at each site ([DERP servers](https://tailscale.com/kb/1232/derp-servers)).
- Packages ([pkgs.tailscale.com](https://pkgs.tailscale.com/stable/), stable 1.104.5) cover:
  - CentOS 7 and 8
  - Oracle Linux 7–10
  - RHEL 7–10
  - Ubuntu 16.04 and later
- There is no Ubuntu 15.10 package. Static tarballs are offered for other distributions "on a best-effort basis" ([static](https://tailscale.com/kb/1053/install-static)).
- Go 1.24 and later needs Linux kernel 3.2 or newer ([Go minimum requirements](https://go.dev/wiki/MinimumRequirements)). Ubuntu 15.10 ships 4.2 and CentOS 7 ships 3.10, so both clear it. **Pilot on a 15.10 laptop before relying on this.**

**Tailscale SSH**
- Available on all plans ([Tailscale SSH](https://tailscale.com/kb/1193/tailscale-ssh), [validated 2026-01-05]).
- The server side runs only on Linux and macOS and needs client v1.24 or later.
- It maps to existing local accounts. It works with tagged hosts.
- Optional check mode makes the user re-authenticate with the IdP. The default period is 12 h; changing it requires Premium.

**Identity**
- Okta and Google are supported natively. The docs list no plan restriction ([SSO providers](https://tailscale.com/kb/1013/sso-providers)).
- **Risk:** tailnets are tied to the email domain. If Broad already has a `broadinstitute.org` tailnet, a separate lab tailnet needs the *alpha* "multiple tailnets" feature, which you get through sales ([multiple tailnets](https://tailscale.com/kb/1509/multiple-tailnets), [validated 2026-02-04]).

**Reaching LAN devices**
- Subnet routers are on all plans. Devices behind a router don't count toward plan limits. Linux routers need IP forwarding ([subnets](https://tailscale.com/kb/1019/subnets), [validated 2026-09-29]).
- 4via6 handles sites that reuse the same address range (for example every site on 192.168.1.0/24). Names look like `192-168-1-1-via-7`. It is available on all plans and recommends routers on v1.102.3 or later ([4via6](https://tailscale.com/kb/1201/4via6-subnets), [validated 2026-10-05]).

**Running directly on an instrument**
- If an agent ever goes on a NextSeq, run `tailscaled --tun=userspace-networking` with `--accept-dns=false`. That leaves the instrument's routes, DNS and firewall untouched ([userspace mode](https://tailscale.com/kb/1112/userspace-networking)).
- The docs don't say whether *inbound* Tailscale SSH works in userspace mode. **UNVERIFIED.**

### Headscale (fallback)
- Latest release is v0.29.7, a security release ([releases](https://github.com/juanfont/headscale/releases)).
- It supports OIDC login, tags, ACLs, grants (since 0.29.0) and Tailscale SSH policy including `check`.
- The minimum client is Tailscale v1.80.
- v0.29.0 made breaking changes to the ACL `*` wildcard and to MagicDNS names. Expect upgrades that need attention.
- The built-in DERP server is off by default and needs UDP 3478 for STUN. Docs warn that if Tailscale's public DERPs are removed, it becomes a single point of failure ([DERP](https://headscale.net/stable/ref/derp/)).
- There is no official web UI and no SCIM. Revocation happens at the IdP plus `headscale` CLI cleanup.

### NetBird
- Plans ([pricing](https://netbird.io/pricing)):
  - Free: 5 users, 100 machines, "Social SSO", NetBird SSH and Network Routes
  - Team: €6 per user. Adds enterprise IdP, SCIM and audit event logging.
- With only outbound TCP 443, traffic still flows through the WebSocket relay; peer-to-peer needs UDP for STUN ([ports](https://docs.netbird.io/about-netbird/ports-and-firewalls)).
- NetBird SSH with per-user OIDC sign-in needs **v0.61.0 or later on every peer**. Upgrading management breaks SSH for older peers ([NetBird SSH](https://docs.netbird.io/how-to/ssh), [updated 2026-10-29]). This is a very new feature.
- The Linux install docs don't mention CentOS 7 ([Linux install](https://docs.netbird.io/get-started/install/linux), [updated 2026-09-17]).
- It is credible, but less proven than Tailscale on old OSes.

### ZeroTier
- Plans ([pricing](https://www.zerotier.com/pricing/)):
  - Personal: free, 10 devices, "non-commercial"
  - Essential: $18 per month for 10 devices plus $2 per extra device; includes OIDC SSO
- When UDP fails, it falls back to ZeroTier's TCP relay, which the docs call "slow". Staff describe it as a last resort ([relay docs](https://docs.zerotier.com/relay/)).
- There is no SSH identity layer, so you would still manage keys. **Rejected.**

### Cloudflare Zero Trust
- Free tier: 50 users, $0, "up to 24 hours" log retention. Pay-as-you-go: $7 per user per month, 30 days of logs ([plans](https://www.cloudflare.com/plans/sase-zero-trust.md)).
- **cloudflared needs outbound TCP *and* UDP 7844.** Port 443 is used only for optional features ([tunnel firewall](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/deploy-tunnels/tunnel-with-firewall/), [updated 2026-10-12]). This disqualifies it at any site that allows only 443.
- Browser-rendered SSH works only for "self-hosted public applications", not private IPs ([browser rendering](https://developers.cloudflare.com/cloudflare-one/applications/non-http/browser-rendering/), [updated 2026-11-02]). That needs a domain hosted on Cloudflare.
- Access for Infrastructure issues 3-minute SSH certificates and logs SSH commands ([changelog](https://developers.cloudflare.com/changelog/post/2024-10-01-ssh-with-access-for-infrastructure/)). **UNVERIFIED** whether it is on the Free plan.
- Its strong point is clientless HTTPS access to UIs. Choose it if every site allows port 7844.

### Google IAP (in-repo plan)
See section 4.

### AWS Systems Manager, hybrid activations
- **The pricing model changed in 2026:**
  - The Advanced Instances tier was removed effective 2026-06-30. Session Manager on non-EC2 nodes no longer needs a paid tier ([hybrid docs](https://docs.aws.amazon.com/systems-manager/latest/userguide/systems-manager-hybrid-multicloud.html), [What's New](https://aws.amazon.com/about-aws/whats-new/2026/06/aws-systems-manager-multicloud-vm/)).
  - From 2026-09-30: $0.05 per Session Manager session and $0.002 per Run Command ([pricing](https://aws.amazon.com/systems-manager/pricing/)).
- Port-forwarding to a remote host (for LAN UIs) needs SSM Agent 3.1.1374.0 or later ([announcement](https://aws.amazon.com/about-aws/whats-new/2022/05/aws-systems-manager-support-port-forwarding-remote-hosts-using-session-manager/)).
- **The supported-OS list rules out most of the current fleet** ([supported OS](https://docs.aws.amazon.com/systems-manager/latest/userguide/operating-systems-and-machine-types.html)):
  - Ubuntu: 18.04 LTS and later only
  - CentOS: Stream 9 only
  - Oracle Linux: 8.x and 9.x are supported
- Upsides: sign-in through Broad's existing AWS IAM Identity Center, CloudTrail audit, and no static keys for the operator.
- It is a reasonable option *only* for modern hosts, or if "no new vendor" becomes a hard constraint.

### Teleport Community
- Since v16, the Community license allows company use only below 100 employees and $10M revenue ([Teleport blog](https://goteleport.com/blog/teleport-community-license/), [discussion #39158](https://github.com/gravitational/teleport/discussions/39158)).
- Broad almost certainly doesn't qualify; confirm with Broad legal if anyone wants to pursue it. Enterprise pricing isn't published. **Rejected.**

### Plain WireGuard hub, frp and rathole
- WireGuard is UDP only, so it fails at sites that allow only 443. It has no SSO, keys are managed by hand, and Ubuntu 15.10 and CentOS 7 need wireguard-go or an out-of-tree kernel module.
- frp and rathole are just a different transport for the same relay. They authenticate with shared tokens, have no SSO, and expose a port per service. **Both rejected.**

### Hardened autossh (stopgap, do now)
These steps fix the relay's worst problems while the migration runs. None of them needs a new vendor.

**Relay exposure**
- ~~Set `GatewayPorts no`.~~ Done 2026-11-04.
- ~~Narrow the security group from all TCP to 22.~~ Done 2026-11-04. Still to do: add 443 as a second sshd listener for sites that block 22.
- Neither change breaks `connect.sh`: it already connects to `localhost:<port>` *on the relay* through `ssh -W` (`connect.sh`, last lines). Both live nodes still reach the relay on port 22; check the others as they come back online.

**Operator keys**
- Replace the provision-time copy of GitHub keys (`management-node/manager-base.yml:62-66` and `field-node/node-users.yml:28-32`) with an `AuthorizedKeysCommand`. It fetches keys live for members of a GitHub team.

**Tunnel reliability**
- Assign each node a fixed port.
- Limit each tunnel key to its own listen port. `PermitListen` needs OpenSSH 7.8 or later on a rebuilt relay.
- Set `ClientAliveInterval` and `ClientAliveCountMax` so stale forwards are dropped quickly.

**Monitoring and credentials**
- Add a cron job that checks which tunnel ports are listening and alerts on any that are missing.
- Each field node currently holds an IAM key with **`AmazonRoute53FullAccess`** (`README.md:50`, written into `field-node/files/update_route53.py.j2`). That key can rewrite every hosted zone in the account. Narrow it to a single zone.

**Limits:** this still uses one relay, still has no SSO, and the team still owns the relay.

### Illumina instruments: what the vendor says
**Operating systems** ([Illumina KB 6353](https://knowledge.illumina.com/instrumentation/general/instrumentation-general-faq-list/000006353)):
- NextSeq 1000/2000: CentOS 7 on Control Software 1.7 and earlier; **Oracle Linux 9** on CS 2.0 and later. There is no Oracle Linux 8 step.
- MiSeq i100: Oracle Linux Server 9, kernel 5.14.
- Older MiSeqs: Windows 10 LTSC.
- Illumina Technical Support handles the move to CS 2.0, which upgrades from CentOS 7 to Oracle Linux 9 ([v2.0.0 release notes](https://support.illumina.com/content/dam/illumina-support/documents/downloads/software/Nextseq-1000-2000/200074638_00_NextSeq1k2k_Customer_Release_Notes_v2_0_0.pdf)). **UNVERIFIED** whether it reimages the disk and wipes customer-installed agents and cron jobs.

**Third-party software**
- An Illumina site-prep page states "Illumina supports only the software provided at installation". It warns that untested software can interfere with performance and security and lead to lost run data ([Illumina site-prep page](https://support-docs.illumina.com/IN/IAPS/Content/IN/SitePrep/ThirdPartySoftware_fNS.htm)). That URL now returns 404; the text comes from the search index.
- The NextSeq 1000/2000 Site Prep Guide (document 1000000109378) has a "Third-party Software" section. Only its table of contents could be retrieved; **the section text is UNVERIFIED.**
- Illumina publishes antivirus exclusion paths for the NextSeq 1000/2000 ([KB 2278](https://knowledge.illumina.com/instrumentation/general/instrumentation-general-reference_material-list/000002278)). So some customer software is tolerated, with conditions.

**MiSeq i100 shell access**
- Shell access needs an access code issued by Tech Support, **valid for 24 hours**. It is meant for installing third-party apps such as antivirus "on a strictly as-needed basis" ([KB 9210](https://knowledge.illumina.com/instrumentation/miseq-i100-series/instrumentation-miseq-i100-series-reference_material-list/000009210)). This was seen in search results; fetching the page directly returned "not found".
- By default the i100 blocks all inbound connections. Remote IRM access needs "Enable network ports 80 and 443 for remote access" ([KB 9334](https://knowledge.illumina.com/instrumentation/miseq-i100-series/instrumentation-miseq-i100-series-reference_material-list/000009334)).

**Conclusion:** use a **companion host** as the default pattern. It must always be used for the MiSeq i100 and the Windows MiSeqs. For the NextSeq it is preferred, even though a cron uploader already runs there. A network daemon that changes routes, DNS or the firewall is a much bigger change than a cron job.

## 4. Concerns about the IAP plan (`MODERN_SEQUENCER_GCP_PLAN.md`)

1. **It rebuilds the pattern that failed.** The team would again own:
   - a relay VM
   - a second sshd configuration
   - per-instrument tunnel accounts
   - a port registry
   - a connection helper
   - custom liveness monitoring

   For a team of 1–3 people, that ongoing care is the real cost. The current relay decayed for exactly this reason: 11 of 13 tunnels are dead and nobody was alerted.
2. **The tunnel is stacked on itself:** reverse SSH runs inside `gcloud start-iap-tunnel` (Python over WebSocket), which runs inside TLS.
   - Google: "IAP automatically disconnects sessions after one hour of inactivity". gcloud "Currently … attempts to reestablish" the tunnel ([IAP TCP](https://docs.cloud.google.com/iap/docs/using-tcp-forwarding)). That is behavior, not a guarantee.
   - Fixed reverse ports with `ExitOnForwardFailure` get stuck in a restart loop while an old relay-side session still holds the port.
   - A 72-hour test on a stable link won't show what multi-hour West African outages do. Test with packet loss and blackouts.
3. **Instrument footprint and credentials.**
   - gcloud needs Python 3.10–3.15. The Linux tarball bundles its own interpreter ([gcloud install](https://docs.cloud.google.com/sdk/docs/install-sdk)). That is a large, long-running Python process on a vendor appliance whose OS is about to change from CentOS 7 to Oracle Linux 9.
   - It needs a long-lived service-account key file on each instrument. Organizations created on or after 2024-05-03 block key creation by default through `iam.disableServiceAccountKeyCreation` ([secure by default](https://docs.cloud.google.com/resource-manager/docs/secure-by-default-organizations)). Check whether Broad's org enforces it. This also affects the uploader.
   - Using one identity for both the tunnel and the upload widens the damage if a key leaks.
4. **What it doesn't cover:**
   - The legacy relay, still on an end-of-life OS, and the 13 field laptops
   - Windows MiSeqs and router admin pages (only reachable with an extra `-R` per target)
   - The MiSeq i100, which needs a companion host anyway because of the 24-hour terminal codes

   The result would be two remote-access systems running side by side indefinitely.
5. **Operator experience:** two terminals, local port bookkeeping, and certificate-name workarounds for IRM. There's no device naming, inventory or online/offline view.
6. **Worth keeping from the plan:**
   - Dedicated VPC, no public ports, OS Login for humans
   - Per-instrument identities
   - The preflight checklist
   - **The native GCS uploader**, which doesn't depend on how operators connect

## 5. Phased migration (no flag day)

- **Phase 0: stabilize the legacy relay (weeks 0–2).**
  - ~~Snapshot the EBS volume.~~ Done 2026-11-04.
  - ~~Narrow the security group to TCP 22.~~ Done 2026-11-04. Tunnel ports are no longer publicly reachable.
  - ~~Allocate an Elastic IP and attach it to the relay.~~ Done 2026-11-04. The `manager` and apex A records now point to it.
  - ~~Regain admin access.~~ Done 2026-11-04. The relay is a Xen instance with no IAM profile, so there is no serial console and no SSM. In a ~2-minute maintenance window, the relay was stopped, its root volume edited from a rescue instance (current maintainer keys plus a lab-owned break-glass key added; former members locked), and the relay restarted. See `LEGACY_SYSTEM_FINDINGS.md` §4.
  - ~~Set `GatewayPorts no`.~~ Done 2026-11-04 in the same window. Both live tunnels reconnected on their own.
  - Apply the remaining hardened-autossh steps from section 3, one at a time, checking the 2 live tunnels after each.
  - Narrow the Route53 credential.
- **Phase 1: set up the tailnet (weeks 1–3).**
  - Get Broad IT sign-off covering IdP integration, SCIM and whether a `broadinstitute.org` tailnet already exists.
  - Apply for nonprofit pricing.
  - Commit the policy file to this repo:
    - tags: `tag:fieldnode`, `tag:subnet-router`, `tag:instrument`, and `tag:site-<cc>`
    - `group:remote-admins` reaches field nodes on port 22 through Tailscale SSH in check mode
    - the same group reaches each site's 4via6 range on ports 22, 80 and 443
    - nodes cannot reach each other
  - Pilot on the Boston node and on spare laptops running 15.10 and 20.04. Simulate UDP blocked, 20% packet loss, a power cut and a 6-hour outage.
- **Phase 2: run both paths on field nodes (weeks 3–8).**
  - Install Tailscale with an Ansible role (static binary on 15.10, apt from 16.04 up) and leave autossh running.
  - The 2 live nodes can be installed over the existing tunnel.
  - The 11 dark nodes need someone on site running a USB script. Give it a single-use, pre-tagged auth key that expires quickly.
  - Turn on the site subnet route. Check that the MiSeq SMB share, the router UI and any IRM are reachable.
  - Add a scheduled job that reads each device's last-seen time from the Tailscale API and alerts after 24 h offline.
- **Phase 3: modern instruments (after Illumina replies).**
  - Each site's companion host routes to the NextSeq and i100 IRM. On the i100, enable ports 80 and 443 for remote access.
  - Install directly on a NextSeq only with Illumina's approval, and then only in userspace mode.
  - Ship the uploader from the IAP plan separately.
- **Phase 4: retire the legacy path.** Once a node has worked through Tailscale for 30 days:
  - Remove autossh, the Route53 updater script and its AWS key, using Ansible over the tailnet.
  - Delete the TXT records and revoke the IAM user.
  - Snapshot the relay, then terminate it.
- **Ongoing:**
  - Quarterly review of membership in the Okta group
  - Client auto-update (**UNVERIFIED** for static-binary installs)
  - Replace EOL laptops over time

## 6. Open questions to verify

1. Does Broad already run a `broadinstitute.org` tailnet, or have a policy against Tailscale? Will Broad IT set up the Okta app and SCIM? If not, is a GitHub-org identity acceptable for the interim?
2. How large is Tailscale's nonprofit or education discount? Do 50 tagged resources come with Standard? Is the audit trail on Standard (configuration audit logs, no flow logs) enough for Broad security?
3. At each site: is UDP blocked, is 7844 open, and is there a TLS-intercepting proxy? Run `tailscale netcheck` from a live node to measure DERP latency.
4. Does a static Tailscale build run reliably on Ubuntu 15.10 (kernel 4.2) as both an SSH server and a subnet router?
5. Illumina:
   - A written position on a VPN agent on NextSeq 1000/2000 (CS 1.7 and CS 2.0) and on the MiSeq i100.
   - Does the CS 2.0 upgrade reimage the disk?
   - Can the NextSeq accept LAN SSH from a companion host?
   - Which CS version is each NextSeq running now? (The Sabeti lab NextSeq, VH01619, was on CS 1.7.2 and CentOS 7.9 as of 2026-11-04.)
6. What address range does each site LAN use? This sets the 4via6 site IDs. Can the routers hand out fixed DHCP addresses to the instruments?
7. Does Broad's GCP org enforce `iam.disableServiceAccountKeyCreation`? This matters for the uploader whichever transport is chosen.
8. Does inbound Tailscale SSH work in userspace-networking mode? The docs don't say.
9. Break-glass access: a second tailnet owner, plus local console credentials held at each site.
