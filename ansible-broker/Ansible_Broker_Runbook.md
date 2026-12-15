# Ansible broker for GitLab and individual TACACS accounts

**Installation and operations runbook · RHEL 9 · Revision 1 · 15 December 2026**

**Scope** · Two existing GitLab shell runners on an Ansible controller. First run `show version` on one approved lab switch. After acceptance, build a separate instance for one approved production switch. No GitLab server SSH, GitLab host configuration edits, AAP, AWX or Ansible Vault are needed for this design.

**Readiness** · This is a reference implementation for a controlled pilot. Nine offline tests passed with simulated services and a substitute playbook. The RHEL installation, package availability, live GitLab claims, certificates, SSH transport, TACACS and switch execution still require verification at your site. A successful earlier VTP lab exercise does not validate this release. This version has no bulk inventory or configuration change feature.

## How to use this document

1. Read the overview and the stop conditions. Run the read-only checks in section 1 first.
2. Use either the ZIP or the source reconstruction command in section 3. The complete source is in Appendix A. The scripts in the appendix are the actual files used by the commands.
3. Run sections 2–10 for lab. Perform section 11 separately after the lab acceptance record is signed off. Section 12 covers operation, recovery and rollback.
4. Copy one block at a time. Bash blocks run on the **Ansible controller** unless labeled otherwise. Use your normal sudo-capable account outside all virtual environments. Windows blocks use PowerShell. Keep site-specific values off public GitHub.
5. A script stops on its first failed check. For individual terminal commands, stop manually at the first unexpected result. Resolve it before continuing. Never paste an entire guide into a shell.

**Suggested prompt when handing this file to another AI**

> Walk me through this exact revision one step at a time. Start with section 1, identify the machine and user for each command, explain the expected output, and wait for my redacted result. Keep GitLab administration in the web UI. Use the attached source or reconstruct it and check its hashes. Do not invent missing site values or request any secret, private key, token, configuration dump or unredacted job log. Preserve certificate and SSH verification, account boundaries, branch protection and the lab-first approval gates. Stop on errors. Ask me to confirm the approved production change before section 11.

## What the broker does

The broker is a small HTTPS application running as a Linux service on the Ansible server. GitLab schedules the job. The engineer opens the job link, signs in through GitLab and sees which switch and TACACS account will be used. The engineer enters their own TACACS password on the approved broker page. The broker launches a fixed, administrator-installed playbook, waits for the result, and returns a short version string or a generic failure to the job.

```mermaid
sequenceDiagram
    participant E as Engineer
    participant G as GitLab
    participant R as Selected runner
    participant B as Broker and Ansible
    participant S as Switch
    E->>G: Start manual job
    G->>R: Issue signed job ID token
    R->>B: Request one run over HTTPS
    B->>G: Check GitLab signing keys
    B-->>R: Return short-lived run link
    R-->>E: Show link in job log
    E->>B: Open approved URL
    B-->>E: Redirect browser to GitLab
    E->>G: Sign in and authorize
    G-->>E: Redirect with authorization code
    E->>B: Return to registered callback
    B->>G: Verify identity and revoke access token
    E->>B: Submit personal TACACS password over TLS
    B->>S: SSH and run show version
    S-->>B: Return device output
    R->>B: Poll for result
    B-->>R: Return status and version only
    R-->>G: Finish job
```

The switch uses its existing AAA configuration to check the engineer with the TACACS infrastructure. Have the AAA team verify accounting and local fallback behavior. A successful SSH connection alone does not establish that TACACS handled the login.

### Where the sensitive data lives

| Item | Location and lifetime | Who needs access |
|---|---|---|
| Personal TACACS password | Entered in the browser for this run. Present in the HTTPS request, broker memory, child process environment and Ansible/SSH processing. No intentional password database, GitLab variable, command argument or password file. | Engineer, broker and its child processes. Privileged host admins can inspect process data. |
| Identity mapping | Numeric GitLab user ID to one unique TACACS username in `/etc/network-broker/STAGE/settings.json`. Two engineers get two separate entries and separate runs. | Root and that stage's service account. |
| OAuth application secret | Long-lived secret in the same local settings file, mode `0640`, root and stage group. Retain a recovery copy only in an approved secret manager. | Broker and authorized admins. |
| OAuth and session data | Short-lived browser cookies, in-memory state and a temporary access token. The broker requests revocation after fetching the GitLab profile. | Engineer's browser, broker and GitLab. |
| CI ID token | GitLab issues it per job. Runner passes it to the broker over HTTPS. Never echo or decode it into logs. | Job and broker. |
| TLS private key | `/etc/network-broker/STAGE/tls.key` on the controller. Only the public CSR goes to the certificate team. | Root and stage group. |
| Job evidence | GitLab stores a run link, status and filtered version. The service journal records stage, job ID, user ID, commit and outcome. Replay DB stores job IDs and expiry in `/var/lib/network-broker-STAGE/used.sqlite`. Expired rows are pruned on later requests. | Authorized GitLab users and platform operators. |

**Important exposure limits.** Python cannot guarantee immediate memory erasure. Ansible may use temporary files, persistent SSH processes and local sockets. Root, compromised same-user processes, swap, crash capture, terminal recording and monitoring tools can expose data. Review these controls with security. Disable body capture, verbose CI tracing and password-saving on the broker. Test using a low-privilege lab identity first. Do not enter passwords on a certificate warning page or a hostname copied from an unverified log.

### Design decisions and access

| Control | Lab | Production |
|---|---|---|
| Git branch | protected `dev` | protected `main` |
| Existing runner tag and Linux job user | `ansible-lab` / `ci-lab` | `ansible-prod` / `ci-prod` |
| Separate broker user and instance | `broker-lab` / `network-broker@lab` | `broker-prod` / `network-broker@prod` |
| GitLab environment | `broker-lab` | `broker-production`, protection required |
| Browser and runner HTTPS | `broker-lab.example.invalid:8443` | `broker-production.example.invalid:9443` |
| Account directory | `/var/home/network-ci/broker/lab` | `/var/home/network-ci/broker/prod` |
| Configuration | `/etc/network-broker/lab` | `/etc/network-broker/prod` |
| Action | One authorized lab switch | One different, authorized production switch |

Use the real runner **IDs** in configuration. Tags select a runner. The broker separately checks the signed runner ID, project IDs, source, exact branch, protection flags, environment, user and token lifetime. Browser identity must equal the ID in the signed job token. The GitLab commit identifies the requesting workflow. The executed playbook is installed locally under root control. A Git commit cannot replace it through this API.

**Trust boundary.** Both shell runners and both services share one kernel. The system accounts reduce accidental access. A compromised privileged job or host can still compromise credentials. A protected runner may accept jobs from multiple protected branches. Tags alone cannot restrict it to `main`. Require reviewed CI changes, trusted projects and no runner sudo or privileged groups. If lab contributors are outside the production trust boundary, split hosts and restrict the production runner to a separately controlled project before production. Confirm whether sharing a host is permitted.

| Needed from | What to request |
|---|---|
| RHEL platform team | Sudo on the controller, approved package source, writable installation by admins under `/var/home/network-ci`, policy for SELinux, logs, ACLs, local service accounts and network access. |
| GitLab project and group owners | Numeric project/runner IDs, protected branches, protected production environment, reviewed CI changes and two confidential OAuth applications. A group Owner can register the apps or provide the approved registration. |
| DNS, PKI and network teams | Two distinct DNS names pointing to the controller interface, certificates valid for each name, trusted issuer chain, narrow inbound access and routes below. |
| Network and AAA owners | Two verified management IPs, SSH SHA256 fingerprints obtained independently, individual accounts authorized for read-only commands, and a change window. Confirm any automatic terminal setup commands required by network_cli. |

The two DNS names matter because browsers scope cookies by host, without separating ports. The sample expects a direct HTTPS GitLab origin with no URL subpath and a direct broker listener. Subpath deployments, TLS interception, reverse proxies, interactive MFA at the SSH password prompt and enable-password workflows need separate integration work.

| Initiator | Destination | Purpose |
|---|---|---|
| Engineer browser | GitLab HTTPS and selected broker TCP 8443 or 9443 | OAuth, approval and form submission |
| Matching runner | Selected broker FQDN on the controller | Create and poll a run |
| Broker | GitLab HTTPS, usually TCP 443 | Signing keys, token exchange, user identity and revocation |
| Broker | One approved device TCP 22 per stage | Ansible SSH |
| Switch | Existing AAA infrastructure | Existing authentication, authorization and accounting |

GitLab redirects the **browser** to the broker. The GitLab host does not need an inbound SSH session from you or a direct callback connection to the broker. The controller needs approved connectivity to GitLab. The sample has no authenticated proxy integration.

## 1. Check the existing server without changing it

Run on the RHEL Ansible server. Use a fresh login shell. Stop before the optional installation subsection on your first pass. Confirm the controller is the intended host in your change ticket.

```bash
hostname -f
cat /etc/redhat-release
uname -m
id
sudo -v
timedatectl show -p NTPSynchronized
getenforce
findmnt -T /var/home/network-ci -o TARGET,FSTYPE,OPTIONS
sudo namei -l /var/home/network-ci
sudo getfacl -p /var/home /var/home/network-ci
sudo ss -ltn 'sport = :8443 or sport = :9443'
getent passwd ci-lab ci-prod
sudo systemctl is-active gitlab-runner-lab gitlab-runner-prod
sudo systemctl is-enabled gitlab-runner-lab gitlab-runner-prod
sudo -H -u ci-lab /usr/bin/id
sudo -H -u ci-prod /usr/bin/id
sudo -l -U ci-lab
sudo -l -U ci-prod
```

Expect synchronized time, both runner services active, the two job users present, no existing listeners on the proposed ports and no unauthorized sudo or privileged group membership. If actual unit names differ, find them with `systemctl list-unit-files 'gitlab-runner*'`. Confirm the job users in the previous GitLab check jobs. Do not print runner registration files or tokens. If storage is `noexec`, a network mount with incompatible ACLs, user-writable or not root-managed, stop for a platform-approved location and revise all paths consistently.

```bash
/usr/bin/python3.9 --version
/usr/bin/python3.12 --version
/usr/bin/python3.9 -m pip --version
/usr/bin/python3.12 -m pip --version
head -n 1 /usr/bin/ansible-playbook
/usr/bin/ansible-playbook --version
/usr/bin/python3.9 -c 'import ansible; print(ansible.__version__, ansible.__file__)'
sudo -H /usr/bin/ansible-galaxy collection list -p /usr/share/ansible/collections
sudo -H -u ci-lab /usr/bin/ansible-doc -s cisco.ios.ios_command
sudo -H -u ci-prod /usr/bin/ansible-doc -s cisco.ios.ios_command
rpm -q acl openssl openssh-clients ca-certificates policycoreutils
```

This build assumes x86_64 RHEL 9, system Ansible Core 2.14.18 running under Python 3.9 and an independent Python 3.12 web environment. Confirm the Ansible executable honors `PYTHONPATH`. A shebang with `-I` or `-E` ignores it. Check for `cisco.ios 8.0.0`, `ansible.netcommon 6.1.0` and `ansible.utils 4.1.0`. The sample Cisco archive declares a minimum of ansible.netcommon 6.1.0. If you previously installed 6.0.0, resolve this with the package owner before using this set. Do not replace working runner environments. Core 2.14 has reached upstream end of life. Confirm the exact vendor build's patch coverage or obtain an approved risk decision before production. The Runner FIPS package alone cannot certify this application or its crypto libraries.

**Optional, only for missing dependencies.** Use your approved RHEL repositories. Review the transaction before accepting it. If packages are unavailable, the platform team must supply compatible RPMs. Python 3.12 is available in applicable RHEL 9 releases starting at 9.4.

```bash
sudo dnf install python3.12 python3.12-pip python3-pip acl openssl openssh-clients ca-certificates policycoreutils
```

Only if collections are missing, have the administrator review signed or checksum-verified archives from the approved source, then install the missing ones in dependency order. `--no-deps` avoids contacting Galaxy. Never force over an existing collection. A shared collection change can affect both existing runners.

```bash
cd "$HOME"
sudo -H /usr/bin/ansible-galaxy collection install ./ansible-utils-4.1.0.tar.gz -p /usr/share/ansible/collections --no-deps
sudo -H /usr/bin/ansible-galaxy collection install ./ansible-netcommon-6.1.0.tar.gz -p /usr/share/ansible/collections --no-deps
sudo -H /usr/bin/ansible-galaxy collection install ./cisco-ios-8.0.0.tar.gz -p /usr/share/ansible/collections --no-deps
```

## 2. Confirm the GitLab and network prerequisites

Use real internal values only in the authorized terminal. Replace all `example.invalid` examples. The GitLab origin must match its advertised issuer exactly. Use no trailing slash. These calls need no user token.

```bash
read -r -p 'GitLab origin including https and no final slash: ' GITLAB
read -r -p 'Lab broker FQDN without https or port: ' FQDN
getent ahostsv4 "$FQDN"
ip -brief address
curl -fsS --max-time 10 "$GITLAB/.well-known/openid-configuration" | /usr/bin/python3.9 -c 'import json,sys; d=json.load(sys.stdin); print(d["issuer"],d["jwks_uri"]); assert d["issuer"]==sys.argv[1] and d["jwks_uri"]==sys.argv[1]+"/oauth/discovery/keys"' "$GITLAB"
curl -fsS --max-time 10 "$GITLAB/oauth/discovery/keys" | /usr/bin/python3.9 -c 'import json,sys; assert any(k.get("kty")=="RSA" and k.get("kid") for k in json.load(sys.stdin)["keys"]); print("RSA key found")'
```

Stop on a DNS mismatch, unexpected issuer, redirect, missing key, TLS warning or timeout. Use the company-approved CA bundle on the controller and workstation. If the platform team authorizes installing a corporate root CA from a verified source, compare the SHA256 fingerprint with the PKI team before running the two installation commands. This affects the whole controller.

```bash
openssl x509 -in "$HOME/approved-company-root.pem" -noout -subject -issuer -fingerprint -sha256
```

```bash
sudo install -m 0644 -o root -g root "$HOME/approved-company-root.pem" /etc/pki/ca-trust/source/anchors/network-broker-approved-root.crt
sudo update-ca-trust extract
```

In the **GitLab web UI**, complete these controls with the responsible owners.

1. Project overview → actions menu → copy project ID. Under **Settings → CI/CD → Runners**, record the numeric ID beside each runner and its exact tag. Confirm online, assigned to the right project, protected, locked to approved projects and untagged jobs off. Leave existing registration alone.
2. Under **Settings → Repository → Branch rules**, review all overlapping rules. Protect `dev` and `main`, disable direct pushes and force pushes, require reviewed merges. Review changes to CI, includes, scripts and approvals. Preserve `feature/* → dev → main`. Restrict who can set pipeline variables, and review inherited variables, runner hooks and global CI defaults for secret exposure.
3. Review **Settings → CI/CD → Variables** at project and group level. No existing TACACS variable should match either new environment, including wildcard scopes. If necessary, narrow legacy variables to their legacy environments through a reviewed change. Never enter a password as a manual job input. Do not delete credentials still required for a separate workflow.
4. In the owning **group → Settings → Applications**, have the authorized group Owner create a confidential lab OAuth application. Use one exact redirect URI, `https://broker-lab.example.invalid:8443/oauth/callback` with the real hostname. Select only `read_user`. Store the application ID and secret directly in the approved secret manager. Use a separate registration for production in section 11. If group registration is unavailable, request an approved registration from GitLab administrators. Project access alone may be insufficient.
5. Each engineer confirms their numeric GitLab user ID from their profile or by viewing `/api/v4/user` in their own authenticated browser on the GitLab host. Record only the numeric ID and approved TACACS username privately. Confirm a second engineer gets a separate mapping. Keep full API responses private.


## 3. Prepare the offline bundle

**On an approved connected RHEL packaging machine** matching the target architecture and Python versions, use a fresh directory. If you only have Windows, give this section to the package team. A normal Windows pip download can fetch incompatible wheels. The kit contains source only. Review it and record the approved source digest in your change system. Embedded hashes check copying errors, not authorship.

```bash
umask 077
mkdir "$HOME/broker-build"
cd "$HOME/broker-build"
```

**Option A** · With the approved ZIP in your home directory, extract it and skip option B.

```bash
python3.12 -m zipfile -e "$HOME/Ansible_Broker_Kit.zip" .
```

**Option B** · If you have only this Markdown file, download its raw source as `Ansible_Broker_Runbook.md` in your home directory. This command reconstructs the complete kit from Appendix A without executing it.

```bash
python3.12 - "$HOME/Ansible_Broker_Runbook.md" <<'PY'
from pathlib import Path
import hashlib, re, sys
doc = Path(sys.argv[1]).read_text(encoding="utf-8")
expected = ['ansible/ansible.cfg', 'ansible/show_version.yml', 'broker.py', 'ci/lab.yml', 'ci/prod.yml', 'ci/request.py', 'configure.py', 'install.sh', 'instance.sh', 'network-broker@.service', 'requirements.txt', 'test_broker.py', 'trust.sh']
items = re.findall(r'^<!-- file ([a-zA-Z0-9_@./-]+) ([0-9a-f]{64}) -->\n\x60{3}\w*\n(.*?)^\x60{3}$', doc, re.M | re.S)
if sorted(item[0] for item in items) != expected:
    sys.exit("Incomplete or unexpected source files")
for name, digest, body in items:
    if hashlib.sha256(body.encode()).hexdigest() != digest:
        sys.exit("Source changed: " + name)
root = Path("broker-kit")
root.mkdir()
for name, digest, body in items:
    path = root / name
    path.parent.mkdir(exist_ok=True, parents=True)
    path.write_bytes(body.encode())
print("Verified and extracted", len(items), "files")
PY
```

**Both options** · Use your organization's approved pip index. For Posit Package Manager, copy the Python repository's simple index URL from its Setup page. Keep credentials out of URLs and shell history. The web pins reflect the test environment. Ask the package owner to resolve and retest missing or superseded versions. Use a clean build directory when changing pins to avoid bundling stale wheels. The separate Python 3.9 transport wheel requires an actual RHEL import and lab connection check.

```bash
cd "$HOME/broker-build"
ls -l broker-kit
read -r -p 'Approved HTTPS Python index URL: ' INDEX
mkdir -p wheels/web wheels/ssh
python3.12 -m pip download --only-binary=:all: --index-url "$INDEX" \
  --cert /etc/pki/tls/certs/ca-bundle.crt --dest wheels/web -r broker-kit/requirements.txt
python3.9 -m pip download --only-binary=:all: --index-url "$INDEX" \
  --cert /etc/pki/tls/certs/ca-bundle.crt --dest wheels/ssh ansible-pylibssh==1.2.1
ls -1 wheels/web wheels/ssh
```

Stop on a proxy prompt, certificate or dependency failure. Verify package provenance and scan the wheels before installing. Test resolution offline and create an archive that excludes the test virtual environment.

```bash
cd "$HOME/broker-build"
python3.12 -m venv test-env
test-env/bin/python -m pip install --no-index --find-links wheels/web -r broker-kit/requirements.txt
test-env/bin/python -m pip check
(cd broker-kit && ../test-env/bin/python -B -m unittest -v)
find broker-kit wheels -type f -print0 | LC_ALL=C sort -z | xargs -0 sha256sum > SHA256SUMS
sha256sum -c SHA256SUMS
tar -czf network-broker-offline.tar.gz broker-kit wheels SHA256SUMS
sha256sum network-broker-offline.tar.gz
```

Expect nine tests and `OK`. A test-client deprecation warning can appear. Record the **outer archive SHA256** separately through an approved channel. Use one transfer method. Your home directory is temporary staging.

```bash
read -r -p 'Controller login as user@host: ' DEST
scp network-broker-offline.tar.gz "$DEST:~/"
```

Windows PowerShell alternative after receiving the archive in Downloads.

```powershell
Set-Location "$HOME\Downloads"
Get-FileHash .\network-broker-offline.tar.gz -Algorithm SHA256
$Destination = Read-Host 'Controller login as user@host'
scp .\network-broker-offline.tar.gz "$($Destination):~/"
```

## 4. Install common files once

Back on the **Ansible controller**, verify this is a new install. Continue only when the message appears. Leave previous installations untouched.

```bash
sudo test ! -e /root/network-broker-build && echo 'New build path is available'
```

```bash
S=/root/network-broker-build
sudo install -d -m 0700 -o root -g root "$S"
sudo install -m 0600 -o root -g root "$HOME/network-broker-offline.tar.gz" "$S/bundle.tar.gz"
sudo sha256sum "$S/bundle.tar.gz"
```

**Compare the digest with the approved one before extracting.** The root-owned copy prevents later changes by the uploading account.

```bash
sudo tar --no-same-owner --no-same-permissions -xzf /root/network-broker-build/bundle.tar.gz -C /root/network-broker-build
sudo /usr/bin/bash -c 'cd /root/network-broker-build && sha256sum -c SHA256SUMS'
sudo less /root/network-broker-build/broker-kit/install.sh
```

Every checksum must say `OK`. Press `q` to exit less. Review all privileged scripts in Appendix A. Then install.

```bash
sudo -H /usr/bin/bash /root/network-broker-build/broker-kit/install.sh
sudo systemd-analyze verify /etc/systemd/system/network-broker@.service
sudo ls -ld /var/home/network-ci/broker/{app,venv,transport}
```

The installer creates a Python 3.12 web venv and puts the Python 3.9 SSH library in the separate `transport` directory. Only the Ansible child receives this path. The template goes in `/etc/systemd/system`. The installer reloads the unit list and leaves both broker instances stopped. Existing runner virtual environments remain unchanged. If a partial installation fails, inspect it before retrying. The installer refuses to overwrite existing directories.

## 5. Create only the lab instance

Set the following variables again if you reconnect. Sections 5–9 reuse them. Confirm the printed stage before any change.

```bash
STAGE=lab
PORT=8443
RUNNER=ci-lab
KIT=/root/network-broker-build/broker-kit
BASE=/var/home/network-ci/broker
D=/etc/network-broker/$STAGE
read -r -p 'Lab broker DNS name only: ' FQDN
read -r -p 'GitLab HTTPS origin without final slash: ' GITLAB
printf 'Preparing %s on https://%s:%s\n' "$STAGE" "$FQDN" "$PORT"
```

### Create the service account and inspect permissions

The helper creates a no-login system user, root-owned folders and a saved ACL snapshot. Run `prepare` once per stage.

```bash
sudo /usr/bin/bash "$KIT/instance.sh" "$STAGE" prepare
id "broker-$STAGE"
sudo namei -l /usr/share/ansible/collections/ansible_collections/cisco/ios
sudo less "/root/network-broker-build/$STAGE.acl"
sudo find /usr/share/ansible/collections/ansible_collections/{cisco/ios,ansible/netcommon,ansible/utils} \( ! -user root -o -perm /022 \) -print
```

Review writable or non-root-owned paths, symlinks and ancestors. The broker must load administrator-controlled code. Check for masked ACL entries. `setfacl` can recalculate the mask and make existing permissions effective. Obtain platform approval or arrange an equivalent read-only install. If already accessible, skip `grant` and validate in section 7.

```bash
sudo /usr/bin/bash "$KIT/instance.sh" "$STAGE" grant
sudo getfacl -p /usr/share/ansible/collections/ansible_collections/cisco/ios
sudo -H -u "broker-$STAGE" test -x "$BASE/venv/bin/python" && echo 'Broker can run Python'
```

The grant adds required directory traversal and read access to the three collection trees. Avoid recursive permission changes to unrelated directories.

### Configure OAuth and engineer mappings

Use a private terminal approved for secret entry. If sudo or terminal recording captures hidden input, arrange secure provisioning with your secret-management team. The following command prompts interactively.

```bash
sudo /usr/bin/python3.12 -I "$BASE/configure.py" "$STAGE"
```

| Prompt | Supply |
|---|---|
| GitLab HTTPS origin | Exact issuer from section 2. |
| Broker DNS name | Stage-specific lowercase hostname, without port or path. |
| Local controller IPv4 | Actual controller interface address for that DNS name. |
| Verified switch IPv4 | Exactly one authorized management IP. |
| Project and runner IDs | Numeric GitLab IDs. Never enter the runner registration token. |
| Numeric user ID and TACACS username | The engineer's own account pair. Answer `y` to add each additional engineer. |
| Application ID and secret | From the matching OAuth application. The secret prompt is hidden and repeated. |
| Confirmation | Review callback, stage, runner and switch. Type `lab` on this pass. |

```bash
sudo stat -c '%a %U %G %n' "$D/settings.json" "$D/hosts.yml" "$D/listen.env"
sudo -H -u "broker-$STAGE" "$BASE/venv/bin/python" -I -c 'import ssl,httpx,sys; r=httpx.get(sys.argv[1]+"/oauth/discovery/keys",verify=ssl.create_default_context(),trust_env=False,timeout=8); r.raise_for_status(); assert r.json().get("keys"); print("GitLab signing keys reachable")' "$GITLAB"
```

Expect three files with `640 root broker-lab` and a successful GitLab call. Never dump `settings.json`. The helper replaces the complete mapping when rerun.

## 6. Establish TLS and switch identity

Generate the private RSA key and certificate signing request locally. Submit only the public CSR to PKI. It requests a 3072-bit key and explicit DNS SAN. Follow the company's server certificate template.

```bash
sudo /usr/bin/bash "$KIT/trust.sh" "$STAGE" csr
sudo cat "$D/tls.csr" > "$HOME/broker-$STAGE.csr"
openssl req -in "$HOME/broker-$STAGE.csr" -noout -subject -verify
```

Save the returned PEM server certificate and intermediate bundle in your controller home as `broker-lab-leaf.pem` and `broker-lab-issuers.pem`. Order intermediates nearest issuer first, excluding the root. For a leaf signed directly by a trusted root, substitute `/dev/null` for the issuers file. The helper verifies SAN, chain, validity and key match.

```bash
sudo /usr/bin/bash "$KIT/trust.sh" "$STAGE" cert \
  "$HOME/broker-$STAGE-leaf.pem" "$HOME/broker-$STAGE-issuers.pem"
sudo openssl x509 -in "$D/fullchain.pem" -noout -subject -issuer -dates -ext subjectAltName
```

Obtain the switch SSH SHA256 host key fingerprint from a trusted console or independently managed inventory. Confirm authorization before this handshake. The helper contacts only the configured switch and installs just the matching key. No TACACS password is sent. Never rely on a fingerprint learned only from the same connection.

```bash
sudo /usr/bin/bash "$KIT/trust.sh" "$STAGE" ssh
sudo -H -u "broker-$STAGE" ssh-keygen -lf "$BASE/$STAGE/.ssh/known_hosts" -E sha256
```

If libssh negotiates a different key type or the key changes, stop and independently verify that key. Keep automatic acceptance off and retain the organization's crypto policy.

## 7. Check the instance before starting it

```bash
sudo /usr/bin/bash "$KIT/instance.sh" "$STAGE" verify
```

Look for the real Core version, a `pylibsshext.session` import, three found plugins, nine offline tests marked `OK`, a passing syntax check and exactly one expected host. The helper checks that both runner users cannot read this instance's key and settings. No switch playbook is executed. Stop on missing inventory, wrong host, missing dependencies, unexpected access or any failure.


## 8. Start the broker with scoped access

Before opening a listener, review the controller interface, active zone and upstream firewall with the network owner. Confirm the port is not already exposed broadly. If centrally managed, request the narrow rule from that team and skip all `firewall-cmd` changes. Never disable SELinux or the firewall to test.

```bash
sudo firewall-cmd --get-active-zones
read -r -p 'Reviewed firewalld zone: ' ZONE
sudo firewall-cmd --zone="$ZONE" --list-all
sudo firewall-cmd --permanent --zone="$ZONE" --list-all
```

For an approved local change, use the authorized workstation source CIDR, ideally a pilot `/32`. Record the exact rule and zone for rollback. Never use a catch-all range. The local runner usually reaches the service on the same host. Approve additional sources separately.

```bash
read -r -p 'Approved engineer IPv4 source CIDR: ' SRC
RULE="rule family=\"ipv4\" source address=\"$SRC\" port port=\"$PORT\" protocol=\"tcp\" accept"
printf '%s\n' "$RULE"
sudo firewall-cmd --zone="$ZONE" --query-rich-rule="$RULE"
sudo firewall-cmd --permanent --zone="$ZONE" --query-rich-rule="$RULE"
```

Two `no` responses are expected for a new rule. Leave preexisting rules under their owner's control. Add the new runtime rule only if needed.

```bash
sudo firewall-cmd --zone="$ZONE" --add-rich-rule="$RULE"
```

Start the specific instance. The controller, Windows browser and runner must all trust its certificate.

```bash
sudo systemctl start "network-broker@$STAGE.service"
sudo systemctl is-active "network-broker@$STAGE.service"
sudo ss -ltn "sport = :$PORT"
URL="https://$FQDN:$PORT"
sudo -H -u "$RUNNER" curl -fsS --max-time 8 "$URL/healthz"
sudo -H -u "$RUNNER" /usr/bin/python3 -I -c 'import urllib.request,sys; c=urllib.request.build_opener(urllib.request.ProxyHandler({})); print(c.open(sys.argv[1]+"/healthz",timeout=8).read().decode())' "$URL"
curl -sS --max-time 8 -o /dev/null -w 'HTTP %{http_code}\n' -X POST "$URL/api/runs"
```

Expect `active`, the configured address, the correct stage in both health responses and `HTTP 401` for an unauthenticated request. A `404` at `/` is expected. The password form exists only on a job-specific URL.

**Windows PowerShell** on the authorized workstation. Set `9443` for the production pass.

```powershell
$Broker = Read-Host 'Broker DNS name only'
$Port = 8443
Test-NetConnection $Broker -Port $Port
curl.exe --fail --show-error --max-time 8 "https://$($Broker):$Port/healthz"
```

Verify health in the actual browser. Confirm the network team has verified unauthorized sources are blocked. Resolve warnings through PKI before continuing. If you added a new rule, make it permanent after validation.

```bash
sudo firewall-cmd --permanent --zone="$ZONE" --add-rich-rule="$RULE"
sudo firewall-cmd --permanent --zone="$ZONE" --query-rich-rule="$RULE"
```

```bash
sudo systemctl enable "network-broker@$STAGE.service"
sudo systemctl is-enabled "network-broker@$STAGE.service"
```

## 9. Add the job in the private work GitLab project

Only the reviewed client `ci/request.py` and CI job definition belong in the automation project. Keep the privileged server scripts, real configuration, PKI material and offline package separate. Use the actual tags from your successful runner checks. This example checks the Linux account at runtime.

**GitLab web UI path** · Create `feature/broker-lab` from `dev`. Add `ci/request.py` from Appendix A with its exact indentation. Edit the root `.gitlab-ci.yml` on that same feature branch and append `ci/lab.yml` as a top-level job. Replace both example hostnames with the identical approved lab name. Do not include the Markdown fences or add a second `stages` key. Use the following decisions for both web and local edits.

- If the project defines `stages` without `test`, change the snippet's `stage: test` to a valid existing validation stage such as `stage: validate`. Otherwise use `test`. Check that existing earlier manual jobs do not block it.
- Each broker job is manual and blocking. Its `environment: action: start` creates a deployment record for environment access control, even though the switch command is read-only. Confirm this fits your deployment history policy. Do not change the action without revising the signed-claim checks.
- Check inherited `default`, `before_script`, `after_script`, cache, artifacts, includes, group variables and pipeline execution policies. The client needs no old TACACS variables, privileged hooks or third-party utilities. Avoid debug trace, shell tracing and environment dumps. Keep job logs access-controlled.
- Existing `workflow: rules` must allow protected branch push or web pipelines. This job intentionally does not appear in feature or merge request pipelines. Keep at least one ordinary validation job for the feature → dev merge. CI Lint should validate the **merged** configuration, including all includes.

**Optional Windows PowerShell workflow** · Use this instead of the GUI edits. Start inside a clean local clone of the **work project**. Extract the approved ZIP into a fresh directory. Verify the origin privately. Stop on existing local edits, unexpected remote or any command error.

```powershell
git status --short --branch
git remote get-url origin
Expand-Archive -LiteralPath "$HOME\Downloads\Ansible_Broker_Kit.zip" -DestinationPath "$HOME\broker-package"
$Kit = "$HOME\broker-package\broker-kit"
git fetch origin
git switch -c feature/broker-lab origin/dev
New-Item -ItemType Directory -Force -Path ci | Out-Null
if (Test-Path ci\request.py) { throw "Review existing CI client before replacing" }
Copy-Item "$Kit\ci\request.py" ci\request.py
Get-Content .gitlab-ci.yml
```

Choose an existing stage. Append using UTF-8 without a byte order mark. Review changes before committing.

```powershell
$DnsName = Read-Host 'Approved lab broker DNS name only'
$JobStage = Read-Host 'Existing stage name, for example validate'
if ($DnsName -notmatch '^[a-z0-9.-]+$' -or $JobStage -notmatch '^[a-zA-Z0-9_-]+$') { throw 'Review values' }
if (Select-String -Path .gitlab-ci.yml -Pattern '^broker_lab_version:') { throw 'Job already present' }
$job = (Get-Content "$Kit\ci\lab.yml" -Raw).Replace('broker-lab.example.invalid',$DnsName).Replace('stage: test',"stage: $JobStage")
[IO.File]::AppendAllText((Resolve-Path .gitlab-ci.yml).Path, [Environment]::NewLine + $job, [Text.UTF8Encoding]::new($false))
git add -- .gitlab-ci.yml ci/request.py
git diff --cached --check
git --no-pager diff --cached
```

If the diff contains only the intended changes and the project authorizes this feature push, publish the branch to your private GitLab.

```powershell
git commit -m "Add manual broker check for a single lab switch"
git push -u origin feature/broker-lab
```

**For either path** · Create an MR from `feature/broker-lab` to `dev`. Use **Build → Pipeline editor → Validate** or project CI Lint and review the final merged YAML. Confirm the same exact origin including the port in the ID token audience, client argument and broker settings. Verify that no production broker job has been added. Merge through the normal approvals.

## 10. Run the lab acceptance test

1. Open **Build → Pipelines**, select the pipeline on protected `dev` or choose **New pipeline**, branch `dev`. Leave inputs and variables blank. Use a push or web pipeline. A status of **Blocked** can be normal for a required manual job.
2. Click the play icon beside **broker_lab_version** only. If another job appears, leave it untouched. Confirm GitLab chose the intended lab runner and look for the printed HTTPS link.
3. Open the link within five minutes while the job is still running. Check **hostname, port and certificate** against the trusted address supplied independently. Authenticate to GitLab and approve only the expected `read_user` application. OAuth must return to the same stage's `/oauth/callback`.
4. Confirm `LAB`, the expected switch IP, `dev`, job number, commit and **your own** TACACS username. Enter your personal TACACS password only in that broker page and click **Run show version** once.
5. Return to the job. Expect `Broker result: succeeded IOS version …`. Confirm the correct version with the network owner, and verify the specific TACACS identity and device in AAA accounting. No full device output, serial numbers or personal password should appear in GitLab.
6. Repeat as a second mapped engineer in a fresh job. Each person uses their own GitLab and TACACS accounts. If a manual job carries the original pipeline creator's identity, create a new web pipeline as the intended user and start the job yourself. Never loosen the identity comparison to fix a mismatch.

### Acceptance record

| Required evidence | Pass condition |
|---|---|
| Approved lab run and second user | Record job IDs, commit, time, filtered result and AAA confirmation. Each identity matches. |
| Wrong browser identity | In an authorized negative test, a different signed-in lab user cannot submit another engineer's link. Expect a refusal before any SSH attempt. |
| Expired request | Wait more than five minutes before entering a password on a fresh lab job. The job expires with no device action. |
| Wrong branch, wrong runner and replay | Offline tests pass. The protected GitLab controls prevent unintended scheduling. Do not deliberately run an untrusted pipeline on production. |
| Credential exposure review | Review GitLab trace, broker journal, proxy/monitoring policy and controller permissions locally. No password or token in persistent logs. Avoid screenshots with links. |
| Backout | Test stopping the lab service between jobs, verify health is unavailable, then start it and verify health again. |
| Independent approval | Record change ticket, platform, network and security owners, approved software baseline, certificate expiry and rollback owner. |

**Timing and cancellation.** One Uvicorn worker and one active execution per stage are supported. The client polls every three seconds. A waiting request expires after five minutes or a poll gap above 20 seconds, subject to token expiry. The playbook timeout is 100 seconds. Cancelling GitLab is not a guaranteed immediate abort. A submitted command may finish, and a cancelled token can remain valid until expiry. A restart loses pending browser sessions. Use a fresh GitLab retry with a new job ID. Keep the replay database. Do not scale workers or use this design for hundreds of devices without a new isolation, scheduling and cancellation review.


## 11. Promote one production pilot

**Stop until the lab record is complete and the change owner approves this window.** Revalidate that shell-runner co-location, handling personal passwords on this server, dependency support and the full authentication flow are accepted. Keep the original runner path available during the pilot. Never point the lab broker at production.

1. In GitLab, create `broker-production` under **Operate → Environments** if it does not already exist. Under **Settings → CI/CD → Protected environments**, protect that exact environment, restrict **Allowed to deploy** to the approved production operators and configure the required approvals. This feature requires a suitable GitLab tier. If unavailable, stop production here. This implementation requires the signed `environment_protected` claim.
2. Confirm `main` protection, all overlapping branch rules, merge approvals, runner assignment, production tag and deployment permissions. Restrict the GitLab runner and the broker mapping independently. A successful `ci-prod` version check alone is insufficient.
3. Have the owner register a second confidential OAuth application with `read_user` and the real equivalent of `https://broker-production.example.invalid:9443/oauth/callback`. Use different DNS, TLS key, secret, runner ID, switch and approved identity list. Obtain the production device fingerprint independently.
4. Do **not** rerun the common installation. Start a new controller session with this block. Confirm the printed stage, FQDN, correct local IP and free port.

```bash
STAGE=prod
PORT=9443
RUNNER=ci-prod
KIT=/root/network-broker-build/broker-kit
BASE=/var/home/network-ci/broker
D=/etc/network-broker/$STAGE
read -r -p 'Production broker DNS name only: ' FQDN
read -r -p 'GitLab HTTPS origin without final slash: ' GITLAB
printf 'Preparing %s on https://%s:%s\n' "$STAGE" "$FQDN" "$PORT"
getent ahostsv4 "$FQDN"
sudo ss -ltn 'sport = :9443'
```

5. Begin at **Create the service account and inspect permissions** in section 5, keeping these production variables. Run the same `prepare`, ACL review, optional `grant` and configuration blocks. Enter `prod` at confirmation. Sections 6–8 also use these variables. Submit the new CSR and supply `broker-prod-leaf.pem` and `broker-prod-issuers.pem`. Use the production IP, fingerprint, firewall scope, Windows port `9443` and production runner identity. Before enabling, verify the accounts cannot read one another's settings or keys.

```bash
sudo -H -u broker-lab test ! -r /etc/network-broker/prod/settings.json && echo 'Lab isolated from prod settings'
sudo -H -u broker-prod test ! -r /etc/network-broker/lab/settings.json && echo 'Prod isolated from lab settings'
sudo -H -u broker-lab test ! -r /etc/network-broker/prod/tls.key && echo 'Lab isolated from prod key'
sudo -H -u broker-prod test ! -r /etc/network-broker/lab/tls.key && echo 'Prod isolated from lab key'
sudo systemctl is-active network-broker@lab network-broker@prod
```

6. In GitLab, branch `feature/broker-prod` from the current `dev` containing the lab client. Append `ci/prod.yml` to the existing project CI file. Change both occurrences of the production DNS name and choose an existing stage as in section 9. Leave the lab job and `ci/request.py` in place. Alternatively, use this PowerShell sequence from the same clean work clone.

```powershell
git status --short --branch
git fetch origin
git switch -c feature/broker-prod origin/dev
$Kit = "$HOME\broker-package\broker-kit"
if (!(Test-Path ci\request.py)) { throw 'Lab client is missing' }
if (Select-String -Path .gitlab-ci.yml -Pattern '^broker_prod_version:') { throw 'Job already present' }
$DnsName = Read-Host 'Approved production broker DNS name only'
$JobStage = Read-Host 'Existing stage name'
if ($DnsName -notmatch '^[a-z0-9.-]+$' -or $JobStage -notmatch '^[a-zA-Z0-9_-]+$') { throw 'Review values' }
$job = (Get-Content "$Kit\ci\prod.yml" -Raw).Replace('broker-production.example.invalid',$DnsName).Replace('stage: test',"stage: $JobStage")
[IO.File]::AppendAllText((Resolve-Path .gitlab-ci.yml).Path, [Environment]::NewLine + $job, [Text.UTF8Encoding]::new($false))
git add -- .gitlab-ci.yml
git diff --cached --check
git --no-pager diff --cached
```

After review and authorization, push the feature branch.

```powershell
git commit -m "Gate the production version check on protected main"
git push -u origin feature/broker-prod
```

7. Validate the merged configuration. Merge `feature/broker-prod → dev` through review. Retest the lab job on `dev` and confirm the production job is absent. Open and approve the `dev → main` MR. Review the **entire** diff being promoted. Never push directly to `main`.
8. During the approved window, run **broker_prod_version** on protected `main`. Follow section 10 with the production identity, `9443`, production hostname and the single approved target. Confirm AAA accounting and the filtered version. Record the result. Keep this one-host scope until a new change is approved.
9. Retire superseded static credentials only after the workflow owner confirms there are no remaining jobs that depend on them. Remove legacy variables from each applicable scope, rotate previously exposed or shared passwords through AAA and audit any historical job output. A broker does not automatically remove old GitLab secrets.

## 12. Operate, troubleshoot and roll back

### Read-only diagnostics

Choose the affected instance explicitly. Inspect logs locally. Do not upload raw logs to public issues or chat.

```bash
read -r -p 'Affected instance, lab or prod: ' STAGE
case "$STAGE" in lab|prod) echo "$STAGE" ;; *) echo 'Stop. Invalid stage.' ;; esac
sudo systemctl status "network-broker@$STAGE.service" --no-pager
sudo journalctl -u "network-broker@$STAGE.service" --since '-20 minutes' --no-pager
sudo openssl x509 -in "/etc/network-broker/$STAGE/fullchain.pem" -noout -dates -checkend 2592000
sudo ls -lZ "/etc/network-broker/$STAGE"
sudo ausearch -m AVC -ts recent
```

| Symptom | Next action |
|---|---|
| Empty pipeline or missing job | Verify branch, effective protection, source, includes, stage, workflow and the merged CI file. Use web or push on the correct protected branch. |
| Pending job | Check runner tag, availability, protection, project assignment, earlier manual gates and environment authorization. |
| Certificate warning or timeout | Check actual FQDN, SAN, clock, full chain, trusted roots, DNS, interface, routing and scoped firewall from both the browser and runner. |
| HTTP 401 on the CI client | Confirm issuer, GitLab signing key URL, RS256 key ID, token timing and single exact audience. Do not print the bearer token. |
| HTTP 403 | Check project ID, runner ID, environment name and protection, user ID mapping, branch, browser identity, exact origin and cookie policy. A wrong identity should fail. |
| HTTP 404 or 409 on a run | Link expired, job replayed, concurrent run active or service restarted. Check the job, then use a new GitLab retry. |
| HTTP 502 on callback | Check OAuth application ID, secret, redirect URI, allowed scope, TLS, token exchange, user API and revocation permissions. |
| Collection or SSH import failure | Repeat section 7. Check system interpreter, dependency ABI, approved libssh, ACLs on every parent, SELinux and mount policy. |
| Generic playbook failure | Check AAA logs, reachability, exact host key type and terminal setup authorization. Avoid repeated login failures. Reproduce in lab with a dedicated test identity. |
| No safe IOS version result | A different output pattern was returned. Review sanitized lab data, update the local parser through change control and test again. Never forward raw stdout as a workaround. |

### Maintenance

- Monitor `/healthz` from the authorized network and certificate expiry at least 30 days ahead. Health checks prove the listener is up. A controlled lab job verifies the full path.
- For a new mapping, offboarding or secret rotation, drain jobs and stop the affected instance. Revoke urgent access at the GitLab and TACACS sources as well. Back up the affected configuration to approved encrypted storage. Rerun `configure.py` with **all** retained users and the right secret. Verify the saved stage, target and OAuth callback. Recheck SSH trust if the target changes. Validate and restart. Revoke superseded secrets.
- For certificate renewal, use the PKI team's approved key rotation process. Keep a restricted rollback copy. The helper refuses to overwrite existing keys, chains or trust pins. Move old files out of the instance directory only during an approved maintenance window, then repeat section 6 for the affected files. Never silently accept a changed switch key.
- Maintain a reviewed release and package manifest. Test updates on a separate staging system first. Changes to shared code, web environment, collection ACLs or systemd template affect both instances. Recheck both after an approved change. Align journal and GitLab trace retention with enterprise policy.

Example change sequence for mappings only. Substitute `prod` deliberately if authorized. The active playbook should have completed before stopping.

```bash
STAGE=lab
sudo systemctl stop "network-broker@$STAGE"
sudo /usr/bin/python3.12 -I /var/home/network-ci/broker/configure.py "$STAGE"
sudo /usr/bin/bash /root/network-broker-build/broker-kit/instance.sh "$STAGE" verify
```

After verifying the intended one-host list and mapping, start and repeat the approved acceptance test.

```bash
sudo systemctl start "network-broker@$STAGE"
sudo systemctl is-active "network-broker@$STAGE"
```

### Rollback without disturbing existing runners

1. Suspend the affected broker workflow. Cancel waiting jobs and check whether any run was already submitted. Do not assume cancelling a GitLab job stopped SSH activity. Confirm with the device and AAA owner.
2. Disable only the affected unit. The example below is for production. Verify the unit name and port before executing.

```bash
STAGE=prod
PORT=9443
sudo systemctl disable --now "network-broker@$STAGE.service"
sudo systemctl is-active "network-broker@$STAGE.service"
sudo ss -ltn "sport = :$PORT"
sudo systemctl is-active gitlab-runner-lab gitlab-runner-prod
```

Expect `inactive` for that broker, no broker listener on its port and both original runners still active.

3. Remove only rules you added. Rebuild the exact values from the change ticket and check both queries first. If central management owns them, have that team reverse the request.

```bash
read -r -p 'Recorded zone: ' ZONE
read -r -p 'Exact source CIDR from the ticket: ' SRC
RULE="rule family=\"ipv4\" source address=\"$SRC\" port port=\"$PORT\" protocol=\"tcp\" accept"
printf '%s\n' "$RULE"
sudo firewall-cmd --zone="$ZONE" --query-rich-rule="$RULE"
sudo firewall-cmd --permanent --zone="$ZONE" --query-rich-rule="$RULE"
```

Run the applicable removal only after matching the approved entry.

```bash
sudo firewall-cmd --zone="$ZONE" --remove-rich-rule="$RULE"
sudo firewall-cmd --permanent --zone="$ZONE" --remove-rich-rule="$RULE"
```

4. Revert the broker job through the normal feature → dev → main review path. Keep shared `ci/request.py` while another broker job uses it. Revoke the affected OAuth application if retiring it. Block access to credentials and rotate any that may have been exposed. Use only the previously authorized fallback workflow.
5. Retain protected evidence, database and previous configuration under retention policy. Compare the saved `/root/network-broker-build/STAGE.acl` with current ACLs before any permission rollback. Restoring a whole snapshot can erase later changes for another instance. Have the platform owner remove only the retired account's grants. Keep shared files and runner registrations intact. A stopped, disabled instance is the reversible rollback point.

## Reference material and verification limits

- [GitLab ID tokens](https://docs.gitlab.com/ci/secrets/id_token_authentication/) and [OAuth applications](https://docs.gitlab.com/integration/oauth_provider/) describe the identity checks. This sample expects the job-project claim available from GitLab 18.4 onward, a single string audience, numeric user ID, a 40-character commit SHA and a self-managed GitLab HTTPS issuer. Validate your installed version and privacy settings.
- [OAuth token flows](https://docs.gitlab.com/api/oauth2/), [protected environments](https://docs.gitlab.com/ci/environments/protected_environments/), [CI variables](https://docs.gitlab.com/ci/variables/) and [runner security](https://docs.gitlab.com/runner/security/) explain the control points.
- [Ansible support lifecycle](https://docs.ansible.com/projects/ansible/latest/reference_appendices/release_and_maintenance.html), [pip download](https://pip.pypa.io/en/stable/cli/pip_download/) and [ansible-pylibssh 1.2.1](https://pypi.org/project/ansible-pylibssh/1.2.1/) support the packaging review. Check vendor support separately.
- Local verification covered Python source, mocked RSA-signed jobs, a mocked OAuth exchange and revocation, wrong identity and environment checks, CSRF, replay after restart, stopped polling, altered inventory and output filtering. Bash and YAML were syntax-checked, and the systemd template was parsed with a substitute local Python path. No test here establishes compatibility with your live GitLab instance, Windows execution policy, RHEL server, enterprise CA, transport wheel, SELinux policy or switches.

## Appendix A. Complete source for the pilot

The relative paths below are inside `broker-kit/`. Section 3 reconstructs these files byte for byte. For a public repository, keep the guide and unconfigured sample only. Review company publication policy and remove any real configuration, private hostnames, mappings, key material, credentials or job traces. Treat changes to the source blocks as new releases and regenerate their hashes.


### `ansible/ansible.cfg`

<!-- file ansible/ansible.cfg 947324062c57dd4fa21b1b1ac4b51c0da8a09d8ba135d2185d0c02eaa37f830e -->
```ini
[defaults]
host_key_checking = True
retry_files_enabled = False
display_args_to_stdout = False
forks = 1
collections_paths = /usr/share/ansible/collections
collections_scan_sys_path = False
stdout_callback = default
[libssh_connection]
host_key_auto_add = False
look_for_keys = False
host_key_checking = True
[paramiko_connection]
host_key_auto_add = False
look_for_keys = False
[persistent_connection]
log_messages = False
connect_timeout = 25
command_timeout = 25
connect_retry_timeout = 10
```

### `ansible/show_version.yml`

<!-- file ansible/show_version.yml a77d270678f60b25839dd61cac91a369159ae55d50c1f238dc81073bb6a78cd0 -->
```yaml
---
- name: Read one approved Cisco switch
  hosts: pilot
  gather_facts: false
  vars:
    ansible_connection: ansible.netcommon.network_cli
    ansible_network_os: cisco.ios.ios
    ansible_network_cli_ssh_type: libssh
    ansible_host_key_checking: true
    ansible_network_cli_retries: 1
    ansible_user: "{{ lookup('ansible.builtin.env', 'BROKER_TACACS_USER', default=undef()) }}"
    ansible_password: "{{ lookup('ansible.builtin.env', 'BROKER_TACACS_PASSWORD', default=undef()) }}"
  tasks:
    - name: Verify the one-host inventory before connecting
      ansible.builtin.assert:
        that:
          - ansible_play_hosts_all | length == 1
          - ansible_host == lookup('ansible.builtin.env', 'BROKER_TARGET')
    - name: Read device version
      cisco.ios.ios_command:
        commands:
          - show version
      register: version_read
      no_log: true
    - name: Return only a Cisco version line to the local broker
      ansible.builtin.debug:
        msg: "{{ version_read.stdout_lines[0] | select('search', 'Cisco IOS.*Version ') | first }}"
    - name: Close the persistent connection
      ansible.builtin.meta: reset_connection
```

### `broker.py`

<!-- file broker.py 6e0665c5fb7e31b19dfa554252913983f06fef59019a245485c85177d36a9ef5 -->
```python
"""Single-worker GitLab broker for one administrator-selected Cisco IOS target."""
import hashlib
import hmac
import ipaddress
import json
import logging
import os
import re
import secrets
import signal
import sqlite3
import ssl
import subprocess
import tempfile
import threading
import time
from dataclasses import dataclass
from html import escape
from pathlib import Path
from urllib.parse import parse_qs, urlencode, urlsplit

import httpx
import jwt
from fastapi import FastAPI, HTTPException, Request
from fastapi.concurrency import run_in_threadpool
from fastapi.responses import HTMLResponse, RedirectResponse
from starlette.middleware.trustedhost import TrustedHostMiddleware

LOG = logging.getLogger("uvicorn.error")
PLAY = Path(__file__).resolve().parent / "ansible"
PLAYBOOK = "/usr/bin/ansible-playbook"
MAX_RUN = 100
SESSION = "__Host-broker"
STATE = "__Host-state"


@dataclass
class Run:
    job: str
    jti: str
    uid: str
    sha: str
    expires: int
    deadline: float
    last_poll: float
    status: str = "waiting"
    output: str = ""
    csrf: str = ""


def execute(inventory, target, username, password):
    with tempfile.TemporaryDirectory(prefix="nb-") as tmp:
        env = {
            "HOME": str(Path.home()), "PATH": "/usr/bin:/bin", "LANG": "C.UTF-8",
            "ANSIBLE_CONFIG": str(PLAY / "ansible.cfg"),
            "PYTHONNOUSERSITE": "1", "PYTHONDONTWRITEBYTECODE": "1",
            "PYTHONPATH": "/var/home/network-ci/broker/transport",
            "ANSIBLE_LOCAL_TEMP": tmp + "/local",
            "ANSIBLE_SSH_CONTROL_PATH_DIR": tmp + "/ssh",
            "ANSIBLE_PERSISTENT_CONTROL_PATH_DIR": tmp + "/pc",
            "ANSIBLE_NOCOLOR": "1", "BROKER_TARGET": target,
            "BROKER_TACACS_USER": username, "BROKER_TACACS_PASSWORD": password,
        }
        args = [PLAYBOOK, "-i", str(inventory), str(PLAY / "show_version.yml"),
                "--limit", "pilot"]
        with subprocess.Popen(args, cwd=PLAY, env=env, start_new_session=True,
                              stdin=subprocess.DEVNULL, stdout=subprocess.PIPE,
                              stderr=subprocess.DEVNULL) as proc:
            try:
                raw, _ = proc.communicate(timeout=MAX_RUN)
            except subprocess.TimeoutExpired:
                os.killpg(proc.pid, signal.SIGKILL)
                proc.communicate()
                return "failed", "Playbook timeout"
        if proc.returncode:
            return "failed", "Playbook failed. Check SSH trust, AAA and dependencies."
        match = re.search(rb'Cisco IOS[^"\r\n]{0,160}?Version +([0-9][a-zA-Z0-9.()_-]{0,48})(?=[ ,"]|$)', raw)
        if not match or password.encode() in match[1]:
            return "failed", "No safe IOS version result"
        return "succeeded", "IOS version " + match[1].decode("ascii")


def identify(gitlab, client, secret, callback, code, verifier):
    auth = {"client_id": client, "client_secret": secret}
    with httpx.Client(verify=ssl.create_default_context(), trust_env=False, timeout=8) as http:
        token = http.post(gitlab + "/oauth/token", data={
            **auth, "grant_type": "authorization_code", "code": code,
            "redirect_uri": callback, "code_verifier": verifier,
        }).raise_for_status().json()["access_token"]
        try:
            identity = http.get(gitlab + "/api/v4/user",
                                headers={"Authorization": "Bearer " + token}).raise_for_status().json()
            if identity.get("state") != "active":
                raise HTTPException(403)
            return str(identity["id"])
        finally:
            http.post(gitlab + "/oauth/revoke", data={**auth, "token": token}).raise_for_status()


def origin(value):
    parsed = urlsplit(value)
    if (parsed.scheme != "https" or not parsed.hostname or parsed.username is not None
            or parsed.path or parsed.query or parsed.fragment):
        raise ValueError("An HTTPS origin with no trailing slash is required")
    return value


def create_app(config_dir=None, state_dir=None):
    base = Path(config_dir or os.environ["BROKER_CONFIG"])
    db = Path(state_dir or os.environ["STATE_DIRECTORY"]) / "used.sqlite"
    config = json.loads((base / "settings.json").read_text())
    stage = config["stage"]
    if config_dir is None and base.name != stage:
        raise ValueError("Stage and instance must match")
    ref, environment = {"lab": ("dev", "broker-lab"),
                        "prod": ("main", "broker-production")}[stage]
    public = origin(config["public"])
    gitlab = origin(config["gitlab"])
    target = str(ipaddress.IPv4Address(config["target"]))
    users = config["users"]
    if (not users or len(set(u.casefold() for u in users.values())) != len(users)
            or not all(k.isdecimal() and re.fullmatch(r"[A-Za-z0-9_.@-]{1,100}", v)
                       for k, v in users.items())):
        raise ValueError("A unique TACACS account per numeric GitLab ID is required")
    inventory = base / "hosts.yml"
    if config_dir is None and inventory.read_text() != (
            f"pilot:\n  hosts:\n    {stage}-sw-01:\n      ansible_host: {target}\n"):
        raise ValueError("Rebuild inventory with configure.py")
    callback = public + "/oauth/callback"
    keys = jwt.PyJWKClient(gitlab + "/oauth/discovery/keys", timeout=5,
                          ssl_context=ssl.create_default_context())
    with sqlite3.connect(db) as conn:
        conn.execute("CREATE TABLE IF NOT EXISTS used (job TEXT PRIMARY KEY, expires INTEGER)")
    lock = threading.Lock()
    runs, states, sessions = {}, {}, {}
    app = FastAPI(docs_url=None, redoc_url=None, openapi_url=None)
    app.add_middleware(TrustedHostMiddleware, allowed_hosts=[urlsplit(public).hostname])

    @app.middleware("http")
    async def secure(request, call_next):
        response = await call_next(request)
        response.headers["Cache-Control"] = "no-store"
        response.headers["Referrer-Policy"] = "no-referrer"
        response.headers["X-Content-Type-Options"] = "nosniff"
        response.headers["Content-Security-Policy"] = (
            "default-src 'none'; form-action 'self'; frame-ancestors 'none'; base-uri 'none'")
        return response

    def claims(request):
        scheme, _, token = request.headers.get("authorization", "").partition(" ")
        if scheme.lower() != "bearer" or not 1 <= len(token) <= 16000:
            raise HTTPException(401)
        try:
            header = jwt.get_unverified_header(token)
            if header.get("alg") != "RS256" or not isinstance(header.get("kid"), str):
                raise HTTPException(401)
            key = keys.get_signing_key_from_jwt(token).key
            data = jwt.decode(token, key, algorithms=["RS256"], issuer=gitlab,
                              audience=public, options={"strict_aud": True,
                              "require": ["iat", "exp", "nbf", "jti", "sub"]})
        except (jwt.PyJWTError, ValueError, TypeError, OSError):
            raise HTTPException(401) from None
        expected = {"job_project_id": config["project"], "project_id": config["project"],
                    "runner_id": config["runner"], "ref_path": "refs/heads/" + ref,
                    "ref_type": "branch", "environment": environment, "environment_action": "start"}
        if (any(str(data.get(k)) != v for k, v in expected.items())
                or str(data.get("ref_protected")).lower() != "true"
                or (stage == "prod" and str(data.get("environment_protected")).lower() != "true")
                or data.get("pipeline_source") not in ("push", "web")
                or str(data.get("user_id")) not in users
                or not str(data.get("job_id")).isdecimal()
                or not re.fullmatch("[a-f0-9]{40}", str(data.get("sha")))):
            raise HTTPException(403)
        return data

    def get_run(rid):
        run = runs.get(rid)
        now = time.time()
        if run is None or run.expires <= now:
            raise HTTPException(404)
        if run.status == "waiting" and (now > run.deadline or now - run.last_poll > 20):
            run.status = "expired"
        return run

    @app.get("/healthz")
    def health():
        return {"service": "network-broker", "stage": stage}

    @app.post("/api/runs")
    def create(request: Request):
        data = claims(request)
        job = str(data["job_id"])
        now = time.time()
        expires = int(data["exp"])
        with lock:
            for table in (states, sessions):
                for key, value in list(table.items()):
                    if value[-1] < now:
                        del table[key]
            for key, value in list(runs.items()):
                if value.expires < now:
                    del runs[key]
            if len(runs) >= 128 or expires < now + MAX_RUN + 30:
                raise HTTPException(409)
            for rid, run in runs.items():
                if run.job == job and run.jti == data["jti"]:
                    return {"id": rid}
            with sqlite3.connect(db) as conn:
                conn.execute("DELETE FROM used WHERE expires < ?", (now,))
                row = conn.execute("INSERT OR IGNORE INTO used VALUES (?, ?)", (job, expires))
                if not row.rowcount:
                    raise HTTPException(409)
            rid = secrets.token_urlsafe(24)
            runs[rid] = Run(job, data["jti"], str(data["user_id"]), data["sha"], expires,
                            min(now + 300, expires - MAX_RUN - 15), now)
            return {"id": rid}

    @app.get("/api/runs/{rid}")
    def poll(rid: str, request: Request):
        data = claims(request)
        with lock:
            run = get_run(rid)
            if (run.job, run.jti, run.uid) != (str(data["job_id"]), data["jti"], str(data["user_id"])):
                raise HTTPException(403)
            run.last_poll = time.time()
            return {"status": run.status, "output": run.output}

    @app.get("/runs/{rid}")
    def page(rid: str, request: Request):
        with lock:
            run = get_run(rid)
            session = sessions.get(request.cookies.get(SESSION))
            if not session or session[0] != rid or session[-1] < time.time():
                if run.status != "waiting" or len(states) >= 256:
                    raise HTTPException(409)
                state = secrets.token_urlsafe(32)
                verifier = secrets.token_urlsafe(48)
                challenge = jwt.utils.base64url_encode(hashlib.sha256(verifier.encode()).digest()).decode()
                states[state] = (rid, verifier, run.deadline)
                query = urlencode({"client_id": config["client"], "redirect_uri": callback,
                                   "scope": "read_user", "response_type": "code", "state": state,
                                   "code_challenge": challenge, "code_challenge_method": "S256"})
                response = RedirectResponse(gitlab + "/oauth/authorize?" + query, status_code=303)
                response.set_cookie(STATE, state, secure=True, httponly=True, samesite="lax", max_age=300)
                return response
            html = ("<!doctype html><html lang=en><meta charset=utf-8><title>Show version</title>"
                    f"<h1>{stage.upper()} · show version</h1><p>Switch {target} · {ref}</p>"
                    f"<p>GitLab job {run.job} · commit {run.sha[:12]}</p>"
                    f"<p>TACACS account {escape(users[run.uid])}</p>")
            if run.status == "waiting":
                html += (f'<form method="post"><input type="hidden" name="csrf" value="{run.csrf}">'
                         '<label>TACACS password <input type="password" name="password" required '
                         'autocomplete="off" maxlength="1024"></label> <button>Run show version</button></form>')
            else:
                html += f"<p>Run {run.status}. Return to the GitLab job log.</p>"
            return HTMLResponse(html + "</html>")

    @app.get("/oauth/callback")
    def oauth(request: Request, state: str = "", code: str = ""):
        if (not code or not re.fullmatch("[a-zA-Z0-9_-]{43}", state)
                or not hmac.compare_digest(request.cookies.get(STATE, "").encode(), state.encode())):
            raise HTTPException(403)
        with lock:
            entry = states.pop(state, None)
            if not entry or time.time() >= entry[-1]:
                raise HTTPException(403)
            rid, verifier, _ = entry
            run = get_run(rid)
        try:
            uid = identify(gitlab, config["client"], config["secret"], callback, code, verifier)
        except (httpx.HTTPError, KeyError, ValueError, TypeError):
            raise HTTPException(502, "GitLab identity check failed") from None
        with lock:
            if uid != run.uid or get_run(rid).status != "waiting":
                raise HTTPException(403)
            sid = secrets.token_urlsafe(32)
            run.csrf = secrets.token_urlsafe(32)
            sessions[sid] = (rid, run.expires)
        response = RedirectResponse("/runs/" + rid, status_code=303)
        response.delete_cookie(STATE, secure=True, httponly=True)
        response.set_cookie(SESSION, sid, secure=True, httponly=True, samesite="lax", max_age=600)
        return response

    def perform(run, password):
        try:
            status, output = execute(inventory, target, users[run.uid], password)
        except Exception:
            status, output = "failed", "Broker execution error"
        with lock:
            run.status, run.output = status, output
        LOG.info("stage=%s job=%s uid=%s sha=%s result=%s", stage, run.job, run.uid, run.sha, status)

    @app.post("/runs/{rid}")
    async def submit(rid: str, request: Request):
        if request.headers.get("origin") != public:
            raise HTTPException(403)
        if request.headers.get("content-type", "").split(";")[0] != "application/x-www-form-urlencoded":
            raise HTTPException(415)
        body = bytearray()
        async for part in request.stream():
            if len(body) + len(part) > 8192:
                raise HTTPException(413)
            body.extend(part)
        try:
            fields = parse_qs(body.decode("ascii"), errors="strict", max_num_fields=2)
            password, = fields["password"]
            csrf, = fields["csrf"]
            if not 1 <= len(password) <= 1024 or "\x00" in password:
                raise ValueError
        except (KeyError, ValueError):
            raise HTTPException(400) from None
        with lock:
            run = get_run(rid)
            session = sessions.get(request.cookies.get(SESSION))
            if (not session or session[0] != rid or session[-1] < time.time()
                    or not run.csrf or not hmac.compare_digest(run.csrf.encode(), csrf.encode())):
                raise HTTPException(403)
            if run.status != "waiting" or any(r.status == "running" for r in runs.values()):
                raise HTTPException(409)
            run.status = "running"
        await run_in_threadpool(perform, run, password)
        return RedirectResponse("/runs/" + rid, status_code=303)

    return app
```

### `ci/lab.yml`

<!-- file ci/lab.yml d90d47baaffa5a2372ed37b023d8b0a25e1be77fa8c52ac29d0e4ea6cdda3147 -->
```yaml
broker_lab_version:
  stage: test
  tags: [ansible-lab]
  timeout: 10m
  resource_group: network-broker-lab
  environment:
    name: broker-lab
    deployment_tier: testing
    action: start
  id_tokens:
    BROKER_JOB_ID_TOKEN:
      aud: "https://broker-lab.example.invalid:8443"
  rules:
    - if: '$CI_COMMIT_BRANCH == "dev" && $CI_COMMIT_REF_PROTECTED == "true" && ($CI_PIPELINE_SOURCE == "web" || $CI_PIPELINE_SOURCE == "push")'
      when: manual
      allow_failure: false
  script:
    - test "$(id -un)" = ci-lab
    - /usr/bin/python3 -I ci/request.py https://broker-lab.example.invalid:8443
```

### `ci/prod.yml`

<!-- file ci/prod.yml 0093cb07aaeafd699a3629525ec07aaedc847b1269345fd5b2f00fa88ebecc97 -->
```yaml
broker_prod_version:
  stage: test
  tags: [ansible-prod]
  timeout: 10m
  resource_group: network-broker-production
  environment:
    name: broker-production
    deployment_tier: production
    action: start
  id_tokens:
    BROKER_JOB_ID_TOKEN:
      aud: "https://broker-production.example.invalid:9443"
  rules:
    - if: '$CI_COMMIT_BRANCH == "main" && $CI_COMMIT_REF_PROTECTED == "true" && ($CI_PIPELINE_SOURCE == "web" || $CI_PIPELINE_SOURCE == "push")'
      when: manual
      allow_failure: false
  script:
    - test "$(id -un)" = ci-prod
    - /usr/bin/python3 -I ci/request.py https://broker-production.example.invalid:9443
```

### `ci/request.py`

<!-- file ci/request.py 81a9477db4edb42c5a045ac66974e7eccd3201bb663d8d23d708f10a7deae3b2 -->
```python
"""Run with Python 3.9+ on an approved shell runner."""
import json
import os
import re
import sys
import time
from urllib.error import HTTPError, URLError
from urllib.request import HTTPRedirectHandler, ProxyHandler, Request, build_opener


class RejectRedirect(HTTPRedirectHandler):
    def redirect_request(self, *args):
        return None


def main():
    origin = sys.argv[1]
    if not re.fullmatch(r"https://[a-z0-9.-]+:(8443|9443)", origin):
        sys.exit("Expected an approved HTTPS broker origin")
    token = os.environ["BROKER_JOB_ID_TOKEN"]
    opener = build_opener(ProxyHandler({}), RejectRedirect())

    def call(method, path):
        request = Request(origin + path, method=method, headers={"Authorization": "Bearer " + token})
        with opener.open(request, timeout=10) as response:
            return json.load(response)

    try:
        rid = call("POST", "/api/runs")["id"]
        if not re.fullmatch("[A-Za-z0-9_-]{32}", rid):
            sys.exit("Unexpected broker response")
        print("Open the broker within five minutes: " + origin + "/runs/" + rid, flush=True)
        end = time.monotonic() + 440
        while time.monotonic() < end:
            result = call("GET", "/api/runs/" + rid)
            if result["status"] in ("succeeded", "expired", "failed"):
                print("Broker result:", result["status"], result["output"])
                return 0 if result["status"] == "succeeded" else 1
            time.sleep(3)
        sys.exit("Approval or execution timed out")
    except HTTPError as err:
        sys.exit("Broker HTTP status " + str(err.code))
    except (OSError, URLError, ValueError, KeyError):
        sys.exit("Broker communication failed. Check TLS, routing and service health.")


if __name__ == "__main__":
    sys.exit(main())
```

### `configure.py`

<!-- file configure.py d93e0920db6ea758646e4bde8cf7bb421deb49aff62d3847c999810e5be2b824 -->
```python
"""Write a new instance configuration at the local root terminal."""
import getpass
import ipaddress
import json
import os
from pathlib import Path
import re
import sys
import tempfile


def ask(label, pattern):
    value = input(label + ": ").strip()
    if not re.fullmatch(pattern, value):
        sys.exit("Invalid " + label)
    return value


def main():
    if os.geteuid() != 0 or not sys.stdin.isatty():
        sys.exit("Run with sudo at a private terminal")
    os.umask(0o077)
    stage = sys.argv[1]
    port = {"lab": "8443", "prod": "9443"}[stage]
    base = Path("/etc/network-broker") / stage
    gitlab = ask("GitLab HTTPS origin, no trailing slash", r"https://[a-z0-9.-]+(:[0-9]+)?")
    fqdn = ask("Broker DNS name only", r"[a-z0-9-]+(\.[a-z0-9-]+)+")
    public = "https://" + fqdn + ":" + port
    bind = str(ipaddress.IPv4Address(input("Local controller IPv4 address: ").strip()))
    target = str(ipaddress.IPv4Address(input("Verified switch management IPv4 address: ").strip()))
    project = ask("GitLab project ID", r"[1-9][0-9]*")
    runner = ask("GitLab runner ID for this stage", r"[1-9][0-9]*")
    other = base.parent / ("prod" if stage == "lab" else "lab") / "settings.json"
    if other.exists():
        previous = json.loads(other.read_text())
        if (previous["runner"] == runner or previous["target"] == target
                or previous["public"].rsplit(":", 1)[0] == "https://" + fqdn):
            sys.exit("Use distinct runner, device and hostname for each stage")
    users = {}
    while True:
        uid = ask("Numeric GitLab user ID", r"[1-9][0-9]*")
        username = ask("TACACS username", r"[A-Za-z0-9_.@-]{1,100}")
        if uid in users or username.lower() in [v.lower() for v in users.values()]:
            sys.exit("Duplicate mapping")
        users[uid] = username
        if input("Add another user? [y/N] ").lower() != "y":
            break
    client = ask("OAuth application ID", "[a-zA-Z0-9_-]+")
    secret = getpass.getpass("OAuth secret (hidden): ")
    if not secret or secret != getpass.getpass("Repeat secret: "):
        sys.exit("Missing or mismatched secret")
    print("Check:", stage, public + "/oauth/callback", "switch", target, "runner", runner)
    if input("Type the stage to publish these settings: ") != stage:
        sys.exit("Cancelled")
    settings = dict(stage=stage, public=public, gitlab=gitlab, client=client, secret=secret,
                    target=target, project=project, runner=runner, users=users)
    files = {"listen.env": f"BIND_IP={bind}\nPORT={port}\n",
             "hosts.yml": f"pilot:\n  hosts:\n    {stage}-sw-01:\n      ansible_host: {target}\n",
             "settings.json": json.dumps(settings, indent=2) + "\n"}
    for name, content in files.items():
        with tempfile.NamedTemporaryFile(mode="w", dir=base, delete=False) as stream:
            stream.write(content)
            os.fchown(stream.fileno(), 0, base.stat().st_gid)
            os.fchmod(stream.fileno(), 0o640)
        os.replace(stream.name, base / name)


if __name__ == "__main__":
    main()
```

### `install.sh`

<!-- file install.sh da625ed6d6ef7d810ade8d7b3e865f822f0155479d2e4d20300b38f8fc4e469d -->
```bash
#!/usr/bin/bash
# Run once from the reviewed, root-owned, offline staging area.
set -euo pipefail
umask 022
export PATH=/usr/sbin:/usr/bin:/sbin:/bin
S=/root/network-broker-build
B=/var/home/network-ci/broker
[[ $EUID == 0 ]] || { echo "Use sudo"; exit 1; }
cd "$S/broker-kit"
[[ $(uname -m) == x86_64 ]]
[[ -d /var/home/network-ci ]]
for path in /var /var/home /var/home/network-ci "$S" "$S/broker-kit"; do
  if [[ -L $path || $(stat -c %u "$path") != 0 || $(find "$path" -maxdepth 0 -perm /022 -print) ]]; then
    echo "Ask the platform team to review ownership or writable path: $path"
    exit 1
  fi
done
for path in "$B" /etc/network-broker /etc/systemd/system/network-broker@.service; do
  if [[ -e $path || -L $path ]]; then echo "Already present: $path. Stop and review."; exit 1; fi
done
for account in ci-lab ci-prod; do id "$account"; done
for cmd in setfacl getfacl restorecon python3.9 python3.12 ansible-playbook ansible-doc; do
  command -v "$cmd"
done
/usr/bin/python3.9 -m pip --version
/usr/bin/ansible-playbook --version
install -d -m 0755 "$B" "$B/app" "$B/app/ansible" "$B/transport" /etc/network-broker
install -m 0644 broker.py test_broker.py "$B/app/"
install -m 0644 ansible/ansible.cfg ansible/show_version.yml "$B/app/ansible/"
install -m 0700 configure.py "$B/"
/usr/bin/python3.12 -m venv "$B/venv"
"$B/venv/bin/python" -m pip --isolated install --no-index --only-binary=:all: \
  --find-links "$S/wheels/web" -r requirements.txt
"$B/venv/bin/python" -m pip check
/usr/bin/python3.9 -m pip --isolated install --no-index --only-binary=:all: \
  --find-links "$S/wheels/ssh" --target "$B/transport" ansible-pylibssh==1.2.1
PYTHONPATH="$B/transport" /usr/bin/python3.9 -s -c \
  'import ansible, pylibsshext.session; print(ansible.__version__,pylibsshext.session.__file__)'
install -m 0644 network-broker@.service /etc/systemd/system/
restorecon -RF "$B" /etc/network-broker /etc/systemd/system/network-broker@.service
systemctl daemon-reload
echo "Shared files installed. No broker instance has been started."
```

### `instance.sh`

<!-- file instance.sh e3e2f36cfbe65c1d007566b3cdf43dbf8995fb216b90e46ee6052f201413ef24 -->
```bash
#!/usr/bin/bash
# One stage at a time. Review ACLs with the platform owner before choosing grant.
set -euo pipefail
umask 077
export PATH=/usr/sbin:/usr/bin:/sbin:/bin
[[ $EUID == 0 ]] || exit 1
case "$1" in lab|prod) stage=$1 ;; *) exit 2 ;; esac
u="broker-$stage"
B=/var/home/network-ci/broker
H="$B/$stage"
D="/etc/network-broker/$stage"
C=/usr/share/ansible/collections/ansible_collections
save="/root/network-broker-build/$stage.acl"
parents=(/var/home /var/home/network-ci /usr/share/ansible /usr/share/ansible/collections "$C" "$C/cisco" "$C/ansible")
trees=("$C/cisco/ios" "$C/ansible/netcommon" "$C/ansible/utils")
cd /
case "$2" in
  prepare)
    if getent passwd "$u" || getent group "$u" || [[ -e $H || -e $D ]]; then
      echo "Account, group or directory already exists. Stop and review."
      exit 1
    fi
    useradd --system --user-group --no-create-home --home-dir "$H" --shell /sbin/nologin "$u"
    install -d -m 0750 -o root -g "$u" "$H" "$H/.ssh" "$D"
    restorecon -RF "$H" "$D"
    getfacl -p "${parents[@]}" > "$save"
    getfacl -pR -P "${trees[@]}" >> "$save"
    echo "ACL snapshot: $save"
    ;;
  grant)
    [[ -s $save ]]
    for path in "${parents[@]}"; do
      if ! runuser -u "$u" -- test -x "$path"; then
        setfacl -m "u:$u:--x" "$path"
      fi
    done
    for path in "$C" "$C/cisco" "$C/ansible"; do
      if ! runuser -u "$u" -- test -r "$path"; then
        setfacl -m "u:$u:rx" "$path"
      fi
    done
    for path in "${trees[@]}"; do
      setfacl -R -P -m "u:$u:rX" "$path"
    done
    ;;
  verify)
    as_user() {
      runuser -u "$u" -- env -i HOME="$H" PATH=/usr/bin:/bin LANG=C.UTF-8 \
        PYTHONPATH="$B/transport" PYTHONNOUSERSITE=1 PYTHONDONTWRITEBYTECODE=1 \
        ANSIBLE_CONFIG="$B/app/ansible/ansible.cfg" \
        ANSIBLE_LOCAL_TEMP="$tmp/local" ANSIBLE_PERSISTENT_CONTROL_PATH_DIR="$tmp/pc" "$@"
    }
    tmp=$(mktemp -d)
    trap 'rm -rf -- "$tmp"' EXIT
    chown "$u:$u" "$tmp"
    as_user /usr/bin/python3.9 -c 'import ansible, pylibsshext.session; print(ansible.__version__,pylibsshext.session.__file__)'
    as_user /usr/bin/ansible-playbook --version
    for mod in cisco.ios.ios_command ansible.netcommon.network_cli ansible.netcommon.libssh; do
      kind=connection
      if [[ $mod == cisco.ios.ios_command ]]; then kind=module; fi
      as_user /usr/bin/ansible-doc -t "$kind" -j "$mod" | /usr/bin/python3.9 -c \
        'import sys,json; data=json.load(sys.stdin); assert sys.argv[1] in data; print("Found",sys.argv[1])' "$mod"
    done
    as_user test -r "$D/tls.key"
    as_user test -r "$D/fullchain.pem"
    as_user test -r "$D/settings.json"
    as_user test -s "$H/.ssh/known_hosts"
    for runner in ci-lab ci-prod; do
      for file in "$D/settings.json" "$D/tls.key"; do
        if runuser -u "$runner" -- test -r "$file"; then echo "Unexpected runner read access"; exit 1; fi
      done
    done
    cd "$B/app"
    as_user "$B/venv/bin/python" -E -B -m unittest -v
    as_user /usr/bin/ansible-playbook -i "$D/hosts.yml" ansible/show_version.yml --syntax-check
    as_user /usr/bin/ansible-playbook -i "$D/hosts.yml" ansible/show_version.yml --list-hosts
    ;;
  *) echo "Use prepare, grant or verify"; exit 2 ;;
esac
```

### `network-broker@.service`

<!-- file network-broker@.service e7561c6e074ec0b4f5fae3f06b71c79f5e154a56c9603f5380e590dad9e83126 -->
```ini
[Unit]
Description=Network show version broker (%i)
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=broker-%i
Group=broker-%i
WorkingDirectory=/var/home/network-ci/broker/app
Environment=BROKER_CONFIG=/etc/network-broker/%i
Environment=HOME=/var/home/network-ci/broker/%i
Environment=PYTHONDONTWRITEBYTECODE=1
Environment=PYTHONNOUSERSITE=1
EnvironmentFile=/etc/network-broker/%i/listen.env
StateDirectory=network-broker-%i
StateDirectoryMode=0700
ExecStart=/var/home/network-ci/broker/venv/bin/python -m uvicorn broker:create_app --factory --host ${BIND_IP} --port ${PORT} --workers 1 --no-access-log --no-proxy-headers --ssl-keyfile /etc/network-broker/%i/tls.key --ssl-certfile /etc/network-broker/%i/fullchain.pem
Restart=on-failure
RestartSec=5
KillMode=control-group
TimeoutStopSec=120
UMask=0077
PrivateTmp=true
NoNewPrivileges=true
ProtectSystem=strict
ProtectKernelTunables=true
ProtectKernelModules=true
ProtectControlGroups=true
LimitCORE=0

[Install]
WantedBy=multi-user.target
```

### `requirements.txt`

<!-- file requirements.txt 0512d10d99fa8df1c64ef21f0fb6e7b1a92d4ff6c897c36372f7450f2fd2130d -->
```text
# Python 3.12 Linux test baseline. Review against the approved mirror before use.
PyJWT[crypto]==2.13.0
annotated-doc==0.0.5
annotated-types==0.8.0
anyio==4.14.2
certifi==2026.10.19
cffi==2.1.1
click==8.4.2
cryptography==50.0.0
fastapi==0.141.1
h11==0.16.0
httpcore==1.0.9
httpx==0.28.1
idna==3.18
pycparser==3.0
pydantic==2.13.4
pydantic-core==2.46.4
starlette==1.6.0
typing-extensions==4.16.0
typing-inspection==0.4.3
uvicorn==0.52.1
```

### `test_broker.py`

<!-- file test_broker.py b57a76b99f0b0e51c823ab37ed479847c25843c25d0fdf3bace1f2cecf5138a9 -->
```python
"""Offline tests using disposable RSA keys, a fake GitLab identity, and no network devices."""
import os
import json
import re
import tempfile
import subprocess
import sys
import time
import unittest
from pathlib import Path
from types import SimpleNamespace
from unittest.mock import patch
from urllib.parse import parse_qs, urlsplit

import httpx
import jwt
from cryptography.hazmat.primitives.asymmetric import rsa
from fastapi.testclient import TestClient
import broker


class BrokerTests(unittest.TestCase):
    @classmethod
    def setUpClass(cls):
        cls.key = rsa.generate_private_key(public_exponent=65537, key_size=2048)

    def setUp(self):
        folder = tempfile.TemporaryDirectory()
        self.addCleanup(folder.cleanup)
        self.base = Path(folder.name)
        self.config = dict(stage="lab", public="https://lab.example.invalid:8443",
                           gitlab="https://git.example.invalid", client="demo", secret="fake",
                           target="192.0.2.10", users={"11": "eng1", "12": "eng2"},
                           runner="22", project="31")
        keys = patch.object(jwt.PyJWKClient, "get_signing_key_from_jwt",
                            return_value=SimpleNamespace(key=self.key.public_key()))
        keys.start()
        self.addCleanup(keys.stop)
        self.identity = patch.object(broker, "identify", return_value="11")
        self.mock_user = self.identity.start()
        self.addCleanup(self.identity.stop)
        self.reload()

    def reload(self):
        (self.base / "settings.json").write_text(json.dumps(self.config))
        app = broker.create_app(self.base, self.base)
        self.client = TestClient(app, base_url=self.config["public"], follow_redirects=False)
        self.addCleanup(self.client.close)

    def token(self, **updates):
        now = int(time.time())
        fields = dict(iss=self.config["gitlab"], aud=self.config["public"], iat=now,
                      exp=now+600, nbf=now-2, jti="a", sub="job", job_project_id="31",
                      project_id="31", runner_id=22, ref_path="refs/heads/dev",
                      ref_type="branch", ref_protected="true", environment="broker-lab",
                      environment_action="start", job_id="88", user_id="11",
                      sha="a"*40, pipeline_source="push")
        fields.update(updates)
        return {"Authorization": "Bearer " + jwt.encode(fields, self.key, algorithm="RS256", headers={"kid":"demo"})}

    def create(self, headers=None):
        self.headers = headers or self.token()
        res = self.client.post("/api/runs", headers=self.headers)
        self.assertEqual(res.status_code, 200, res.text)
        self.path = "/runs/" + res.json()["id"]

    def sign_in(self):
        redirect = self.client.get(self.path)
        self.assertEqual(redirect.status_code, 303)
        query = parse_qs(urlsplit(redirect.headers["location"]).query)
        self.assertEqual(query["code_challenge_method"], ["S256"])
        self.assertEqual(query["scope"], ["read_user"])
        return self.client.get("/oauth/callback", params={"state":query["state"][0],"code":"fake"})

    def test_access(self):
        self.assertEqual(self.client.get("/healthz").json()["stage"], "lab")
        self.assertEqual(self.client.post("/api/runs").status_code, 401)
        for field in (dict(aud="bad"), dict(iss="bad"), dict(exp=int(time.time())-1)):
            self.assertEqual(self.client.post("/api/runs", headers=self.token(**field)).status_code,401)
        rogue = rsa.generate_private_key(public_exponent=65537, key_size=2048)
        with patch.object(self,"key",rogue):
            self.assertEqual(self.client.post("/api/runs", headers=self.token()).status_code,401)

    def test_oauth_exchange(self):
        self.identity.stop()
        calls = []
        def respond(request):
            calls.append(request.url.path)
            if request.url.path == "/oauth/token":
                self.assertIn(b"code_verifier=verifier", request.content)
                return httpx.Response(200, json={"access_token": "mock-issued"})
            if request.url.path == "/api/v4/user":
                self.assertEqual(request.headers["authorization"], "Bearer mock-issued")
                return httpx.Response(200, json={"state":"active","id":11})
            self.assertIn(b"token=mock-issued", request.content)
            return httpx.Response(200)
        client = httpx.Client(transport=httpx.MockTransport(respond))
        with patch.object(broker.httpx, "Client", return_value=client):
            uid = broker.identify(self.config["gitlab"], "demo", "fake", "https://example.invalid",
                                  "demo_code", "verifier")
        self.assertEqual(uid, "11")
        self.assertEqual(calls, ["/oauth/token", "/api/v4/user", "/oauth/revoke"])

    def test_installed_layout(self):
        folder = self.base / "lab"
        folder.mkdir()
        (folder / "settings.json").write_text(json.dumps(self.config))
        (folder / "hosts.yml").write_text("pilot:\n  hosts:\n    lab-sw-01:\n      ansible_host: 192.0.2.10\n")
        with patch.dict(os.environ, BROKER_CONFIG=str(folder), STATE_DIRECTORY=str(self.base)):
            broker.create_app()
            (folder / "hosts.yml").write_text("unexpected")
            with self.assertRaises(ValueError):
                broker.create_app()

    def test_policy(self):
        for field in (dict(runner_id=23), dict(ref_path="refs/heads/main"),dict(ref_protected=False),
                      dict(job_project_id=99), dict(project_id=70), dict(user_id=44),
                      dict(pipeline_source="merge_request_event"),dict(environment="broker-production")):
            self.assertEqual(self.client.post("/api/runs",headers=self.token(**field)).status_code,403)

    def test_production(self):
        self.config.update(stage="prod",public="https://prod.example.invalid:9443",runner="23")
        self.reload()
        prod = dict(runner_id=23, ref_path="refs/heads/main",environment="broker-production")
        self.assertEqual(self.client.post("/api/runs", headers=self.token(**prod)).status_code,403)
        self.create(self.token(environment_protected=True, **prod))

    def test_identity_and_poll(self):
        self.create()
        self.mock_user.return_value = "12"
        self.assertEqual(self.sign_in().status_code,403)
        self.assertEqual(self.client.get("/api"+self.path,headers=self.token(user_id="12")).status_code,403)

    def test_replay_after_restart(self):
        self.create()
        self.reload()
        self.assertEqual(self.client.post("/api/runs", headers=self.headers).status_code,409)

    def test_heartbeat(self):
        self.create()
        with patch.object(broker.time, "time", return_value=time.time()+22):
            response = self.client.get("/api"+self.path,headers=self.headers)
            self.assertEqual(response.json()["status"],"expired")

    def test_execution(self):
        self.create()
        self.assertEqual(self.sign_in().status_code,303)
        page = self.client.get(self.path)
        csrf = re.search('name="csrf" value="([^"]+)"',page.text)[1]
        form = {"password":"fake-only","csrf":csrf}
        headers = {"Origin":self.config["public"]}
        self.assertEqual(self.client.post(self.path, data=form).status_code,403)
        self.assertEqual(self.client.post(self.path, data=dict(form,csrf="bad"),headers=headers).status_code,403)
        fake = self.base / "fakeplay"
        fake.write_text("""#!/usr/bin/env python3
import os
assert os.environ['BROKER_TACACS_USER']=='eng1'
assert os.environ['BROKER_TACACS_PASSWORD']=='fake-only'
assert 'BROKER_JOB_ID_TOKEN' not in os.environ
print('fake-only and unrelated device data')
print('Cisco IOS XE Software, Version 17.09.05')
""")
        popen = subprocess.Popen
        def substitute(args, **kwargs):
            self.assertEqual(args[0], "/usr/bin/ansible-playbook")
            self.assertEqual(args[-2:], ["--limit", "pilot"])
            return popen([sys.executable, "-I", "-B", str(fake)], **kwargs)
        with patch.object(broker.subprocess,"Popen",substitute),patch.dict(os.environ,BROKER_JOB_ID_TOKEN="fake"):
            self.assertEqual(self.client.post(self.path, data=form,headers=headers).status_code,303)
            self.assertEqual(self.client.post(self.path, data=form,headers=headers).status_code,409)
        result = self.client.get("/api"+self.path,headers=self.headers)
        self.assertEqual(result.json(),dict(status="succeeded",output="IOS version 17.09.05"))


if __name__ == "__main__":
    unittest.main()
```

### `trust.sh`

<!-- file trust.sh e8e940a1c3bd2cbdd74f2f18537c8b4c6262643eff18afcc90b16edc23a7c81a -->
```bash
#!/usr/bin/bash
# Create a local private key and CSR, install the approved chain, or pin one SSH key.
set -euo pipefail
umask 077
export PATH=/usr/sbin:/usr/bin:/sbin:/bin
[[ $EUID == 0 ]] || exit 1
case "$1" in lab|prod) stage=$1 ;; *) exit 2 ;; esac
u="broker-$stage"
D="/etc/network-broker/$stage"
H="/var/home/network-ci/broker/$stage"
cd "$D"
fqdn=$(/usr/bin/python3.12 -I -c 'import json,urllib.parse; print(urllib.parse.urlsplit(json.load(open("settings.json"))["public"]).hostname)')
target=$(/usr/bin/python3.12 -I -c 'import json; print(json.load(open("settings.json"))["target"])')
case "$2" in
  csr)
    [[ ! -e tls.key && ! -e tls.csr ]] || { echo "Key or request exists. Stop."; exit 1; }
    openssl req -new -newkey rsa:3072 -nodes -keyout tls.key -out tls.csr \
      -subj "/CN=$fqdn" -addext "subjectAltName=DNS:$fqdn"
    chown root:"$u" tls.key
    chmod 0640 tls.key
    openssl req -in tls.csr -noout -verify
    echo "Submit only $D/tls.csr for server authentication"
    ;;
  cert)
    [[ ! -e fullchain.pem ]] || { echo "Back up the previous certificate before renewal."; exit 1; }
    work=$(mktemp -d)
    trap 'rm -rf -- "$work"' EXIT
    cp -- "$3" "$work/leaf"
    cp -- "$4" "$work/issuers"
    if grep -q 'PRIVATE KEY' "$work/leaf" "$work/issuers"; then exit 1; fi
    openssl x509 -in "$work/leaf" -noout -subject -issuer -dates -ext subjectAltName
    openssl x509 -in "$work/leaf" -noout -ext subjectAltName | grep -F "DNS:$fqdn"
    openssl x509 -checkend 604800 -noout -in "$work/leaf"
    verify_args=(-purpose sslserver -verify_hostname "$fqdn" -CAfile /etc/pki/tls/certs/ca-bundle.crt)
    if [[ -s $work/issuers ]]; then verify_args+=(-untrusted "$work/issuers"); fi
    openssl verify "${verify_args[@]}" "$work/leaf"
    openssl pkey -in tls.key -pubout > "$work/pub1"
    openssl x509 -in "$work/leaf" -pubkey -noout > "$work/pub2"
    cmp "$work/pub1" "$work/pub2"
    openssl x509 -in "$work/leaf" > "$work/chain"
    cat "$work/issuers" >> "$work/chain"
    install -m 0640 -o root -g "$u" "$work/chain" fullchain.pem
    ;;
  ssh)
    [[ ! -e $H/.ssh/known_hosts ]] || { echo "Existing SSH trust, stop."; exit 1; }
    read -r -p "Independently verified SHA256:... host key fingerprint for $target: " expected
    [[ $expected =~ ^SHA256:[a-zA-Z0-9+/]{43}$ ]] || exit 1
    work=$(mktemp -d)
    trap 'rm -rf -- "$work"' EXIT
    ssh-keyscan -T 5 -t rsa,ecdsa,ed25519 "$target" > "$work/candidates"
    while read -r host algo key rest; do
      [[ $host == "$target" ]] || continue
      printf '%s %s %s\n' "$host" "$algo" "$key" > "$work/one"
      observed=$(ssh-keygen -E sha256 -lf "$work/one" | awk '{print $2}')
      if [[ $observed == "$expected" ]]; then
        install -m 0640 -o root -g "$u" "$work/one" "$H/.ssh/known_hosts"
        break
      fi
    done < "$work/candidates"
    [[ -s $H/.ssh/known_hosts ]] || { echo "No matching key. Stop."; exit 1; }
    ssh-keygen -E sha256 -lf "$H/.ssh/known_hosts"
    ;;
  *) exit 2 ;;
esac
restorecon -RF "$H" "$D"
```
