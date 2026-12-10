[Deutsch](server.md) | [English](server.en.md)

# Vereinsserver bei web-crossing

Der Server gehört dem Verein **offen.digital** und trägt die Anwendungen
rund um DialOS. Gesponsert wird er von der **web-crossing GmbH** in
Innsbruck (36 € netto im Monat ab 2027-01-01, Ansprechpartner Stefan
Ennemoser, `info@web-crossing.com`, +43 512 206567).

**Eingerichtet und übergeben am 2026-12-10.**

## Eckdaten

| | |
|---|---|
| Hostname | `offendigital1.web-crossing.com` |
| IPv4 | `193.58.164.48` (DNS- und Reverse-Eintrag gesetzt) |
| Ausstattung | 8 vCPU, 32 GB RAM, 1 TB Speicher |
| Betriebssystem | Ubuntu 26.04 |
| Zugang | **root per SSH, ausschließlich mit Schlüssel** – Passwort-Login ist abgeschaltet |

**Von außen erreichbar** sind nur: 22 (SSH), 80 (HTTP), 443 (HTTPS)
sowie 21115–21119/TCP und 21116/UDP für RustDesk. Alles andere sperrt
die Firewall von web-crossing.

## Was web-crossing macht – und was nicht

**Übernommen:** Einrichtung, Firewall-Regeln, DNS samt Reverse-Eintrag,
automatische Sicherheitsupdates und eine Überwachung der Erreichbarkeit.

**NICHT übernommen, und das ist wichtig:** Ab dem ersten Login liegen
Betriebssystem, Docker und alle Anwendungen beim Verein. Vor allem aber
sind **Datensicherung und 24×7-Monitoring mit Verständigung als Optionen
im Angebot aufgeführt und nicht bestellt** – auf dem Server ist dafür
nichts eingerichtet.

> **Es gibt also keine Sicherung.** Solange dort nur ein leeres System
> liegt, ist das folgenlos. Sobald dialos.org, offen.digital und die
> Postfächer umgezogen sind, wäre ein Plattenschaden oder ein
> eingefangener Schädling der Totalverlust. Die Sicherung gehört
> eingerichtet, **bevor** die ersten echten Daten daraufliegen, nicht
> danach.
>
> Geld muss das nicht kosten: Für `storage-box-sync` existiert bereits
> eine **Hetzner Storage Box**, die sich als Sicherungsziel mitnutzen
> lässt (`rclone` oder `borg`, nachts per Timer).

## SSH-Zugang

**Eigener Schlüssel, bewusst nicht der von HaBeFa.** Die
HaBeFa-Schlüssel (`chat_habefa`, `shopware_habefa`) sind Firmenzugänge,
der Server gehört dem Verein. Getrennte Schlüssel heißen: Wird einer
kompromittiert, ist nicht beides offen.

Angelegt am 2026-12-10 auf dem Arbeitsrechner:

```bash
ssh-keygen -t ed25519 -f ~/.ssh/offendigital -C "stephan-arbeitsrechner"
```

Der Eintrag in `~/.ssh/config` erlaubt danach `ssh offendigital`. Der
private Schlüssel ist mit einer Passphrase geschützt und verlässt den
Rechner nicht – **für jeden weiteren Rechner wird ein eigener Schlüssel
erzeugt und der öffentliche Teil nachgereicht**, nichts wird kopiert.

### Fingerabdruck des Servers – vor dem ersten Login prüfen

Beim ersten Verbinden fragt SSH, ob der Rechner bekannt ist. Wer dort
blind „yes" tippt, vertraut dem, was gerade auf der Leitung antwortet,
und trägt es für immer in `known_hosts` ein. Am 2026-12-10 per
`ssh-keyscan` geholt, **noch nicht gegengeprüft**:

| Verfahren | Fingerabdruck |
|---|---|
| ED25519 | `SHA256:KiFcLw4cD+Wdepw9VTHUChG5wktH2TS2IrQlPoTN90g` |
| RSA | `SHA256:vKvfo82jWdieSlXF24BAqFts2WTUWUmcQlvaAq+uHt8` |

Die Zahlen sind kein Geheimnis – jeder kann sie vom Server abfragen.
Ihr Wert liegt allein im Abgleich: **Stefan Ennemoser bestätigen lassen,
dass sie mit dem übereinstimmen, was auf dem Server steht.** Erst danach
der erste Login. Steht beim Verbinden ein anderer Fingerabdruck, wird
nicht bestätigt, sondern nachgefragt.

### Warum Port 22 offen bleibt

web-crossing hatte angeboten, Port 22 auf eine feste IP zu beschränken.
Das geht hier nicht, und der Grund ist gemessen: Der Anschluss läuft über
einen **5G-Router an einer FRITZ!Box im A1-Netz**. Die öffentliche
Adresse stammt damit aus dem Mobilfunk-Pool
(`MOBILKOM-MOBILEPOOLS3`, Bereich 89.144.192.0–89.144.223.255), wechselt
regelmäßig und wird mit anderen Kunden geteilt.

Eine Regel darauf wäre doppelt verkehrt: Sie sperrt den eigenen Zugang
aus, sobald die Adresse wechselt, und lässt gleichzeitig fremde
A1-Kunden durch. Dazu wird auch unterwegs vom Laptop gearbeitet, also aus
ständig wechselnden Netzen.

**Stattdessen:** Port 22 bleibt offen, Anmeldung ausschließlich per
Schlüssel (Passwort-Login ist serverseitig aus). Zusätzlich ist
**fail2ban** angefragt.

## Offene Punkte

- [ ] **Fingerabdruck von Stefan bestätigen lassen** – danach der erste
      Login (siehe oben). Bis dahin wird der Server nicht angefasst.
- [ ] **Zweiter SSH-Schlüssel vom Laptop** erzeugen und den öffentlichen
      Teil an web-crossing nachreichen.
- [ ] **Datensicherung einrichten**, bevor echte Daten auf dem Server
      liegen (siehe oben).
- [ ] **fail2ban** – web-crossing gefragt, ob sie es einrichten oder ob
      wir das selbst übernehmen.
- [ ] **Zugang zum Webspace bei webgo.de** für den Umzug von dialos.org
      und offen.digital bereitstellen.
- [ ] **DNS für dialos.org und offen.digital** umstellen (oder
      web-crossing machen lassen).
- [ ] **Postfächer entscheiden** – siehe unten.

## Die Postfächer sind der heikelste Teil

Umzuziehen sind vier Adressen: **`kontakt@offen.digital`** sowie
`kontakt@`, `proband@` und `service@` von dialos.org.

`kontakt@offen.digital` ist dabei nicht irgendeine Adresse: Darauf läuft
unter anderem das Kundenkonto bei TUXEDO, und sie steht im Impressum des
Vereins. Geht dort während eines Umzugs Post verloren, fällt es
frühestens auf, wenn jemand sich beschwert.

**Empfehlung: Mail nicht selbst auf dem Server betreiben.** Ein eigener
Mailserver ist keine Fleißaufgabe, sondern eine Dauerverpflichtung –
SPF, DKIM, DMARC, Reputation der IP, Blacklisten, Spam-Abwehr in beide
Richtungen. Läuft etwas davon schief, kommen Mails nicht an, und man
erfährt es nicht. Für einen Verein ohne Admin-Team ist ein Mailhoster
die verlässlichere Wahl; der Server kümmert sich um Web und
Anwendungen.

Vor dem Umzug in jedem Fall klären: Wo liegen die Postfächer heute,
sollen die alten Nachrichten mitwandern, und läuft die alte Adresse eine
Zeitlang parallel weiter?
