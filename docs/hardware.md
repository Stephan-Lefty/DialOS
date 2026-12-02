[Deutsch](hardware.md) | [English](hardware.en.md)

# Hardware

## Zielgerät

Ein leichter Laptop, der nicht nur stationär zuhause, sondern auch auf
Reisen/unterwegs nutzbar ist. Das schließt reine USB-Stick-WWAN-Lösungen
tendenziell aus (Bruchgefahr, weniger robust) und spricht für ein fest
verbautes WWAN-Modul in einem leichten Business-Laptop.

Mit den zusätzlichen, stark hardwareabhängigen Funktionen (Sprachsteuerung,
Verschlüsselungs-Stick, ggf. WWAN-Telefonie) bewegt sich das Projekt von
"ISO für beliebigen Laptop" zu "ISO + definierte/empfohlene
Referenz-Hardware" – eine konkrete Modellfestlegung (z. B. ThinkPad-X1-Klasse)
steht noch aus.

**Überholt seit 2026-08-16, hier nachgetragen am 2026-09-25:** Eine ISO gibt es
nicht mehr, weder für beliebige Laptops noch als Referenz-ISO. Jedes Gerät wird
im Büro aus einer regulären Debian-13-Installation aufgebaut (siehe
[installationsanleitung.md](installationsanleitung.md) und
[Debian-zu-DialOS.md](Debian-zu-DialOS.md)), gesichert wird ein fertiges Gerät
als Rescuezilla-Abbild. Die Richtung des Absatzes gilt trotzdem weiter: DialOS
braucht definierte Referenz-Hardware, weil Mikrofon, Bluetooth-Audio und Standby
je Modell geprüft sein müssen.

## Rechnerausstattung für DialOS (Stand 2026-09-17)

Stephan am 2026-09-17: eine Einschätzung, „wie die Hardwareausstattung bei einem
Laptop sein muss, damit die Sprachsteuerung, Audio- und Videowiedergabe und das
ganze System flüssig laufen" - mit Intel und als Alternative mit AMD. Seine
Vorgabe dazu: **32 GB Arbeitsspeicher als Minimum.**

### Was DialOS wirklich braucht (gemessen am T490, 2026-09-17)

Gemessen auf dem Test-T490 (Intel Core i7-8665U, 4 Kerne/8 Threads, AVX2; 46 GB
nutzbar, NVMe-SSD). Schätzungen für andere Prozessoren sind als solche markiert.

| Teil | Arbeitsspeicher | Platte | Zeit |
|---|---|---|---|
| Diktat: großes Vosk-Modell | **5,3 GB** Spitze beim Laden | 3,2 GB | 11 s Laden |
| Diktat: Parakeet (int8) | rund 1 GB | 0,6 GB | 2,3 s Laden; 10 s Sprache in 0,73 s erkannt |
| Schreibhilfe LanguageTool (Java, dauernd) | 0,8 GB | 0,4 GB | – |
| Sprachsteuerung (dauernd) | 0,3 GB | 0,1 GB (kleines Modell) | – |
| Stimmen Piper | kurzzeitig | 0,2 GB | neue Ansage 1,4–1,7 s |
| GNOME, Firefox, Thunderbird | 2–4 GB | – | – |
| Systempartition gesamt | – | **19 GB** belegt | – |

**Während eines Diktats sind das zusammen 9–10 GB.** Der Engpass ist der
Arbeitsspeicher, nicht der Prozessor: Mit 8 GB lagert das System beim Diktieren
aus und hängt spürbar; 16 GB reichen knapp, solange nebenher wenig offen ist.
**32 GB als Minimum** (Stephans Vorgabe) lassen Reserve für Browser mit vielen
Tabs, Videotelefonie und künftige, größere Sprachmodelle.

**Warum nicht 16 GB, obwohl die Messung sie hergäbe** (Stephan, 2026-09-17).
Die Frage ist berechtigt und wurde gestellt: Gemessen reichen 16 GB, gebrauchte
Geräte mit 16 GB sind reichlich vorhanden und deutlich günstiger, und die
Zielgruppe hat selten viel Geld. Drei Gründe geben trotzdem den Ausschlag:

1. **Nachrüsten gibt es hier nicht als Option.** Die Geräte werden fertig
   eingerichtet ausgeliefert und aus der Ferne betreut. Ein Speicher-Upgrade
   heißt: Versand hin, Versand zurück, Arbeitszeit - und dazwischen ist ein
   blinder Mensch eine Woche ohne seinen Computer. Das ist nicht dasselbe wie
   bei einem sehenden Nutzer, der solange zum Handy greift. Allein der Versand
   in beide Richtungen frisst den Aufpreis beim Kauf auf.
2. **Bei verlötetem Speicher gibt es die Nachrüstung gar nicht.** Siehe unten
   unter „Aufgelöteter Speicher". Die Entscheidung fällt beim Kauf, einmal und
   endgültig.
3. **Die ersten Auslieferungen sind für 2027 geplant**, dann voraussichtlich
   schon mit Debian 14 und GNOME 50. Die Untergrenze wird also für Systeme
   festgelegt, die es heute noch nicht gibt, und das Gerät soll danach Jahre
   halten.

**Gesteckter Speicher hat Vorrang vor verlötetem** (Stephan, 2026-09-17) - und
zwar nicht, um später aufzurüsten, sondern damit ein defektes Modul ein
Modultausch bleibt und kein Gerätetausch wird. Bei einem Gerät, das der Nutzer
nicht entbehren kann, ist Reparierbarkeit dasselbe Argument wie Reserve, nur
für den anderen Fehlerfall. Wo es nur verlöteten gibt, gilt unverändert: ab
Werk 32 GB.

### Anforderungen

| | Minimum | Empfohlen |
|---|---|---|
| **Arbeitsspeicher** | **32 GB**, gesteckt bevorzugt | 32 GB gesteckt oder 64 GB |
| **Prozessor** | 4 Kerne/8 Threads mit AVX2 (Leistung wie i7-8665U) | 6–8 Kerne, aktuelle Generation (siehe unten) |
| **SSD** | 256 GB NVMe | **512 GB NVMe** (100 GB System + verschlüsselte Nutzerpartition) |
| **Grafik** | integriert (Intel/AMD) | integriert mit Hardware-Dekodierung für H.264, HEVC, VP9, **AV1** |
| **Mikrofon** | eingebautes Doppel-Mikrofon | Mikrofon-Array mit guter Rauschunterdrückung, **unter Debian 13 geprüft** |
| **Anschlüsse** | 1× USB-A, 1× USB-C, Klinke | 2× USB-A (Sicherheits-Stick + USB-Mikrofon), USB-C mit Laden, Klinke |
| **Funk** | WLAN 6, Bluetooth 5 | **Intel AX210/BE200** (WLAN 6E/7, Bluetooth 5.3) |
| **Bildschirm** | 14" Full HD, matt | 14" Full HD oder höher, matt, hell (≥ 300 cd/m²) |
| **Akku** | 6 Stunden | 8 Stunden und mehr |
| **Tastatur** | tastbare Markierungen auf F und J | dazu Beleuchtung, deutliche Druckpunkte |

**Warum der Prozessor weniger zählt als gedacht:** Parakeet erkennt auf dem
i7-8665U von 2019 zehn Sekunden Sprache in 0,73 s - vierzehnmal schneller als
gesprochen. Jeder aktuelle Mittelklasse-Prozessor mit AVX2 hat damit Reserve.
Einsteigerchips wie der Intel N100 (4 Kerne ohne Hyperthreading) dürften nach
Schätzung etwa halb so schnell sein - brauchbar, aber mit spürbar längerem
Laden und Warten; nicht gemessen.

### Linux-Fallstricke beim Kauf - unabhängig vom Hersteller

- **Eingebautes Mikrofon unter Debian 13 prüfen**, bevor ein Modell Referenz
  wird. Digitale Mikrofone hängen bei Intel am „Smart Sound"-DSP (SOF-Firmware),
  bei AMD am „ACP" - beides braucht passende Kernel- und Firmware-Einträge je
  Modell. Ohne funktionierendes Mikrofon ist DialOS nicht bedienbar.
- **Kein Nvidia-Grafikchip.** Bringt für DialOS nichts und macht Treiber,
  Standby und Akku schwieriger. **Belegt am 2026-11-24 auf dem T490:** Mit
  Kernel 6.12.118 stürzte der Treiber nouveau für die MX250 bei jedem Start
  ab, einmal blieb der Start hängen. Seitdem schaltet Schritt 3b
  (`scripts/dialos-nvidia-abschalten.sh`) eine NVIDIA-Zusatzkarte ab.
- **Firmware über LVFS/fwupd** - DialOS spielt Firmware-Updates damit ein
  (Schritt 13d). Lenovo ThinkPad, Dell Latitude und HP EliteBook sind dort gut
  vertreten, viele Consumer-Geräte kaum.
- **Aufgelöteter Speicher:** Viele aktuelle Geräte haben LPDDR5-Speicher fest
  verlötet. Dann **ab Werk 32 GB** bestellen - nachrüsten geht nicht.
- **Standby:** Neuere Geräte kennen nur „Modern Standby" (s2idle). DialOS
  schaltet Standby am Netz ohnehin ab (Schritt 11j); im Akkubetrieb vorher
  prüfen, dass das Gerät wieder aufwacht.

### Variante Intel

| | |
|---|---|
| Prozessor | Intel Core Ultra 5/7 (Serie 1 oder 2) oder Core i5/i7 ab 12. Generation (U/P) |
| Grafik | Intel Iris Xe / Arc integriert - AV1-Dekodierung ab 11. Generation |
| WLAN/Bluetooth | meist Intel ab Werk - unter Linux am zuverlässigsten |
| Mikrofon | über SOF-Firmware (`firmware-sof-signed`) - je Modell prüfen |
| Beispiele neu | Lenovo ThinkPad T14 (Intel), Dell Latitude 5450, HP EliteBook 840 |
| Beispiele gebraucht | ThinkPad T14 Gen 2/3 (Intel) - Nachfolger des T490; Gen 3 hat einen Steckplatz, 32 GB möglich |

### Variante AMD

AMD-Prozessoren der aktuellen Generationen sind für DialOS eine gleichwertige,
oft günstigere Alternative mit besserer Grafik und Akkulaufzeit.

| | |
|---|---|
| Prozessor | **AMD Ryzen 5/7 7640U/7840U** (Zen 4, „Phoenix"), **8640U/8840U** („Hawk Point") oder **Ryzen AI 5/7 PRO** (Zen 5); gebraucht auch Ryzen 5/7 PRO 6650U/6850U (Zen 3+) |
| Vorteil für die Spracherkennung | Zen 4/Zen 5 können zusätzlich **AVX-512** - die ONNX-Laufzeit hinter Parakeet nutzt das; schneller als AVX2 allein (nicht gemessen) |
| Grafik | Radeon 760M/780M (Zen 4) bzw. 880M/890M - **AV1-Dekodierung ab Ryzen 6000**; Ryzen 5 7530U (Zen 3) hat **keine** AV1-Dekodierung |
| Kernel | Debian 13 bringt Kernel 6.12 - Zen 3+/Zen 4 werden gut unterstützt; Ryzen AI 300 („Strix Point") ist jünger, vor dem Kauf prüfen |
| WLAN/Bluetooth | **häufig MediaTek MT7922 oder Qualcomm ab Werk** - läuft unter Linux, aber Bluetooth-Audio ist mit Intel verlässlicher. Wo möglich mit **Intel AX210** bestellen oder tauschen (M.2 2230) |
| Mikrofon | über AMD ACP (`snd_acp`/`snd_pci_ps`) - bei einzelnen Modellen fehlt der Eintrag im Kernel, dann bleibt das Mikrofon stumm: **vor der Festlegung unter Debian 13 prüfen** |
| Speicher | Zen-4-Geräte fast immer **LPDDR5 verlötet** - ab Werk 32 GB bestellen |
| NPU | wird von DialOS nicht genutzt (unter Linux für Parakeet/Vosk ohne Nutzen) - kein Kaufgrund |
| Beispiele neu | Lenovo ThinkPad T14 Gen 5 AMD (Ryzen 7 PRO 8840U), ThinkPad E14 Gen 6 AMD, HP EliteBook 845 G11 |
| Beispiele gebraucht | ThinkPad T14 Gen 3/4 AMD (Ryzen 5/7 PRO 6650U/7840U, 32 GB verlötet) |

**Gemeinsam für beide Varianten gilt:** Vor der Festlegung ein Gerät mit
Debian 13 durch die DialOS-Einrichtung laufen lassen und dabei gezielt
prüfen: eingebautes Mikrofon (Pegel, Echo-Unterdrückung), Bluetooth-Lautsprecher
(A2DP und Wiederaufwachen), Standby am Akku, Firmware über fwupd, und ein Diktat
über den Prüfstand. Erst das macht ein Modell zur Referenz.

## Zwei konkrete Kandidaten im Vergleich (2026-11-15)

Beim Konfigurieren des ersten Referenzgeräts standen zwei Lenovo-Angebote
nebeneinander. Der Vergleich steht hier, damit er nicht in einem halben
Jahr neu recherchiert werden muss.

| | **ThinkPad L14 Gen 6 AMD** | **ThinkPad E14 Gen 7 AMD** |
|---|---|---|
| Preis (Lenovo AT, 15.11.2026) | 1.661,21 € | 1.319,20 € |
| Prozessor der Angebote | Ryzen 5 PRO 215 (6 Kerne/12 Threads, AVX2) | Ryzen 7 249 |
| Arbeitsspeicher | 32 GB DDR5-5600 **SODIMM** | 32 GB DDR5-5600 **SODIMM** |
| **Mobilfunk (WWAN)** | **ja** – EM061K-GL oder EM160R-GL, Antennen verbaut | **„No support"** |
| Akku | 46,5 oder **57 Wh** | 48 oder **64 Wh** |
| Betriebssystem im Angebot | **ohne** | Windows 11 Pro |
| Mikrofon | Doppelmikrofon | **Array, 360°, Rauschunterdrückung** |
| Anschlüsse | | 2× USB-A, 2× USB-C, HDMI, **Ethernet** |
| SSD-Steckplätze | | **zwei** (M.2 2242 + 2280) |
| Garantie im Angebot | | 1 Jahr |

**Der Unterschied, auf den es ankommt, ist nicht der Preis, sondern das
WWAN.** Das E14 hat weder Steckplatz noch Antennen – die Spezifikation
führt ausdrücklich „WWAN: No support". Damit ist das Auslieferungsziel
aus [telefonie.md](telefonie.md), ein Gerät mit eingebauter SIM, auf
diesem Modell nicht erreichbar. Nicht nachrüstbar, nicht umgehbar.

Solange die Notruf-Frage offen ist (siehe telefonie.md), hält das **L14
beide Wege offen** und ist deshalb der sicherere Kauf – obwohl das E14
in Akku, Mikrofon-Array, Anschlüssen und Preis besser dasteht.

**Korrektur einer Annahme aus diesem Dokument:** Oben steht, man solle
„wo möglich mit Intel AX210 bestellen". Bei beiden Geräten geht das
nicht – **Lenovo bietet dort ausschließlich MediaTek und Realtek an**
(L14: MediaTek MT7925; E14: MediaTek MT7920/MT7925, Realtek
RTL8852/RTL8922). Der Rat gilt damit nur noch als **Tausch nach dem
Kauf**: Die Karte sitzt in einem M.2-2230-Steckplatz und lässt sich
wechseln. Wichtig ist das vor allem für Bluetooth-Audio, weil der
AIRHUG 01 das Referenz-Audiogerät ist.

## TUXEDO als Hersteller (2026-11-18)

Nach der Absage von Lenovo (siehe unten) ging eine Anfrage an TUXEDO
Computers, Augsburg. Dort ist Linux der Normalfall, nicht der Sonderfall –
das Argument „wir müssen erst prüfen, ob das Mikrofon unter Debian läuft"
trägt also nicht; dafür trägt ein anderes: TUXEDO pflegt Treiber selbst in
den Kernel ein.

**Geantwortet wurde am selben Tag, mit einem Angebot für eine Teststellung
über zwei Wochen.** Das ist nach drei Absagen (Lenovo Foundation, netidee,
Lenovo Österreich) das erste konkrete Angebot überhaupt.

### Der Befund, der die Gerätewahl bestimmt: Debian 13 hat Kernel 6.12

**Das ist der wichtigste Abschnitt dieses Dokuments für jeden künftigen
Gerätekauf.** Ein Gerät kann auf dem Papier alles erfüllen und trotzdem
unbrauchbar sein, weil der Kernel von Debian 13 seine Hardware noch nicht
kennt.

TUXEDO schreibt in der eigenen FAQ zum InfinityBook Pro 14 Gen10:
„we recommend version **6.17 or newer**, as many of our adjustments have
already been incorporated into the standard kernel". Konkret belegt sind
drei Folgen für Debian 13:

| Problem | Behoben ab Kernel |
|---|---|
| LAN-Chip Motorcomm **YT6801** – Treiber fehlt | **7.0+** – auf Debian 13 kein Ethernet ohne Handarbeit |
| Interne Tastatur tot nach dem Standby | **6.17** |
| Eingebautes Mikrofon über AMD **ACP7.0** | offen – Quirk-Tabelle pro Board, wuchs noch im Oktober 2026 |

**Der Mikrofon-Punkt ist derselbe wie bei Lenovo, nur belegt.** Auf
Geräten mit AMD Ryzen AI 300 („Strix Point", Zen 5, ACP7.0) bindet der
Legacy-ACP-Treiber, findet kein passendes Maschinenmodell
(`No matching ASoC machine driver found`) und das eingebaute Mikrofon
liefert Stille. Belegt für Framework 13 AMD, HP Omen 16, ASUS Zenbook S 16
und Dell 16S; Abhilfe ist jeweils ein **DMI-Quirk pro Board-ID** in
`sound/soc/amd/acp-config.c`. Kernel 6.12 ist die allererste Fassung mit
SOF-Unterstützung für ACP7.0, nicht eine ausgereifte – die Framework-
Dokumentation nennt „minimum 6.12, **recommended 6.14+, best = latest
stable**".

**Daraus die Regel:** „Ab welcher Kernel-Version läuft ACP?" ist die
falsche Frage. Es gibt keine Versionsnummer, ab der es allgemein geht –
es gibt nur eine Liste von Boards, die drinstehen. Für ein konkretes
Gerät gilt deshalb „geht" oder „geht nicht", und das muss **am Gerät**
geprüft werden.

### Der Ausweg im Konfigurator: Ryzen 7 H 255 ist Zen 4

TUXEDO bietet für das InfinityBook Pro 14 Gen10 neben den Ryzen-AI-300-
Modellen auch den **AMD Ryzen 7 H 255** an. Der ist **kein Zen 5, sondern
Zen 4 auf Hawk-Point-Silizium** (8 Kerne/16 Threads, Radeon 780M, kein
NPU) – also dieselbe Generation wie der 8840U, den dieses Dokument oben
ausdrücklich empfiehlt. Damit sitzt dort ein **ACP6x statt ACP7.0**, und
dessen Quirk-Tabelle ist zwei Jahre älter und voller. Gleiches Gehäuse,
gleicher 80-Wh-Akku, gleiches Display.

Zu beachten: Der H 255 ist ein H-Modell mit cTDP 35–54 W, nicht ein
U-Modell. Für DialOS ist das unkritisch, weil Rechenleistung ohnehin nicht
der Engpass ist (Parakeet arbeitet auf dem i7-8665U vierzehnmal schneller
als Echtzeit) – aber es darf nicht mit einem sparsamen U-Chip verwechselt
werden.

### Mobilfunk: bei TUXEDO gibt es kein 14-Zoll-Gerät mit LTE

Geprüft am 2026-11-18, und von TUXEDO für das 14-Zoll-Gerät schriftlich
bestätigt:

| Modell | Display | LTE im Konfigurator |
|---|---|---|
| **InfinityBook Pro 14 Gen10** | 14" | **nein** (schriftlich bestätigt) |
| **Aura 15 Gen4** | 15,6" | **ja** – Huawei ME936, ME906s, Rolling RW101R-GL |
| **BM15 Gen1** | 15,6" | **ja** – Rolling RW101R-GL |
| InfinityBook Pro 15 / Max 15 / Max 16, InfinityBook S 15, Stellaris 16 | 15,3"–16" | nein |

Das einzige 14-Zoll-Gerät mit LTE, das **InfinityFlex 14 Gen1**, ist
ausverkauft. Wer eine eingebaute SIM will, muss also 15,6 Zoll und 1,75 kg
nehmen.

**Zur Modulwahl, falls LTE gekauft wird:** Die **Huawei ME906s** steht in
TUXEDOs Vorkonfiguration, ist aber von 2015 (LTE Cat 4). Ihr Datenblatt
nennt VoLTE und CSFB – CSFB setzt jedoch ein 2G/3G-Netz voraus, und 3G ist
in Österreich abgeschaltet. Damit hängt Telefonie allein an VoLTE, bei
einem elf Jahre alten Modul. Die **Rolling RW101R-GL** (Cat 6, VoLTE im
Handbuch, MBIM für Linux) ist die bessere Wahl – mit dem Vorbehalt, dass
ihr Treibereintrag erst im September 2025 in den Kernel kam und für
Debian 13 geprüft gehört.

### Die beiden Kandidaten im Vergleich

| | **InfinityBook Pro 14 Gen10** | **Aura 15 Gen4** |
|---|---|---|
| Display | 14", 2880×1800, **500 cd/m²**, 120 Hz, matt | 15,6", FHD, >300 cd/m², 60 Hz, matt |
| Gewicht | **1,49 kg** | 1,75 kg |
| Akku | **80 Wh** | 49–50 Wh (gemessen 4 bis über 5 h) |
| Arbeitsspeicher | DDR5-5600, 2 Sockel, **max. 128 GB** | DDR4-3200, 2 Sockel, max. 64 GB |
| Prozessor | Ryzen AI 300 (Zen 5) **oder Ryzen 7 H 255 (Zen 4)** | Intel i5-1334U/1335U (Raptor Lake U) |
| WLAN | **Intel AX210 wählbar** | Intel AX211 ab Werk |
| USB | 3× USB-A, **2× USB-C** (einer USB4) | 3× USB-A, 1× USB-C |
| Geladen wird | **nur über USB-C** (150 W PD) | Netzteilbuchse **oder** USB-C-PD (ab 65 W; mitgeliefert 45 W) |
| Kartenleser | **SD in voller Größe** (bis UHS-II) | microSD |
| Tastatur | **ohne Nummernblock** | mit Nummernblock |
| **Mobilfunk** | **nein** | **ja** |
| **Debian 13 / Kernel 6.12** | **problematisch** (siehe oben) | **ausgereift** (Raptor Lake seit Jahren) |
| Plattform-Alter | 2026 | 2023 |

**Entschieden am 2026-11-18: das 14-Zoll-Gerät**, obwohl es kein LTE hat.
Vier Gründe, und alle vier zählen für die Nutzer, nicht für das Datenblatt:

1. **Akku 80 Wh gegen 49 Wh.** Wer den Bildschirm nicht sieht, liest den
   Ladestand nicht im Vorbeigehen ab, sondern erfährt ihn durch die
   Warnansage bei 25 %. Je kürzer die Laufzeit, desto häufiger endet eine
   Arbeit unfreiwillig.
2. **Tastatur ohne Nummernblock.** Buchstabenmitte gleich Gerätemitte. Wer
   sich über die Markierungen auf F und J orientiert, tastet bei einem
   15-Zöller mit Nummernblock eine andere Geometrie – und über Jahre
   Nachkauf stehen sonst Geräte mit zwei verschiedenen Geometrien beim
   gleichen Anwenderkreis.
3. **SD in voller Größe statt microSD.** Fühlbare Kante, greifbar statt
   mit dem Fingernagel herauszudrücken. Relevant, weil der
   Sicherheits-Datenträger (ein Stick mit `DIALOS-KEY` + `DIALOS-DATA`,
   siehe [sicherheit-datenschutz.md](sicherheit-datenschutz.md)) dauerhaft
   im Gerät steckt und vom Anwender ertastet wird.
4. **Nachkaufbarkeit.** Ausgeliefert wird ab 2027 und danach über Jahre.
   DDR5 und Zen 4/5 sind dann normale Ware; DDR4 mit Raptor Lake ist beim
   Vertriebsstart am Ende seines Lebenszyklus.

**Warum das fehlende LTE diese Entscheidung nicht umwirft:** Telefonie über
den Laptop ist nicht umgesetzt ([telefonie.md](telefonie.md) führt sie als
offen), und das Notruf-Argument – Mobilfunk geht ohne Vertrag und ohne
Internet – gilt genauso für das Mobiltelefon, auf dem DialOS Mobil läuft.
Ist das Telefon das Telefon, muss der Laptop keines sein. Ein Gerät wegen
einer ungebauten Funktion zu wählen und dafür Akku, Gewicht, Tastatur und
Lebensdauer zu verschlechtern, ist der falsche Tausch. Für später bleibt
der Weg über ein externes Modem offen (siehe telefonie.md).

**Beantwortet am 2026-11-19 – das Mikrofon hängt am HDA-Codec, nicht am
ACP.** TUXEDO schriftlich: „Das Mikrofon liegt am HDA Codec an und zwar
an einem Conexant SN6140." Damit ist das ganze ACP7.0-Risiko für dieses
Gerät **gegenstandslos**: kein board-spezifischer Quirk, kein Warten auf
Kernel 6.17, kein DMIC-Pfad. Das war die Frage, an der die Gerätewahl
hing.

**Entwarnung ist das aber nur zur Hälfte, und der Rest gehört in den
Testplan.** Zum Conexant SN6140 sind zwei Fehlerbilder dokumentiert, die
beide genau unsere Zielgruppe treffen:

| Befund | Folge für DialOS |
|---|---|
| Nach Suspend/Resume landen Audio Function Group und Widgets gelegentlich in **D3** | Das interne Mikrofon nimmt **digitale Stille** auf, der interne Lautsprecher bleibt tot – also stumme Sprachsteuerung ohne Fehlermeldung |
| Beim **Kaltstart** meldet ALSA UCM `EBUSY`, weil der Codec länger zur Initialisierung braucht als der Treiber erlaubt; PipeWire fällt auf **Dummy-Ausgabe** zurück | Kein Ton und kein Mikrofon nach dem Einschalten. Debian-Bug **#1135354**, gemeldet gegen Kernel **7.0.3+deb14** – in Debian 14 also noch offen |

Dazu: Der Patch „ALSA: hda: conexant: Remove mic bias threshold override"
ließ sich **nicht** auf 6.12-stable anwenden.

**Trotzdem ist die Lage deutlich besser als beim ACP.** Dort fehlt ein
Board-Eintrag, und ohne den geht gar nichts. Hier existiert der Treiber
(`snd_hda_codec_conexant`) und wird aktiv gepflegt – er hat benannte
Macken. Ein Teil der Berichte stammt außerdem von Lenovo-ThinkPads mit
einem ThinkPad-eigenen Subsystem-ID-Problem (`17aa:0000` statt der
echten ID, deshalb greift der Fixup nicht), das für TUXEDO nicht gelten
muss.

**Konsequenz für den Test: Die Suspend-Probe ist der erste Prüfpunkt,
nicht einer von vielen.** Mikrofon aufnehmen lassen, Gerät in den
Standby, aufwecken, erneut aufnehmen – und zwar auf die Aufnahme sehen,
nicht auf die Meldung „Gerät vorhanden". Dasselbe nach einem echten
Kaltstart. Das ist die Regel „keiner Zustandsmeldung glauben, wenn sich
das Ergebnis messen lässt" (siehe CLAUDE.md), angewandt auf diesen Codec.

**Kein externes LTE-Modul von TUXEDO** (Antwort vom 2026-11-19): „Da wir
keine externe LTE Geräte getestet haben, können wir leider auch keine
Empfehlen." Der Weg über ein externes Modem bleibt also eigene Arbeit,
siehe [telefonie.md](telefonie.md).

**Zur CPU-Wahl, ebenfalls beantwortet:** Zwischen Ryzen 7 H 255 (Zen 4)
und Ryzen AI 7 350 (Zen 5) macht es nach TUXEDOs Einschätzung „rein
theoretisch keinen Unterschied"; die stärkeren CPUs geben nur mehr
Reserven. Da das Mikrofon am HDA hängt, entfällt das Argument für Zen 4
ohnehin – es stützte sich allein auf die ältere ACP-Generation.

> **ABGESAGT AM 2026-11-28.** Das Gerät kommt nicht. Gescheitert ist es
> nicht am Gerät, sondern an der **Vorkasse**: Der Verein hätte 1.889,75 €
> sofort überweisen müssen, das Notebook wäre Ende Januar gekommen, und im
> Rückgabefall käme das Geld noch später zurück – rund zwei Monate
> gebundenes Kapital für einen Verein ohne laufende Einnahmen. Stephan hat
> deshalb abgesagt; **TUXEDO hat die Stornierung am 2026-11-28 bestätigt**,
> es steht also kein Auftrag mehr offen und keine Zahlung aus.
>
> **Der Abschnitt bleibt trotzdem stehen, weil das meiste davon weiter
> gilt:** die geprüfte Konfiguration, die Auskunft zum HDA-Codec, die
> SN6140-Fehlerbilder als Testplan und die Bedingungen rund um WebFAI.
> Beim nächsten Anlauf muss das nicht neu erfragt werden.
>
> **Und eine Unterscheidung, die für künftige Anfragen zählt:** Das ist der
> vierte gescheiterte Versuch, aber der erste, der **nicht an der
> Rechtsform** liegt. Als Privatperson kam das Projekt bei Lenovo
> Foundation, netidee und Lenovo Österreich gar nicht erst ins Gespräch.
> Als Verein bekommt es Angebote und verhandelt Bedingungen – es fehlt nur
> das Geld. Die Tür ist offen, die Kasse ist leer.

**Angebot angenommen am 2026-11-26** (Referenz **1126064710**,
Art.-Nr. 10900242). Verbindlicher Stand:

| | |
|---|---|
| Display | Omnia 3K (2880×1800), 16:10, 120 Hz, 500 nits |
| Speicher | 32 GB DDR5-5600 (2× 16 GB ADATA SO-DIMM, **gesockelt**) |
| Prozessor | **Ryzen AI 7 350** (8 Kerne/16 Threads, bis 5,0 GHz) |
| SSD | 1 TB Kingston NV3 (PCIe 4.0); zweiter M.2-Platz frei |
| WLAN | **Intel Wi-Fi 6E AX210** (2,4/5/**6 GHz**, Bluetooth 5.3) |
| Tastatur | deutsch (DE-DE), beleuchtet, TUX-Super-Taste |
| Zubehör | **USB-C-Magnet-Adapter 240 W** |
| Garantie | 2 Jahre (Teile, Arbeitszeit, Versand) |
| **Preis** | **1.889,75 € brutto** (netto 1.574,79 € + 314,96 € USt.), Versand 0 € |
| Liefertermin | als Auftragszeile vermerkt: „Lieferung soll Ende Januar 2027 erfolgen" |
| Zahlung | **Vorkasse vor Produktionsbeginn**, Rechnung erst mit dem Versand |

**Zwei Dinge mussten erst korrigiert werden, und eine davon wäre teuer
geworden.** Das erste Angebot vom 2026-11-26 führte **MediaTek RZ616**
statt des vereinbarten Intel AX210 – also genau die Karte, deren Fehlen
bei Lenovo ein Argument gegen jene Geräte war, und das bei einem Projekt,
dessen Referenz-Audiogerät ein Bluetooth-Headset ist. Außerdem fehlte der
Liefertermin völlig; angenommen hätte das bedeutet, das Gerät kommt im
Dezember und die 14-Tage-Frist läuft, bevor der Test beginnen kann. Beides
wurde auf Nachfrage am selben Tag berichtigt, der WLAN-Tausch sogar
preisneutral und in der besseren 6E-Variante.

**Gezahlt wird vorab – geklärt am 2026-11-26.** Kurzzeitig standen zwei
Lesarten nebeneinander: Das Angebot nennt „Vorkasse-Überweisung", eine
frühere Mail klang dagegen danach, erst beim Behalten werde abgerechnet.
TUXEDO hat es eindeutig beantwortet: „Bitte bedenken Sie, dass Sie die
Teststellung vorab per Vorkasse bezahlen. … **Wir können erst mit der
Produktion beginnen, wenn wir die Zahlung erhalten haben.**" Bei einer
Rückgabe wird der Kaufpreis erstattet.

**Der Ablauf, in dieser Reihenfolge:**

1. Bestellung auslösen → **Eingangsbestätigung mit Bankverbindung**
2. **1.889,75 € überweisen** – vorher wird nicht produziert
3. Fertigung, ein bis drei Wochen
4. Versand Ende Januar 2027, **Rechnung erst mit dem Versand** per Mail
5. 14 Tage ab physischer Übergabe; bei Rückgabe Kaufpreis zurück

**Das bedeutet Kapitalbindung, und die gehört in die Planung:** Der Verein
finanziert vor. Zahlt er im Dezember und gibt das Gerät zurück, ist das
Geld rund drei Monate gebunden. Deshalb wurde am 2026-11-26 angefragt, ob
die Überweisung **Anfang Januar** genügt – rechnerisch reicht das für
einen Liefertermin Ende Januar, und es spart einen Monat.

**Zum Preis – meine Vermutung war falsch.** Hier stand, die 121,01 €
Differenz zu den am 2026-11-25 genannten 1.768,74 € gingen auf den
USB-C-Magnet-Adapter zurück. Das stimmt nicht. TUXEDO am 2026-11-26: Die
Differenz entsteht durch **Preiserhöhungen bei RAM und SSD**. Benno
Bradler hatte am 2026-11-18 den tagesaktuellen Shop-Preis genannt;
dazwischen sind die Bauteile teurer geworden. Der Magnet-Adapter steht
weiter in der Konfiguration, ist aber nicht die Ursache.

Er wird trotzdem behalten, und der Grund gehört zur Zielgruppe: Ein
magnetisch lösendes Ladekabel reißt das Gerät nicht vom Tisch, wenn jemand
hängenbleibt – und wer das Kabel nicht sieht, bleibt häufiger hängen. Das
InfinityBook lädt ausschließlich über USB-C, der Port wird also täglich
benutzt.

**Statt einer Leihstellung: Kauf mit verlängerter Rückgabemöglichkeit.**
TUXEDO am 2026-11-19: „Bei so einer langen Testzeit würden wir die
Möglichkeit einräumen, Kauf mit verlängerter Rückgabemöglichkeit, müssten
wir jedoch noch intern genau besprechen." **Achtung auf die Terminfalle:**
Lieferbar wäre noch im Dezember, getestet wird ab Ende Januar – zählt die
Frist ab Lieferung, sind sechs Wochen davon vorbei, bevor der Test
beginnt. Am 2026-11-19 deshalb nachgefragt, ob die Auslieferung nach
hinten gelegt oder die Frist später begonnen werden kann.

**Teststellung: 14 Tage, Bedingungen endgültig am 2026-11-25.**
Angefragt waren vier bis acht Wochen ab Ende Januar 2027, begründet damit,
dass die gefährlichen Fehler sich erst im Alltagsbetrieb zeigen. TUXEDO hat
intern Rücksprache gehalten und bietet **14 Tage ab Empfang** – im Kern
also das normale Widerrufsrecht. Entschieden wurde, das anzunehmen, und
zwar aus einem Grund, der die ursprüngliche Begründung überholt: **Seit
die Mikrofonfrage beantwortet ist, weiß das Projekt, worauf es schauen
muss.** Suspend-Probe und Kaltstart sind Prüfungen von je einer Stunde,
die man an einem Tag zwanzigmal wiederholen kann – keine
Langzeitbeobachtung. Was wirklich Wochen braucht (Alltagsbetrieb,
Firmware, Dokumentation), findet nach dem Kauf statt; die Rückgabe sichert
nur den einen Fall „Mikrofon läuft nicht" ab.

**Die Bedingungen im Einzelnen** (Franziska Waldbauer, Inside Sales,
2026-11-25):

| Punkt | Regelung |
|---|---|
| Frist | **14 Tage ab Empfang** des Geräts |
| Rückmeldung | muss **innerhalb** der Frist erfolgen; ohne Rückmeldung gilt das Gerät als gekauft |
| Grund | muss **nicht** genannt werden |
| Zustand | vollständig, voll funktionsfähig, einwandfrei |
| **Fremde Distribution** | **ausdrücklich erlaubt** – Debian darf installiert werden |
| **Vor der Rücksendung** | **TUXEDO OS mit dem WebFAI-Stick wiederherstellen** |
| Rückversand | vorfrankiertes Etikett kommt von TUXEDO |
| Liefertermin | erst ca. zwei Tage vorher bekannt, über die Sendungsverfolgung |

**Zwei Fallen, die in der Zeitplanung stecken.** Erstens kostet die
WebFAI-Rücksetzung samt Verpacken rund einen Tag – nutzbar sind also eher
zwölf als vierzehn Tage, und die Rücksetzung gehört nicht auf den letzten.
Zweitens braucht **WebFAI ein Netzwerkkabel, über WLAN läuft es nicht**;
der WebFAI-Stick liegt dem Gerät bei (Lieferumfang: Notebook, Netzteil,
Akku, Handbuch, WebFAI-Stick, Schrauben), der RJ45-Port sitzt hinten
(1 Gbit, Motorcomm YT6801). Kabel sind seit 2026-11-25 vorhanden.

Daraus ergibt sich nebenbei eine Merkwürdigkeit, die man kennen sollte:
**Unter WebFAI läuft das Ethernet, unter DialOS nicht** – Debian 13 bringt
Kernel 6.12, der YT6801-Treiber kommt erst mit 7.0. Für den Test heißt das
WLAN über den AX210, für die Rücksetzung das Kabel.

**Beantwortet am 2026-11-26:** Die Frist **beginnt am Tag der physischen
Übergabe** – maßgeblich ist der Eintrag in der Sendungsverfolgung, wann
der Zusteller das Paket übergeben hat; nicht der Versand und nicht eine
Benachrichtigungskarte. Zusammen mit „innerhalb der 14 Tage benötigen wir
eine Rückmeldung" heißt das: **die Rückmeldung muss in der Frist liegen,
das Paket darf später eintreffen.** Das ist die angenehmere der beiden
Varianten.

**Ablauf bis zur Bestellung** (Stand 2026-11-26): TUXEDO erstellt
zunächst ein **Angebot**, das angenommen werden muss – die Teststellung
ist also zugesagt, aber noch nicht bestellt. Dafür verlangt TUXEDO ein
**Kundenkonto** auf der Website. Angebot und Rechnung sollten auf den
Verein offen.digital lauten (ZVR 1324338730), nicht auf eine
Privatperson: Der Verein finanziert vor, und bei Garantie oder
Rückabwicklung spart ein korrekter Rechnungsempfänger Reibung. Eine
UID-Nummer gibt es nicht, der Verein ist nicht unternehmerisch tätig –
es bleibt beim Bruttopreis mit österreichischer Umsatzsteuer.

**Gewünschte Konfiguration** (angefragt 2026-11-18): Ryzen AI 7 350 oder
Ryzen 7 H 255 (je nach TUXEDOs Einschätzung zum Kernel), 32 GB DDR5-5600
als 2× 16 GB gesteckt, 1 TB NVMe, **Intel Wi-Fi 6 AX210**, Tastatur
deutsch ISO beleuchtet, Betriebssystem nachrangig (Debian 13 wird selbst
installiert).

## Referenz-Audiogerät (festgelegt 2026-08-16)

**AIRHUG 01** – Bluetooth-Headset, gleichzeitig Lautsprecher und
Mikrofon. Damit ist der wichtigste offene Hardware-Punkt entschieden:
Die Sprachsteuerung wird gegen dieses Gerät entwickelt und justiert.

Technische Eckdaten, ausgelesen am Referenzgerät:

| | |
|---|---|
| Bluetooth-Name | `AIRHUG 01` |
| Geräteklasse | `0x00240404` (Audio/Headset) |
| Profile | **A2DP** (Audio Sink) und **HFP** (Handsfree) |
| Akku-Meldung | über UPower, taucht in der Start-Ansage auf |

**Der entscheidende Punkt für die Sprachsteuerung:** Das Gerät kann
A2DP und HFP nicht gleichzeitig. A2DP liefert gute Wiedergabe, hat aber
keinen Mikrofonkanal; HFP bringt das Mikrofon, senkt dafür die
Wiedergabequalität deutlich. Deshalb schaltet
[`dialos-start-ansage.py`](../iso-build/config/includes.chroot/usr/local/bin/dialos-start-ansage.py)
vor einer Aufnahme auf `headset-head-unit` und danach zurück auf
`a2dp-sink` – dieser Profilwechsel ist keine Eigenart des Codes, sondern
eine Eigenschaft der Bluetooth-Profile selbst und wird bei jedem
vergleichbaren Headset nötig sein.

Warum ein Headset und nicht das eingebaute Laptop-Mikrofon: Der
Vergleichstest fiel eindeutig aus (siehe
[offene-punkte.md](offene-punkte.md), Abschnitt "Sprachsteuerung"). Das
eingebaute Mikrofon bleibt als noch nicht umgesetzter Rückfall gedacht.

**Überholt seit 2026-08-17 (Audio-Festlegung, Stephan):** Der AIRHUG dient
nur noch der **Ausgabe** (A2DP). **Eingabe ist immer das eingebaute
Mikrofon** - die Sprachdienste nehmen es über die Echo-Quelle
`dialos_mikrofon_ohne_echo`, die selbst am eingebauten Mikrofon hängt. Das
Umschalten auf HFP (`headset-head-unit`) oben passiert nur noch im
**Rückfall**, wenn ein Gerät gar kein eingebautes Mikrofon hat. Gründe: Das
Zurückschalten auf A2DP ist am 2026-08-17 dreimal hängengeblieben, die
Echo-Unterdrückung gibt es nur auf dem eingebauten Weg, und der
Vergleichstest lief unter 60 dB Übersteuerung des eingebauten Mikrofons
(Einzelheiten weiter unten unter „Was bleibt" und in
[offene-punkte.md](offene-punkte.md)). Für andere Programme bleibt das rohe
eingebaute Mikrofon bewusst das Standard-Mikrofon (Firefox/Jitsi filtern
Echo selbst; Stephans Entscheidung vom 2026-09-25). Der Absatz oben bleibt
als Stand vom 2026-08-16 stehen.

**Zwingende Regel (Stephan, 2026-08-16): Der Rückfall auf die
eingebauten Lautsprecher und das eingebaute Mikrofon muss immer
gewährleistet sein.** Ein ausgeschaltetes, leeres oder nicht verbundenes
Headset darf DialOS nie stumm oder taub machen - für einen blinden Nutzer
wäre genau das der Totalausfall, weil er gar nicht bemerkt, dass das
Headset aus ist. Stand der Umsetzung und was daran noch offen ist: siehe
[offene-punkte.md](offene-punkte.md).

**Noch zu klären:** ob das Gerät seine eigenen Firmware-Ansagen
("verbunden", Akku-Warnung) auf Deutsch ausgibt. Über die
Bluetooth-Standardprofile lässt sich das nicht fernsteuern, es ist rein
geräteabhängig – bei einem System für blinde Nutzer aber nicht
nebensächlich, weil diese Ansagen der Nutzer zwangsläufig mithört.

## Reichweite und Tasten: warum ein Gerät nicht reicht

**Erkannt am 2026-08-17 durch Stephans Frage:** Der Laptop steht auf dem
Schreibtisch, der Bluetooth-Lautsprecher auf dem Wohnzimmertisch und
spielt Radio - wie ändert der Nutzer von dort die Lautstärke? Über das
eingebaute Mikrofon des Laptops gar nicht.

Das ist keine Feinheit, sondern trifft den vorgesehenen Regelfall.
Daraus folgt die Anforderung: **Das Eingabegerät muss dort sein, wo der
Nutzer ist. Das Ausgabegerät darf überall stehen.**

### Was der AIRHUG 01 kann - und was nicht

| | |
|---|---|
| A2DP (gute Wiedergabe) | `sources: 0` - **kein Mikrofon** |
| HFP (Mikrofon verfügbar) | Wiedergabe fällt auf 1 Kanal / 16000 Hz |
| Tasten am Gerät | erreichen den Laptop **nicht** |
| Lautstärketasten am Gerät | melden sich **nicht** am Rechner |
| Lautstärke **vom Rechner** setzen | funktioniert (2026-08-17 zweimal geprüft, zuletzt mit dem Gerät auf 100 %) |

Die ersten beiden Zeilen sind eine Eigenschaft von Bluetooth, keine
Konfigurationsfrage: Das Gerät kann nicht gleichzeitig gut klingen und
zuhören.

Die dritte und vierte Zeile sind am 2026-08-17 gemessen worden, auf zwei
**getrennten Wegen**, weil der erste allein nichts bewiesen hätte:

- **Tastencodes** (`/dev/input`): Der AIRHUG meldet sich als
  Eingabegerät („AIRHUG 01 (AVRCP)") und der Kernel führt Medientasten
  für ihn auf - gedrückt kommt aber **nichts** an, auch nicht während
  Audio läuft. In drei Durchgängen geprüft; die ersten beiden waren
  wertlos (einmal ging die Ausgabe im Puffer verloren, einmal scheiterte
  die Wiedergabe unter `sudo` an der PipeWire-Sitzung).
- **AVRCP-Lautstärke** (Senken-Lautstärke in PipeWire): Ein Lautsprecher
  kann seine Lautstärketasten auch auf diesem ganz anderen Kanal
  schicken, den ein Tastenleser prinzipiell nie sieht. Auch dort kommt
  nichts an - Stephans Beobachtung: „Die Lautstärke wird nur am Gerät
  gesteuert, ist aber nicht mit der Lautstärke von GNOME gekoppelt."

**Damit fällt die naheliegende Lösung aus**, per Tastendruck am
Lautsprecher kurz auf HFP zu schalten, zuzuhören und zurückzuschalten.

### Die Entkopplung gilt nur in EINE Richtung

**Richtigstellung vom 2026-08-17.** Hier stand zunächst, DialOS könne den
Lautsprecher überhaupt nicht regeln. Das war zu weit gegriffen und beruhte
darauf, dass ich „nicht gekoppelt" nicht nach Richtung getrennt hatte.
Nachgemessen im Hörvergleich:

- **Rechner → Gerät: funktioniert.** Bei 10 % gegen 100 % ist der
  Unterschied unüberhörbar. Ein Sprachbefehl „mach lauter" ist also
  umsetzbar. **Zweimal geprüft**, beim zweiten Mal mit dem Gerät
  ausdrücklich auf 100 % und im Wechsel leise-laut-leise-laut - der
  erste Durchgang hätte sonst daran leiden können, dass das Gerät selbst
  leise stand.
- **Gerät → Rechner: funktioniert nicht.** Drückt jemand am AIRHUG Plus
  oder Minus, erfährt der Rechner nichts davon. **Am 2026-08-17 in drei
  Bedingungen nachgeprüft**, weil eine Beobachtung dem zu widersprechen
  schien (die Senke stand plötzlich auf 70 %): Tastendruck ohne Ton,
  Start einer Wiedergabe, und Tastendruck **während** laufender
  Wiedergabe - der Wert blieb jedes Mal unverändert. Die 70 % bleiben
  unerklärt, siehe [../TODO.md](../TODO.md).

### Wie die Lautstärke wirklich übertragen wird (gemessen 2026-08-17)

Das ist wichtiger als es klingt, weil die naheliegende Annahme falsch
ist - und mich zu einer Empfehlung verleitet hat, die ich zurücknehmen
musste:

| Weg | Was passiert | Wirkt es? |
|---|---|---|
| Senken-Lautstärke (GNOME-Regler, `pactl`) | Wert geht **per AVRCP ans Gerät**, das Signal bleibt unverändert | ja, hörbar |
| Dämpfung im Signal (sox, `paplay --volume`) | Signal verlässt den Laptop korrekt gedämpft | **nein** - der AIRHUG rechnet es weg |

Nachgewiesen am Monitor der Bluetooth-Senke, also an dem, was den Laptop
verlässt: Halbe Amplitude in der Datei ergibt dort **0,071559** gegen
**0,143117**, genau Faktor 0,5000. Senke auf 100 % gegen Senke auf 30 %
dagegen **beide Male 0,143117**, auf die letzte Stelle identisch. Die
Senken-Lautstärke wird also gar nicht ins Signal gerechnet, sondern dem
Gerät befohlen. Am eingebauten Lautsprecher ist die Dämpfung im Signal
umgekehrt hörbar (im Hörvergleich bestätigt).

**Zwei Folgerungen:**

- `bluez5.enable-hw-volume = false` wäre ein Fehler, obwohl es auf dem
  Papier genau das täte, was man will (Gerät bleibt auf 100 %, OS regelt).
  DialOS würde danach auf dem Weg dämpfen, der beim AIRHUG nichts
  bewirkt - es gäbe **überhaupt keine** Lautstärkeregelung mehr.
- „Ansagen leiser als Musik" ist am AIRHUG nicht erreichbar, weil dort
  nur die Geräte-Lautstärke wirkt und die für alles gilt. Ein
  AVRCP-Befehl kostet gemessen 19-36 ms, ein kurzes Absenken während der
  Ansage wäre also bezahlbar - Entscheidung offen, siehe `TODO.md`.

Was daraus praktisch folgt: DialOS kann die Lautstärke steuern, aber es
**weiß nicht, wo sie steht**, wenn jemand am Gerät gedreht hat. Hat der
Nutzer den AIRHUG am Rad heruntergedreht, hilft „mach lauter" nur, wenn
die Software-Lautstärke noch Spielraum hat - steht sie schon auf 100 %,
bleibt es leise, und die Ursache liegt außerhalb des Systems. Ein
Restrisiko, aber kein Ausschlusskriterium.

### Was bleibt

- **Zwei Geräte:** ein Mikrofon, das dauerhaft in HFP beim Nutzer bleibt,
  und getrennt davon der Lautsprecher in A2DP. Löst die Reichweite und
  die Qualität, kostet ein Gerät mehr zum Laden und Koppeln.
- **Anderer Lautsprecher**, dessen Tasten und Lautstärke den Rechner
  erreichen. Das ist eine Geräte-Eigenschaft, keine Bluetooth-Grenze -
  andere Freisprecheinrichtungen können beides.
- **Nur eingebautes Mikrofon** und die Auflage, dass der Laptop im selben
  Raum steht. Widerspricht dem Regelfall.

**Entschieden am 2026-08-17 (Stephan): vorerst die dritte Variante -
Eingabe immer das eingebaute Mikrofon**, Ausgabe der
Bluetooth-Lautsprecher solange er wirklich abspielt, sonst die
eingebauten. Externe Mikrofone werden erst zum Schluss wieder
betrachtet.

Das ist ausdrücklich **keine Notlösung**, sondern löst zwei Probleme mit,
die sonst eigens zu lösen wären:

1. **Die A2DP/HFP-Zwangswahl entfällt.** Solange DialOS nie ein
   Bluetooth-Mikrofon öffnet, kann das Gerät nicht in Telefonqualität
   rutschen. Diese Falle hat bisher die Tonqualität der Videoaufnahme
   gekostet und steckt in mehreren offenen Punkten - sie ist jetzt nicht
   gelöst, sondern unberührt.
2. **Ein abschaltbares Mikrofon ist ein Risiko für die ganze
   Tonausgabe.** Hängt die Echo-Unterdrückung daran, nimmt sein Ausfall
   alles mit - am 2026-08-17 genau so passiert, Details in
   `Debian-zu-DialOS.md`, Schritt 11f. Ein eingebautes Mikrofon kann man
   nicht ausschalten.

Der Preis ist die Reichweite: Sprachsteuerung nur am Laptop. Genau
deshalb bleibt die Suche nach einem externen Mikrofon auf der Liste, nur
eben nicht als Voraussetzung für alles andere.

## Zwei Geräte statt einem (Entscheidung 2026-08-17)

Aus den Messungen weiter oben folgt: Ein einzelnes Bluetooth-Gerät kann
nicht beides. Stephans Entscheidung ist deshalb ein **Paar**:

| Aufgabe | Gerät | Weg |
|---|---|---|
| Sprachausgabe, Musik, Radio | AIRHUG 01, bleibt | Bluetooth A2DP |
| Spracheingabe | Funkmikrofon mit USB-Empfänger | USB Audio Class |

**Warum kein zweites Bluetooth-Gerät:** Das brächte die HFP-Falle zurück,
die den ganzen Vormittag des 2026-08-17 gekostet hat. Ein Funkmikrofon
mit USB-Empfänger meldet sich dagegen als gewöhnliche USB-Soundkarte -
kein Profil, kein A2DP/HFP-Konflikt, keine Kopplung, und der Lautsprecher
bleibt völlig unangetastet.

### Anforderungen an das Mikrofon

- **Kein Akku im Dauerbetrieb**, oder wenigstens Betrieb am Netzteil.
  Das ist die härteste Anforderung, und sie stammt aus der Zielgruppe:
  Ein leerer Sender macht das System **taub**, und ein blinder Nutzer
  findet die Ursache nicht - sie liegt außerhalb des Systems. Dieselbe
  Sorte Fehler wie die entkoppelte Gerätelautstärke.
- **USB Audio Class**, damit es unter Linux ohne Treiber läuft.
- Reichweite über eine Wohnung, also mindestens 15-20 m durch Wände.

### Bluetooth oder USB? Zu prüfen, nicht entschieden

**Stand 2026-08-17.** Zuerst war USB gesetzt, weil es die HFP-Falle
umgeht. Stephans Einwand hat einen Punkt aufgedeckt, der dagegensteht -
und ausgerechnet die härteste Anforderung von oben betrifft:

| | Bluetooth-Mikrofon | USB-Funkmikrofon |
|---|---|---|
| **Akkustand sichtbar** | **ja**, über BlueZ - die Start-Ansage liest ihn heute schon vor und könnte warnen | **nein**, der Empfänger ist nur eine Soundkarte |
| Störung der Musik | **Risiko**: dauerhaft offenes HFP belegt fortlaufend Funkzeit auf demselben Adapter, über den der AIRHUG spielt | keine gemeinsame Zeitplanung, weil am Bluetooth-Stack vorbei |
| Profil-Konflikt | betrifft nur das Mikrofon-Gerät selbst, nicht den Lautsprecher | gar keiner |

Der Unterschied ist also nicht „gut gegen schlecht", sondern **welchen
Fehler man lieber hätte**: ein Mikrofon, das unbemerkt leer wird, oder
Radio, das während des Zuhörens stottern könnte.

Dass A2DP bei gleichzeitig offener SCO-Verbindung einbricht, ist ein
bekanntes Problem und hängt vom Adapter ab - **das lässt sich nur am
Gerät klären, nicht durch Nachlesen.**

**Vorgehen (Stephan, 2026-08-17):** Zuerst ein **preiswertes
Bluetooth-Mikrofon zum Ausprobieren** - koppeln, Radio laufen lassen,
zuhören lassen, hinhören ob es stottert. Fällt der Test gut aus, ist es
die bessere Lösung, weil der Akkustand sichtbar bleibt. Fällt er schlecht
aus, weiß man es für 30 Euro statt für 150, und USB ist die
Rückfallebene.

**Unabhängig davon zu bauen:** Der Sprachdienst misst ohnehin laufend den
Pegel. Kommt über Minuten hinweg **gar nichts** an, obwohl die Quelle da
ist, kann er das ansagen („Ich höre nichts mehr vom Mikrofon"). Das
ersetzt keine Akkuanzeige, fängt aber genau den Ausfall ab, der den
Nutzer sonst ratlos zurückließe - und wirkt bei beiden Bauarten.

### Der USB-Weg ist auf diesem Gerät bewiesen (2026-08-17)

Die offene Frage „erscheint ein Funkmikrofon mit USB-Empfänger unter
Linux als Soundkarte?" ist beantwortet - mit Hardware, die Stephan schon
besaß: einem **TeckNet TK-HS005** Headset mit 2,4-GHz-USB-Dongle.

| | |
|---|---|
| USB-Kennung | `10d6:dd00` |
| Hersteller **laut Gerät** | „Generic" |
| Produkt laut Gerät | `TK-HS005-PHONE` |
| Marke | **TeckNet** - nur aufgedruckt, nicht im Deskriptor |
| Chipsatz | Actions Semiconductor |

Eingesteckt meldet es sich ohne Treiber und ohne Kopplung als
Soundkarte - und, entscheidend, mit einem Profil, das **Ausgabe und
Eingabe gleichzeitig** führt:

```
output:analog-stereo+input:mono-fallback   (sinks: 1, sources: 1)
```

Genau das kann Bluetooth nicht: Beim AIRHUG hat jedes A2DP-Profil
`sources: 0`, man muss zwischen gutem Klang und Mikrofon wählen. Beim
USB-Gerät gibt es diese Wahl nicht, weil sie nicht nötig ist. Und es
belegt keine Funkzeit auf dem Bluetooth-Adapter - das Risiko
„Musik stottert" entfällt beim USB-Weg vollständig.

**Was das Gerät nicht taugt:** als Referenz-Hardware. Der Hersteller
steht nirgends im Deskriptor, „Actions Semiconductor" ist nur der
Chiplieferant, und derselbe Chip im selben Gehäuse wird unter beliebig
vielen Markennamen verkauft. Ein Gerät, das man über Jahre nachkaufen
können muss, sollte identifizierbar sein. Als **Beweis, dass der Weg
funktioniert**, hat es seinen Zweck erfüllt.

### Geprüft und verworfen: Godox Cube-SC Kit2 (2026-08-17)

2,4-GHz-Funkmikrofon mit USB-C-Empfänger, rund 60-80 €. Auf Stephans
Vorschlag geprüft.

**Was dafür sprach:** Der Empfänger unterstützt ausdrücklich **UAC** und
ist für den PC-Einsatz vorgesehen - beste Voraussetzung, dass er unter
Linux ohne Treiber läuft. 300 m Reichweite, 48 kHz/24 Bit,
Rauschunterdrückung, zwei Sender im Set, deutlich günstiger als der
Lark M2.

**Warum es trotzdem ausscheidet:** Die Sender laden **ausschließlich über
Kontakte im Ladecase** - keine eigene Ladebuchse. Damit ist
Dauerbetrieb am Netzteil ausgeschlossen; nach 8-10 Stunden muss der
Sender ins Case, und das System ist so lange taub. Das ist genau die
Anforderung, die weiter oben als härteste bestimmt wurde.

Dazu: **Der Akkustand ist für DialOS unsichtbar.** Godox zeigt ihn in
einer Handy-App - die es unter Linux nicht gibt und die ein blinder
Nutzer ohnehin nicht bedienen könnte.

**Wofür es trotzdem taugt:** als **Testgerät für den USB-Weg**. Es
beantwortet für wenig Geld, ob ein 2,4-GHz-Mikrofon unter Linux als
Soundkarte erscheint und wie die Erkennung damit klappt. Nur die
Akkufrage lässt es offen - und die beantwortet der Bluetooth-Test
besser.

**Eine Sache könnte es retten**, die sich aus keiner Beschreibung ergibt:
ob der Sender **im geöffneten Case betrieben** werden kann, also dauerhaft
gedockt und geladen. Wäre das so, wäre es die gesuchte Netzteil-Lösung.
Frage an den Händler oder Fall fürs Rückgaberecht.

*(Die Laufzeitangaben widersprechen sich zwischen den Händlern: mal 8,
mal 10 Stunden je Sender; „30 Stunden" bezieht sich immer auf das
Ladecase. Am Kern ändert das nichts.)*

### Kandidaten für die USB-Rückfallebene

- **[Hollyland Lark M2](https://www.hollyland.com/product/lark-m2)**
  (~120-150 €): USB-C-Empfänger mit ausdrücklicher UAC-Unterstützung,
  10 h pro Sender, Ladecase für insgesamt 30 h, zwei Sender im Set.
  **Vor dem Kauf zu klären:** ob der Sender dauerhaft am Netzteil laufen
  kann - davon hängt ab, ob die Akku-Anforderung erfüllt ist. Linux wird
  nirgends ausdrücklich genannt; UAC-Geräte laufen dort üblicherweise
  ohne Treiber, aber „üblicherweise" ist kein Beleg.
- **[Cubilux WM-C1BK](https://www.cubilux.com/products/usb-c-wireless-lavalier-microphone)**:
  nennt Linux ausdrücklich, deutlich billiger - aber keine belastbaren
  Angaben zu Reichweite und Laufzeit gefunden.

**Geprüft und verworfen:** USB-Konferenzmikrofon an einer aktiven
USB-Verlängerung. Technisch die sauberste Lösung - kein Akku, immer an,
nichts zu laden. Aber ein Kabel quer durchs Wohnzimmer ist bei einem
blinden Nutzer eine **Stolperfalle**. Für ein Testgerät brauchbar, für
ein Kundengerät nicht.

**Prüfung nach dem Kauf**, dauert eine Stunde: einstecken,
`pactl list sources` - erscheint das Gerät, ist die halbe Miete drin.
Danach Reichweite in der Wohnung und Erkennungsqualität gegen das
eingebaute Mikrofon.

### Telefonie und Videocall: welches Gerät?

**Noch nicht zu entscheiden** - Telefonie ist nicht umgesetzt (siehe
[telefonie.md](telefonie.md)). Festgehalten als Entscheidungsvorlage,
damit die Überlegung nicht verlorengeht:

Der naheliegende Weg wäre, für ein Gespräch auf **HFP** zu schalten: Der
AIRHUG wird zum Freisprecher, Mikrofon und Wiedergabe aus einem Gerät.
Telefonqualität ist bei einem Telefonat kein Verlust.

Der bessere Weg ist vermutlich, **gar nicht umzuschalten**: Eingang das
USB-Mikrofon, Ausgang der AIRHUG in A2DP. Dann läuft das Gespräch in
**beide** Richtungen in voller Qualität statt in Telefonqualität. Zwei
weitere Gründe sprechen dafür: Das Profilwechsel-Problem entfällt
vollständig (es ist am 2026-08-17 dreimal hängengeblieben), und die
Echo-Unterdrückung ist ohnehin schon eingerichtet.

**Der Vorbehalt dazu:** Bei getrenntem Lautsprecher und Mikrofon hört der
Gesprächspartner sich selbst, wenn die Echo-Unterdrückung nicht greift -
und im Gespräch ist sie anspruchsvoller als in unserem bisherigen Fall.
Wir rechnen bisher nur die *eigene* Ansage heraus; bei einem Gespräch
läuft der Ton gleichzeitig in beide Richtungen. Die gemessenen 32 dB sind
ein gutes Zeichen, aber kein Beweis für den Gesprächsfall.

## Aktuelle Test-Hardware

- **Laptop**: Lenovo ThinkPad T490 – kein WWAN-/LTE-Modul verbaut.
- **Audio**: AIRHUG 01 (siehe oben) – seit 2026-08-16 Referenzgerät,
  **seit 2026-08-17 nur für die Ausgabe**.
- **Mikrofon**: das eingebaute des T490, über die Echo-Quelle
  `dialos_mikrofon_ohne_echo` - das ist die Eingabe für alle Sprachdienste.
- **USB-Tischmikrofon TONOR TC30** - **Test-Hardware, kein Standard.** Seit
  2026-09-15 auf dem Prüfstand gemessen (siehe
  [pruefstand.md](pruefstand.md)): Beim Brief-Diktat mit laufendem Fernseher
  hält es Parakeet bei **4,2 %** Wortfehlern, das eingebaute Mikrofon fällt
  auf **9,9 %**; ohne Störung liegen beide gleichauf. Befehle stört der
  Fernseher bei beiden kaum. Dagegen sprechen bisher: keine
  Echo-Unterdrückung auf diesem Weg (Annas Ansagen erreichten darüber den
  Befehlsdienst) und Übersteuerung bei 100 % Verstärkung. Es ist ein Messwerkzeug für die Frage nach einem externen Mikrofon,
  keine Entscheidung dafür.
- **Eingabegeräte**: Logitech Pebble M350s (Maus) und Pebble K380s
  (Tastatur), beide über Bluetooth. Ihr Akkustand wird von der
  Start-Ansage vorgelesen – allerdings nur für Administratorkonten;
  `nutzer` bekommt bewusst nur Laptop und Lautsprecher genannt.
- **USB-Stick**: als Sicherheits-Stick (empfohlene Größe 64 GB, siehe
  [sicherheit-datenschutz.md](sicherheit-datenschutz.md)) - bisher
  irgendein vorhandener Stick, kein konkretes Referenzprodukt.
- **Android-Handy**: für Tests der Handy-Anbindung (USB-Tethering +
  GSConnect).

Da das Test-T490 kein WWAN-Modul hat, laufen die ersten praktischen Tests
über den Handy-Anbindungspfad (siehe [telefonie.md](telefonie.md)). Die
SIM-Variante muss auf passender Zusatzhardware nachgezogen werden.

## WWAN-Modul-Auswahl (für die SIM-Variante)

Nicht jedes LTE-Modem unterstützt Sprachanrufe (Voice/VoLTE über
ModemManager) – viele USB-/M.2-Module sind reine Datenmodems. Für
Telefonie über die eingebaute SIM muss gezielt ein sprachfähiges Modem
gewählt werden (z. B. Quectel EM7565, Sierra-Wireless-Module).

**Der Fall ist beim ersten Angebot sofort eingetreten** (2026-11-15):
Lenovo verbaut im L14 Gen 6 standardmäßig das **Quectel EM061K-GL**. Das
Modul gibt es in zwei Ausführungen, DataVoice und Data-only – die
Standardspezifikation führt „Voice Call Support: No". Für mobiles
Internet taugt es, für Telefonie über die eingebaute SIM nicht.

Dazu braucht es unter Linux **Kernel ≥ 6.5** (Debian 13 liefert 6.12),
**ModemManager ≥ 1.22** und einen **FCC-Unlock** über Lenovos eigenes
Werkzeug (`lenovo-wwan-unlock`) – ohne den bleibt das Modul gesperrt.

**Daraus folgt für den Kauf:** Die Telefonie-Entscheidung vom Gerätekauf
trennen. Ein Datenmodul genügt zunächst, der M.2-Steckplatz bleibt für
ein sprachfähiges Modul frei. Die Abwägung – externes Modem, SIP über das
Internet, Handy-Anbindung – samt der Notruf-Frage steht in
[telefonie.md](telefonie.md).

## Offene Punkte

- ~~Referenz-Audiogerät~~ – **entschieden am 2026-08-16: AIRHUG 01**
  (siehe oben).
- Referenz-Laptop-Modell noch nicht final festgelegt. **Anforderungen seit
  2026-09-17 festgehalten** (32 GB Minimum, Intel- und AMD-Variante, siehe
  „Rechnerausstattung für DialOS") - offen ist die Probe eines Kandidaten unter
  Debian 13. **Stand 2026-11-16:** Zwei Kandidaten sind durchgerechnet (siehe
  „Zwei konkrete Kandidaten im Vergleich"). Die Anfrage nach einem Testgerät bei
  **Lenovo Österreich ist abgelehnt** - es gibt dort „kein offizielles Programm
  für kostenlose Leihstellungen oder Hardware-Sponsoring für Einzelentwickler".
  Verwiesen wurde auf das Business-Sales-Team (01 206094034) für
  Konfigurationsrabatte. Eine frühere Anfrage bei AfB gGmbH (2026-09-17) ist
  unbeantwortet. **Damit scheitert der dritte Anlauf an der Rechtsform** -
  Privatperson reicht bei keinem strukturierten Programm. **Gekauft oder
  entschieden ist nichts**, solange das Mikrofon nicht am Gerät geprüft wurde.
- Referenz-Sicherheits-Stick (Marke/Modell, USB-A vs. USB-C) noch nicht
  final festgelegt - empfohlene Größe (64 GB) und Dateisystem-Aufteilung
  (`DIALOS-KEY`/`DIALOS-DATA`) stehen bereits (siehe
  [sicherheit-datenschutz.md](sicherheit-datenschutz.md)), aber kein
  konkretes Produkt ausgewählt.
- Kein WWAN-Modul für praktische SIM-Tests vorhanden – muss beschafft werden.
