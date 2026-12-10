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
      above).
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
