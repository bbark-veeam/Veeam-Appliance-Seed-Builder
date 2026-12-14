# What's New: Veeam Appliance Seed Builder

Current version: see `VERSION`. Newest changes first.

## Repository rename (v1.0.1)
- **Why this release: the GitHub repository was renamed.** It is now
  `bbark-veeam/Veeam-Appliance-Seed-Builder` (was `Appliance-Seed-Builder`). A release's
  provenance attestation records the repository name it was signed under, so v1.0.0 only
  verifies against the old name. v1.0.1 is the same kit signed under the new name, so the
  verify command in the README works as written:
  ```powershell
  gh attestation verify .\Veeam-Appliance-Seed-Builder-1.0.1.zip --repo bbark-veeam/Veeam-Appliance-Seed-Builder
  ```
  To verify v1.0.0, use `--repo bbark-veeam/Appliance-Seed-Builder`.
- **No functional changes.** Seeds, the GUI and the module behave exactly as in v1.0.0; only
  the version number changes.

## First release (v1.0.0)
- **Unattended deployment of Veeam 13.2+ appliances from the stock ISO.** The Seed Builder
  makes one seed ISO per appliance; boot the stock VIA or VSA ISO with the seed in a second CD
  drive and the appliance installs and configures itself.
- **Appliances:** Veeam Infrastructure Appliance Proxy, Proxy with iSCSI (storage proxy) and
  Hardened Repository, with separate OS and data disks or a single disk; Veeam Software
  Appliance Backup & Replication server and Enterprise Manager.
- **Per-appliance identity:** hostname, static IPv4 address, gateway and DNS servers, matched to
  the VM by MAC address. A recommended MAC is worked out from each IP (in the range ESXi accepts
  as a manual MAC), or you supply each VM's MAC. Duplicates are refused, also against a list of
  MACs already in use.
- **Accounts:** `veeamadmin` and `veeamso` passwords are checked against the appliance policy
  and stored only as salted sha512-crypt hashes; permanent or temporary passwords; MFA keys and
  the recovery token shared per run in `secrets.json`, reusable for later batches.
- **The Seed Builder window:** save and load settings (never passwords), an appliance list you
  can type, import or export as CSV, or paste from Excel, **Validate** with per-row reasons and
  the MAC to set on each VM, and a background build with progress.
- **Each run** writes a report with the next steps, a host list, DNS A records and a script to
  create them, and an optional DNS pre-check.
- **PowerShell module** (`Appliance.Seed`) for scripted runs.
