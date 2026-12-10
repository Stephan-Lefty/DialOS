[Deutsch](server.md) | [English](server.en.md)

# Association server at web-crossing

The server belongs to the **offen.digital** association and hosts the
applications around DialOS. It is sponsored by **web-crossing GmbH** in
Innsbruck (€36 net per month from 2027-01-01; contact Stefan Ennemoser,
`info@web-crossing.com`, +43 512 206567).

**Set up and handed over on 2026-12-10.**

## Key data

| | |
|---|---|
| Hostname | `offendigital1.web-crossing.com` |
| IPv4 | `193.58.164.48` (DNS and reverse entry set) |
| Specification | 8 vCPU, 32 GB RAM, 1 TB storage |
| Operating system | Ubuntu 26.04 |
| Access | **root via SSH, key only** – password login is disabled |

**Reachable from outside** are only: 22 (SSH), 80 (HTTP), 443 (HTTPS)
plus 21115–21119/TCP and 21116/UDP for RustDesk. Everything else is
blocked by web-crossing's firewall.

## What web-crossing does – and what it does not

**Covered:** setup, firewall rules, DNS including the reverse entry,
automatic security updates and availability monitoring.

**NOT covered, and this matters:** from the first login onwards the
operating system, Docker and all applications are the association's
responsibility. Above all, **data backup and 24×7 monitoring with
notification are listed as options in the quotation and were not
ordered** – nothing is set up for them on the server.

> **So there is no backup.** While the machine holds nothing but a blank
> system that is harmless. Once dialos.org, offen.digital and the
> mailboxes have moved, a disk failure or a compromise would mean total
> loss. The backup belongs in place **before** the first real data lands
> there, not after.
>
> It need not cost anything: a **Hetzner Storage Box** already exists for
> `storage-box-sync` and can double as a backup target (`rclone` or
> `borg`, nightly via timer).

## Backup and status display (draft – nothing set up yet)

As of 2026-12-10 **not a single line** of this exists on the server. What
follows is the plan, not the state.

### The requirement comes first, not last

> **Stephan, 2026-12-10:** "What I'd like to see on my workstation here
> in the office, from 2027 onwards, is the status of the server plus
> whether our backup ran and the data really is stored at Hetzner."

This is not a display bolted onto a finished backup – it determines how
the backup is built. A backup whose result is recorded **only on the
server itself** cannot be queried in exactly the situation it exists
for: disk gone, system encrypted, server lost. The message "backup
successful" is gone with it.

**So every decision below follows one rule: the proof must be queryable
at the backup target, not on the server.**

### What lives on the server – and what follows for the backup

**The purpose of this server** (Stephan, 2026-12-10): the association's
site **offen.digital** and the **DialOS** project with **dialos.org**,
plus the mailboxes – "and everything we set up and use later on".

That last clause is the most important one, because it rules out a
failure that would otherwise be certain to happen:

- **Back up by exclusion, not by a positive list.** So "everything
  except" (caches, `/proc`, `/sys`, package archives, container images)
  rather than "these five folders". A positive list is complete on the
  day it is written and never again: the service added in 2028 is not on
  it, and nobody notices until it is needed. That is exactly how the
  DialOS setup script lost 52 device files – it copied a fixed list.
- **Databases need a dump, not a file copy.** Copying a running MariaDB
  or Postgres at file level yields a state that may be internally
  inconsistent. Proposal: a directory `/etc/offendigital/sicherung.d/`
  into which each service drops its own dump script; the backup run
  executes whatever is there. Then "include a new service" means
  **adding one file** instead of "rebuilding the backup" – that is the
  difference that decides whether it is still correct in three years.
- **A shrinking archive is an alarm.** If a dump script fails, the backup
  still completes and reports success – just with less content. The run
  therefore compares file count and size against the previous state and
  raises an alarm on a marked drop instead of quietly congratulating
  itself.

### There will be a second association server later

A second association server for the **GuideOS data** is foreseeable, and
it will be **at a different provider** (Stephan, 2026-12-10). That
matters for this draft already, even though the server does not exist:

- **The display holds a list, not a single server** – today with exactly
  one entry. It costs nothing now and avoids a rebuild later. What it
  explicitly does **not** mean is a construction kit for arbitrary
  monitoring: the company backup and the MailBurg server stay out
  (Stephan's decision of 2026-12-10).
- **The line is called "backup target", not "Hetzner".** For the second
  server the target will be a different one; a hard-coded label would
  then simply be wrong.
- **Two providers are an advantage, not an accident.** If one fails, not
  everything is down. Whether the two servers later serve as each
  other's backup target is a thought for then – noted here, not planned.

### Three questions, three mutually independent sources

| Question | Who answers | What is measured |
|---|---|---|
| Is the server alive? | the workstation itself, from outside | TCP 443/80/22 reachable, HTTPS certificate and its remaining validity |
| Did the server do its work? | the server, via a forced command | disk space, services, pending updates, last backup run and its exit code |
| **Is the data at the backup target?** | the target itself (today the Hetzner Storage Box) | age, number and size of the archives |

The third row is the actual answer to Stephan's question. Only it
survives the loss of the server; the first two are supporting detail. The
second row explicitly must **not** be accepted as proof of the third: a
backup run returning "0" does not mean anything arrived at the target.

**That lesson has already been paid for here:** MailBurg produced a
self-contradictory file while reporting "chain intact". A program that
judges its own result is not a witness.

### Four states, not two

- **green** – server reachable, newest archive younger than the deadline
- **yellow** – backup older than the deadline (not yet an emergency)
- **red** – no backup present, or server unreachable
- **grey** – *"I don't know"*: the workstation was off, the network was
  missing, the query failed

**Grey must never look like green.** The most common failure of such
displays is to keep showing the last known good state once nobody is
looking – so it glows green for three weeks while nothing runs any more.
Every line therefore carries its own timestamp ("as of today 06:12"), and
a state that is too old turns grey.

### The restore probe – "backed up" is not "restorable"

On the office server the restore probe is still the one unverified point:
that data is written away is proven, that it comes back is not. The same
gap should not open here.

**Proposal, modelled on the MailBurg weekly probe:** a small canary file
with known content (timestamp + random marker) is included in the backup.
Once a month the workstation restores **exactly that one file** and
compares the checksum. It takes seconds, needs no full restore exercise,
and it answers the question no status bit can. The result becomes a
fourth line in the display: "restore probe: 2027-02-01 passed".

### Access: the workstation needs no power at all

An office machine that monitors the server must not be able to control
it – otherwise the monitoring is a second path to root.

- **To the server:** a dedicated key with a forced command in
  `authorized_keys` (`command="…status",restrict`). It returns a status
  report and can do nothing else, not even deliberately.
- **To the Storage Box:** a dedicated sub-account, restricted to the
  backup folder and read-only where possible.

### What cannot be decided yet

The choice of tool (`borg`, `restic` or `rclone`) depends on properties
of the Hetzner Storage Box that **must be verified first** – not recalled
from memory:

- Is there a server-side `borg` on the box, and can an **append-only
  mode** be enforced? That is the point which decides whether malware on
  the server can also delete the backup.
- Can sub-accounts really be restricted to one folder and set read-only?
- How much space is free on the existing box, next to `storage-box-sync`?
- Snapshots: available, and can an attacker with box access delete them?

Only once that is documented is the method fixed. A draft that assumes
append-only without having checked promises protection that may not
exist.

### The display on the workstation

The office machine runs **KDE Plasma 6 on Wayland**. Consequences:

- **An icon in the panel's system tray**, click opens a small window with
  the four lines and their timestamps. Qt/PySide6, as in MailBurg – the
  colour palette is settled there.
- **No window placed freely on the desktop.** Under Wayland an
  application may not determine its own position; that is the lesson from
  KALENDERBlick, not a matter of taste.
- **Query and display are separate:** a user timer (`systemd --user`)
  performs the query and writes the result plus timestamp to a file; the
  interface only reads that file. The window therefore does not depend on
  the network and cannot hang when the server goes quiet.

## SSH access

**A dedicated key, deliberately not the HaBeFa one.** The HaBeFa keys
(`chat_habefa`, `shopware_habefa`) are company access; this server
belongs to the association. Separate keys mean that compromising one
does not open both.

Created on 2026-12-10 on the workstation:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/offendigital -C "stephan-arbeitsrechner"
```

The entry in `~/.ssh/config` then allows `ssh offendigital`. The private
key is passphrase-protected and does not leave the machine – **every
further machine gets its own key and its public part is submitted
separately**; nothing is copied around.

### The server's fingerprint – verify before the first login

On the first connection SSH asks whether the host is known. Typing
"yes" blindly means trusting whatever answers on the wire at that
moment, and it is recorded in `known_hosts` for good. Retrieved via
`ssh-keyscan` on 2026-12-10, **not yet cross-checked**:

| Algorithm | Fingerprint |
|---|---|
| ED25519 | `SHA256:KiFcLw4cD+Wdepw9VTHUChG5wktH2TS2IrQlPoTN90g` |
| RSA | `SHA256:vKvfo82jWdieSlXF24BAqFts2WTUWUmcQlvaAq+uHt8` |

These values are not secrets – anyone can query them from the server.
Their worth lies solely in the comparison: **have Stefan Ennemoser
confirm that they match what the server reports locally.** Only then the
first login. If a different fingerprint appears when connecting, do not
confirm it – ask.

### Why port 22 stays open

web-crossing offered to restrict port 22 to a fixed IP. That is not
possible here, and the reason was measured: the connection runs through
a **5G router behind a FRITZ!Box on the A1 network**. The public address
therefore comes from the mobile pool (`MOBILKOM-MOBILEPOOLS3`, range
89.144.192.0–89.144.223.255), changes regularly and is shared with other
customers.

Such a rule would be wrong twice over: it locks out our own access as
soon as the address changes, while letting other A1 customers through.
On top of that, work also happens from the laptop while travelling, from
constantly changing networks.

**Instead:** port 22 stays open, authentication by key only (password
login is disabled server-side). **fail2ban** has additionally been
requested.

## Open items

- [ ] **Have Stefan confirm the fingerprint** – the first login follows
      only after that (see above). Until then the server is left alone.
- [ ] **Second SSH key from the laptop** – create it and send the public
      part to web-crossing.
- [ ] **Set up backups** before real data lands on the server (see
      above). The draft, including the status display, is in the section
      "Backup and status display"; the properties of the Hetzner Storage
      Box must be verified first.
- [ ] **Status display on the workstation** (Stephan's request of
      2026-12-10, from 2027): server reachable, backup ran, data at the
      backup target, restore probe passed. **Association servers only** –
      the company backup and the MailBurg server stay out; a second
      association server (GuideOS, different provider) joins later. Open:
      whether this becomes a small program with its own repository.
- [ ] **fail2ban** – asked web-crossing whether they set it up or
      whether we do.
- [ ] **Provide webgo.de webspace access** for migrating dialos.org and
      offen.digital.
- [ ] **Move DNS for dialos.org and offen.digital** (or have
      web-crossing do it).
- [ ] **Decide on the mailboxes** – see below.

## The mailboxes are the delicate part

Four addresses have to move: **`kontakt@offen.digital`** plus `kontakt@`,
`proband@` and `service@` on dialos.org.

`kontakt@offen.digital` is not just any address: the TUXEDO customer
account runs on it, among others, and it appears in the association's
imprint. If mail is lost during a migration, it surfaces at the earliest
when somebody complains.

**Recommendation: do not run mail on this server.** A self-hosted mail
server is not a one-off task but a standing obligation – SPF, DKIM,
DMARC, IP reputation, blocklists, spam defence in both directions. When
any of that goes wrong, mail silently fails to arrive. For an
association without an admin team a mail host is the more reliable
choice; the server handles web and applications.

Before any migration, settle: where do the mailboxes live today, should
existing messages come along, and will the old address keep running in
parallel for a while?
