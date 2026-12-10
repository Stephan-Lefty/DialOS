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

## Sicherung und Statusanzeige (Entwurf, noch nichts eingerichtet)

Stand 2026-12-10: Auf dem Server ist dafür **keine einzige Zeile**
eingerichtet. Was hier steht, ist der Plan, nicht der Zustand.

### Die Anforderung steht am Anfang, nicht am Ende

> **Stephan, 2026-12-10:** „Was ich gerne auf meinem Arbeitsrechner hier
> im Büro immer sehen möchte, ist dann ab 2027 immer den Status des
> Servers + ob unsere »Datensicherung« gelaufen und die Daten bei Hetzner
> gesichert sind!"

Das ist keine Anzeige, die man einer fertigen Sicherung nachträglich
aufsetzt – es bestimmt deren Bauweise. Eine Sicherung, deren Ergebnis
**nur auf dem Server selbst** vermerkt ist, kann genau in dem Fall nicht
mehr befragt werden, für den sie gemacht wurde: Platte hin, System
verschlüsselt, Server weg. Dann ist auch die Meldung „Sicherung
erfolgreich" weg.

**Also gilt für jede Entscheidung unten: Der Beweis muss am
Sicherungsziel abfragbar sein, nicht auf dem Server.**

### Was auf dem Server liegt – und was daraus für die Sicherung folgt

**Der Zweck dieses Servers** (Stephan, 2026-12-10): die Vereinsseite
**offen.digital** und das Projekt **DialOS** samt **dialos.org**, dazu
die Postfächer – „und alles was wir noch später anlegen und nutzen
werden".

Dieser letzte Halbsatz ist der wichtigste, denn er schließt eine
Fehlerquelle aus, die sonst mit Sicherheit eintritt:

- **Gesichert wird nach dem Ausschlussprinzip, nicht nach einer
  Positivliste.** Also „alles außer" (Caches, `/proc`, `/sys`,
  Paketquellen, Container-Abbilder) statt „diese fünf Ordner". Eine
  Positivliste ist am Tag ihrer Einrichtung vollständig und danach nie
  wieder: Der Dienst, der 2028 dazukommt, steht nicht darin, und niemand
  merkt es, bis er gebraucht wird. Genau so hat das DialOS-Aufbau-Skript
  52 Gerätedateien verloren – es kopierte eine feste Liste.
- **Datenbanken brauchen einen Auszug, keine Dateikopie.** Eine laufende
  MariaDB oder Postgres im Dateisystem mitzukopieren ergibt einen
  Stand, der in sich widersprüchlich sein kann. Vorschlag: ein
  Verzeichnis `/etc/offendigital/sicherung.d/`, in das jeder Dienst sein
  eigenes Auszugs-Skript legt; der Sicherungslauf führt aus, was dort
  liegt. Dann heißt „einen neuen Dienst aufnehmen" **eine Datei
  dazulegen** und nicht „die Sicherung umbauen" – das ist der
  Unterschied, der entscheidet, ob es in drei Jahren noch stimmt.
- **Ein schrumpfendes Archiv ist ein Alarm.** Fällt ein Auszugs-Skript
  aus, läuft die Sicherung weiter durch und meldet Erfolg – nur mit
  weniger Inhalt. Der Lauf vergleicht deshalb Dateizahl und Größe mit dem
  vorigen Stand und schlägt bei einem deutlichen Rückgang an, statt still
  zu gratulieren.

### Es wird später einen zweiten Vereinsserver geben

Für die **GuideOS-Daten** ist ein zweiter Vereinsserver absehbar, und
zwar **bei einem anderen Anbieter** (Stephan, 2026-12-10). Das ist für
diesen Entwurf jetzt schon relevant, obwohl der Server nicht existiert:

- **Die Anzeige führt eine Liste, keinen einzelnen Server.** Heute mit
  genau einem Eintrag. Das kostet jetzt nichts und erspart später den
  Umbau; was es ausdrücklich **nicht** heißt, ist ein Baukasten für
  beliebige Überwachung – die Firmensicherung und der MailBurg-Server
  bleiben draußen (Stephans Entscheidung vom 2026-12-10).
- **Die Zeile heißt „Sicherungsziel", nicht „Hetzner".** Beim zweiten
  Server wird das Ziel ein anderes sein; eine festgeschriebene
  Beschriftung wäre dann einfach falsch.
- **Zwei Anbieter sind ein Vorteil, kein Zufall.** Fällt einer aus,
  steht nicht alles. Ob die beiden Server sich später gegenseitig als
  Sicherungsziel dienen, ist eine Überlegung für dann – hier nur
  vermerkt, nicht geplant.

### Drei Fragen, drei voneinander unabhängige Quellen

| Frage | Wer antwortet | Was gemessen wird |
|---|---|---|
| Lebt der Server? | der Arbeitsrechner selbst, von außen | TCP 443/80/22 erreichbar, HTTPS-Zertifikat samt Restlaufzeit |
| Hat der Server gearbeitet? | der Server, über einen festen Befehl | Plattenplatz, Dienste, offene Updates, letzter Sicherungslauf mit Rückgabewert |
| **Liegen die Daten am Sicherungsziel?** | das Ziel selbst (heute die Hetzner Storage Box) | Alter, Anzahl und Größe der Archive |

Die dritte Zeile ist die eigentliche Antwort auf Stephans Frage. Nur sie
übersteht den Ausfall des Servers – die ersten beiden sind Beiwerk. Die
zweite Zeile darf ausdrücklich **nicht** als Beleg für die dritte
durchgehen: Dass ein Sicherungslauf „0" zurückgegeben hat, heißt nicht,
dass am Ziel etwas liegt.

**Die Lehre dahinter ist in diesem Haus schon bezahlt worden:** MailBurg
hat eine in sich widersprüchliche Datei erzeugt und dabei „Kette heil"
gemeldet (siehe `project_mailburg_sicherung_widerspruch`). Ein Programm,
das sein eigenes Ergebnis beurteilt, ist kein Zeuge.

### Vier Zustände, nicht zwei

- **grün** – Server erreichbar, jüngstes Archiv jünger als die Frist
- **gelb** – Sicherung älter als die Frist (noch kein Notfall, aber
  Handlungsbedarf)
- **rot** – keine Sicherung vorhanden oder Server nicht erreichbar
- **grau** – *„ich weiß es nicht"*: Der Arbeitsrechner war aus, das Netz
  fehlte, die Abfrage scheiterte

**Grau darf nie wie grün aussehen.** Der häufigste Fehler solcher
Anzeigen ist, den letzten bekannten guten Zustand weiter anzuzeigen, wenn
niemand mehr nachsieht – dann leuchtet seit drei Wochen grün, während
nichts mehr läuft. Jede Zeile nennt deshalb ihren eigenen Zeitstempel
(„Stand: heute 06:12"), und ein Stand, der zu alt ist, wird grau.

### Die Rückholprobe – „gesichert" ist nicht „rückholbar"

Beim Büro-Server ist die Rücksicherungsprobe bis heute der letzte
ungeprüfte Punkt: Dass Daten weggeschrieben werden, ist belegt – dass
sie zurückkommen, nicht. Dieselbe Lücke soll hier nicht entstehen.

**Vorschlag, nach dem Vorbild der MailBurg-Wochenprobe:** Eine kleine
Kanarienvogel-Datei mit bekanntem Inhalt (Zeitstempel + Zufallskennung)
wird mitgesichert. Monatlich holt der Arbeitsrechner **genau diese eine
Datei** aus der Sicherung zurück und vergleicht die Prüfsumme. Das kostet
Sekunden, braucht kein Rücksicherungs-Großprojekt, und es beantwortet die
Frage, die kein Statusbit beantwortet. Das Ergebnis ist eine vierte Zeile
in der Anzeige: „Rückholprobe: 01.02.2027 bestanden".

### Zugänge: der Arbeitsrechner braucht keinerlei Macht

Ein Bürorechner, der den Server überwacht, darf ihn nicht steuern können
– sonst ist die Überwachung ein zweiter Weg zum Root-Zugang.

- **Zum Server:** eigener Schlüssel mit erzwungenem Befehl in
  `authorized_keys` (`command="…status",restrict`). Er liefert einen
  Statusbericht und kann nichts anderes tun, auch nicht mit Absicht.
- **Zur Storage Box:** eigenes Unterkonto, auf den Sicherungsordner
  beschränkt und möglichst nur lesend.

### Was noch nicht entschieden werden kann

Die Wahl des Werkzeugs (`borg`, `restic` oder `rclone`) hängt an
Eigenschaften der Hetzner Storage Box, die **erst belegt werden müssen**
– nicht aus der Erinnerung:

- Liegt serverseitig ein `borg` auf der Box, und lässt sich ein
  **Append-only-Modus** erzwingen? Das ist der Punkt, der entscheidet, ob
  ein Schädling auf dem Server auch die Sicherung löschen kann.
- Können Unterkonten wirklich auf einen Ordner beschränkt und
  schreibgeschützt gesetzt werden?
- Wie viel Platz ist auf der vorhandenen Box frei, und reicht er neben
  `storage-box-sync`?
- Snapshots: vorhanden, und kann ein Angreifer mit Box-Zugang sie löschen?

Erst wenn das belegt ist, wird das Verfahren festgelegt. Ein Entwurf, der
Append-only voraussetzt, ohne es geprüft zu haben, verspricht einen
Schutz, den es vielleicht nicht gibt.

### Die Anzeige auf dem Arbeitsrechner

Der Bürorechner läuft **KDE Plasma 6 auf Wayland**. Daraus folgt:

- **Symbol im Systemabschnitt der Leiste**, Klick öffnet ein kleines
  Fenster mit den vier Zeilen und ihren Zeitstempeln. Qt/PySide6, wie
  MailBurg – die Farbpalette ist dort schon festgelegt.
- **Kein frei auf dem Schreibtisch platziertes Fenster.** Unter Wayland
  darf eine Anwendung ihre eigene Position nicht bestimmen; das ist die
  Lehre aus KALENDERBlick und keine Geschmacksfrage.
- **Abfrage und Anzeige sind getrennt:** Ein Benutzer-Timer
  (`systemd --user`) fragt ab und schreibt das Ergebnis samt Zeitstempel
  in eine Datei; die Oberfläche liest nur diese Datei. Damit hängt das
  Fenster nicht am Netz und kann nicht hängen bleiben, wenn der Server
  schweigt.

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
      liegen (siehe oben). Entwurf samt Statusanzeige steht im Abschnitt
      „Sicherung und Statusanzeige"; davor sind die Eigenschaften der
      Hetzner Storage Box zu belegen.
- [ ] **Statusanzeige auf dem Arbeitsrechner** (Stephans Wunsch vom
      2026-12-10, ab 2027): Server erreichbar, Sicherung gelaufen, Daten
      am Sicherungsziel, Rückholprobe bestanden. **Nur Vereinsserver** –
      Firmensicherung und MailBurg-Server bleiben draußen, ein zweiter
      Vereinsserver (GuideOS, anderer Anbieter) kommt später dazu. Offen
      ist, ob daraus ein eigenes kleines Programm mit eigenem Repo wird.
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
