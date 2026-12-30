<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Olf1337/openwallbox/main/assets/logo-dark.svg">
    <img src="https://raw.githubusercontent.com/Olf1337/openwallbox/main/assets/logo-light.svg" alt="OpenWallbox" width="560">
  </picture>
</p>

<p align="center"><a href="#english-summary">English summary</a></p>

# OpenWallbox

Lokale Home-Assistant-Integration für den **Elli / VW ID. Charger Connect** (Gen 1, EVBox G5).
Sie nutzt die eigene `/api/v1` der Wallbox in deinem Netzwerk. Kein Flashen, kein Root, kein
Exploit.

<p align="center">
  <img src="https://raw.githubusercontent.com/Olf1337/openwallbox/main/docs/page-relief.png" width="100%" alt="Die Seite Wallbox">
</p>
<p align="center"><sub>Aufnahme mit Beispieldaten.</sub></p>

## Funktionen

- **Eigene Seite „Wallbox“** in der Seitenleiste, für Handy, Tablet und Desktop: alle Wallboxen auf
  einen Blick, Ladestand, Verbindungen, Einstellungen, Phasenströme und deren Verlauf. Hell und dunkel, vier Akzentfarben
- **Gastfahrzeuge:** Kennt EVCC das Auto nicht, zeigt die Seite statt eines Ladestands, wie viel schon geladen ist und seit wann
- **Karte fürs Dashboard:** Status, Ladestand und Ladeleistung einer oder aller Wallboxen
- **Automatische Erkennung:** Home Assistant schlägt Wallboxen im Netzwerk selbst vor und übernimmt eine geänderte IP-Adresse
- **Mehrere Wallboxen**, jede mit eigenem Namen, eigener Adresse und eigenem Passwort
- **Sensoren:** Firmware-Version, WLAN (SSID/Status), gekoppelter Energiemanager (EEBUS) und ob er gerade verbunden ist,
  Seriennummern von Com- und Power-Board, maximaler Ladestrom 3- und 1-phasig (aus den
  DIP-Schaltern dekodiert), CT-Strom pro Phase (L1/L2/L3, nur mit Messspulen), LAN- und Mobilfunk-Status
- **Netzwerk und Gerät als Sensoren:** IP-Adresse, IP-Vergabe, Subnetzmaske, Gateway, DNS-Server, MAC-Adressen und
  Hostname, Artikelnummern der beiden Boards, Phasen am Anschluss, Erdschlussüberwachung und eingestellter Höchststrom des
  Gebäudes. Du findest sie beim Gerät unter „Diagnose“, jeweils sobald die Wallbox einen Wert dafür liefert
- **Button:** Neustart
- **Verbindungen einrichten:** direkt auf der Seite „Wallbox“ WLAN und LAN einstellen, auch mit fester IP-Adresse, Mobilfunk
  ein- und ausschalten, den Einrichtungs-Hotspot abschalten und einen Energiemanager wie EVCC per EEBUS koppeln
- **Ladeprotokoll:** jeder Ladevorgang mit Datum, Dauer, kWh und Fahrzeug, dazu Monatssummen und auf Wunsch die Kosten
- **Wallbox-Tagebuch:** wann die Wallbox nicht erreichbar war und was sich an ihr geändert hat, zum Beispiel Firmware, IP-Adresse oder DIP-Schalter. Geht auch ohne EVCC
- **Wallbox-Check:** eine Ampel für bekannte Schwachstellen wie Ausfälle, WLAN-Abbrüche oder wechselnde IP-Adressen, mit kurzer Erklärung. Geht auch ohne EVCC
- **Automatischer Neustart:** auf Wunsch, wenn der Energiemanager 30 Minuten lang nicht verbunden ist
- **Einrichtungs-Hotspot automatisch abschalten:** auf Wunsch, wenn ihn ein Neustart der Wallbox wieder geöffnet hat
- **Auslöser für Automationen:** Wallbox nicht erreichbar, wieder erreichbar, neu gestartet, neue Firmware, neue IP-Adresse
- **Meldungen unter „Reparaturen“:** Wallbox oder Energiemanager lange nicht verbunden, DIP-Schalter ungültig, jeweils mit den nächsten Schritten. Geht auch ohne EVCC
- **Benachrichtigungen:** Laden beendet, Wallbox nicht erreichbar, DIP-Schalter ungültig, Energiemanager nicht verbunden, einzeln einschaltbar, aufs Handy oder in Home Assistant
- **Kartenfreigabe (RFID):** ansehen, ob die Wallbox nur nach Vorhalten einer Karte lädt
- **Passwort der Wallbox ändern:** Home Assistant übernimmt das neue gleich mit
- **Lastmanagement und DIP-Schalter ansehen:** Stellung der Schalter, was sie bedeuten, und ein Hinweis, wenn etwas nicht zusammenpasst
- **Auswahlfelder:** Sprache, Temperatureinheit
- **Ladewerte aus EVCC oder anderen Integrationen:** Leistung, Ladestand, Phasen, Fahrzeug und Lademodus auf derselben Seite
- Alternativ zu EVCC liefert z. B. die Community-Integration [ha-elli-cloud](https://github.com/TommyMann1234/ha-elli-cloud) (über das eigene Elli-App-Konto) Live-Ladeleistung, Sitzungsenergie und MID-Gesamtenergie direkt als verknüpfbare Sensoren.

## Ladewerte verknüpfen

Über die lokale Schnittstelle, die OpenWallbox nutzt, gibt die Wallbox keine Live-Ladewerte aus. Einem Energiemanager wie EVCC
meldet sie per EEBUS die Ströme je Phase, solange ein Auto angesteckt ist. Verknüpfen kannst du Ladewerte aus anderen
Integrationen, zum Beispiel aus [EVCC](https://github.com/marq24/ha-evcc). Als Administrator verknüpfst du sie auf der Seite „Wallbox“ → **Einstellungen** → **Ladewerte**:

- **Mit EVCC:** Tippe auf den Ladepunkt, das übernimmt alle Werte auf einmal. Trägt er den Namen der Wallbox, ist er schon vorgewählt.
  Die Werte erscheinen dann als feste Liste. Auswählen kannst du nur, was EVCC gerade nicht liefert, zum Beispiel den Ladestand
  aus der Integration deines Autos. Für alles andere gibt es **Einzeln anpassen**.
  Die Sensoren für den Strom je Phase sind in EVCC anfangs ausgeschaltet, die Seite bietet an, sie einzuschalten.
- **Name aus EVCC:** Die Wallbox heißt danach wie ihr Ladepunkt in EVCC. Einen Namen, den du später selbst in Home Assistant vergibst, lässt
  OpenWallbox stehen. Die Entitäts-IDs ändern sich nicht.
- **Ein Ladepunkt je Wallbox:** Sind zwei Wallboxen mit demselben verknüpft, weist die Seite darauf hin.
- **Ohne EVCC:** Wähle jeden Wert einzeln. Zur Auswahl steht nur, was zum Wert passt, zum Beispiel für L1, L2 und L3 Sensoren in A.
- **Verknüpfung lösen** entfernt alle Ladewerte dieser Wallbox auf einmal. An EVCC und den Sensoren ändert sich nichts.

| Bereich | Werte |
| --- | --- |
| Laden | Ladeleistung, Ladestand, Energie des Ladevorgangs, insgesamt geladene Energie |
| Strom und Phasen | Ladestrom, Strom auf L1, L2 und L3 (mit Verlauf), Zahl der Phasen |
| Fahrzeug und Lademodus | Fahrzeug, ob es angeschlossen ist, Lademodus (Aus, Smart, Sofort oder Aus, PV, Min+PV, Sofort) |

Den Lademodus schaltest du direkt auf der Seite um. Der Ladestrom aus EVCC ist der vorgegebene Strom, kein Messwert. Ob
EVCC Ströme je Phase kennt, hängt vom Zähler am Ladepunkt ab.

## Voraussetzungen

- Home Assistant 2024.12 oder neuer (das Icon der Integration erscheint ab 2026.3)
- IP-Adresse der Wallbox
- Konfigurationspasswort vom Aufkleber

## Installation

**HACS**

1. In HACS nach **OpenWallbox** suchen und herunterladen.
2. Home Assistant neu starten.

Findet HACS nichts: HACS → ⋮ → **Benutzerdefinierte Repositories** → `https://github.com/Olf1337/openwallbox`
mit dem Typ **Integration** hinzufügen und noch einmal suchen.

**Manuell:** `custom_components/openwallbox/` nach `<config>/custom_components/` kopieren und
Home Assistant neu starten.

## Einrichten

Nach dem Neustart findet Home Assistant die Wallbox meist selbst. Sie steht dann unter Einstellungen → Geräte & Dienste bei
„Entdeckt“: **Hinzufügen** antippen, Namen und Konfigurationspasswort eingeben, fertig. Vorher sendet OpenWallbox nichts an sie.

Erscheint sie dort nicht, geht es von Hand: Einstellungen → Geräte & Dienste → **Integration hinzufügen** → **OpenWallbox**, dann
Name, IP-Adresse und Konfigurationspasswort eingeben. Für jede weitere Wallbox wiederholen. Von selbst gefunden wird sie nur, wenn
sie im selben Netzwerk wie Home Assistant ist, also zum Beispiel nicht in einem Gastnetz.

**Neue IP-Adresse:** Vergibt der Router der Wallbox eine andere Adresse, trägt OpenWallbox sie nach, sobald die Wallbox sich dort
meldet und unter der alten nicht mehr antwortet.

**Messspulen:** Setze den Haken bei „Messspulen (CT) sind angeschlossen“ nur, wenn an der Wallbox Messspulen
installiert sind. Ohne Spulen meldet sie trotzdem Ströme, die nichts aussagen, deshalb bleiben diese Werte und die
CT-Sensoren dann weg. Ströme aus verknüpften Sensoren zeigt die Seite auch ohne Spulen, und sie haben Vorrang. Ändern kannst du das jederzeit unter Einstellungen → Geräte & Dienste → OpenWallbox →
**Konfigurieren** bei der Wallbox. Nach einem Update von 0.3 sind die Phasen auf der Seite zunächst ausgeblendet.

> [!WARNING]
> Fünf fehlgeschlagene Logins sperren die Wallbox, zum Entsperren brauchst du die PUK. Lehnt
> die Wallbox das Passwort ab, stoppt OpenWallbox weitere Logins und bittet um erneute Eingabe.
> Jedes eingegebene Passwort und jeder Neustart oder jedes Neuladen mit falschem Passwort zählt
> trotzdem als ein Versuch.

**Verbindungsdetails:** Tippe auf der Seite „Wallbox“ auf WLAN, Energiemanager oder Mobilfunk. Du siehst dann Status,
Netzwerk, IP-Einstellungen, Hostname und MAC-Adresse. Die WLAN-Signalstärke der bestehenden Verbindung gibt die Wallbox
lokal nicht aus.

**WLAN ändern:** Seite „Wallbox“ → **Einstellungen** → **WLAN**. Das geht nur als Administrator. Wähle ein
Netzwerk, gib sein Passwort ein und entscheide dich für DHCP oder eine feste Adresse. Mit fester Adresse trägt
OpenWallbox die neue Adresse auch in Home Assistant ein, sobald die Wallbox dort antwortet. Das WLAN-Passwort wird nur an die Wallbox geschickt und
nicht in Home Assistant gespeichert.

> [!WARNING]
> Mit falschem WLAN-Passwort oder falscher Adresse ist die Wallbox womöglich nicht mehr erreichbar. Dann brauchst du ein
> LAN-Kabel oder ihren Hotspot, um sie neu einzurichten.

**LAN einrichten:** Seite „Wallbox“ → **Einstellungen** → **LAN**. Das geht, sobald ein Kabel steckt. Du hast
die Wahl zwischen DHCP und fester Adresse wie beim WLAN.

**Mobilfunk und Hotspot:** Auch beides findest du dort. Lehnt die Wallbox das Einschalten des Mobilfunks ab, hat ihn womöglich der
Anbieter gesperrt. Den Einrichtungs-Hotspot kannst du abschalten, aber nicht von Home Assistant aus wieder öffnen. Laut Handbuch ist er nach jedem Neustart der Wallbox wieder offen. Ist er der einzige
Weg zur Wallbox, lässt OpenWallbox ihn an.

**Kartenfreigabe (RFID):** Unter **Einstellungen** steht, ob die Wallbox nur nach Vorhalten einer Karte lädt, sofern deine Firmware das
meldet. Umschalten und Karten anlernen geht von hier aus nicht: Im Test mit Firmware 3.9.0 nahm die Wallbox den Befehl zum Einschalten an,
führte ihn aber nicht aus, auch nicht nach einem Neustart. Einen Befehl zum Anlernen von Karten haben wir nicht gefunden.

**Lastmanagement:** Unter **Einstellungen** → **Lastmanagement** siehst du beide Gruppen der DIP-Schalter, die eingestellte Messspule, den
Höchststrom des Gebäudes und den maximalen Ladestrom. OpenWallbox weist darauf hin, wenn die Schalter ungültig stehen, die Messspule zu klein ist
oder Messspulen und Energiemanager gleichzeitig eingerichtet sind. Die Schalter selbst stellt nur eine Elektrofachkraft in der Wallbox um.

> [!CAUTION]
> Stehen die DIP-Schalter auf eigene Messspulen, kannst du Windungsverhältnis und Primärstrom ändern. Falsche Werte setzen den
> Überlastschutz außer Kraft. Übernimm nur, was auf der Messspule steht, und frag im Zweifel eine Elektrofachkraft.

**Ladeprotokoll:** Seite „Wallbox“ → **Verlauf**. Das Protokoll braucht die verknüpfte Ladeleistung, am besten auch Energie, Fahrzeug
und „Fahrzeug angeschlossen“, zum Beispiel aus EVCC. Es beginnt mit der Installation, ältere Ladevorgänge fehlen. Mit „Fahrzeug angeschlossen“
zählt ein Ladevorgang bis zum Abstecken, sonst endet er nach 10 Minuten ohne Laden. Den Strompreis trägst du unter **Einstellungen** →
**Strompreis** ein. Löschst du die Wallbox aus Home Assistant, wird auch ihr Protokoll gelöscht.

**Wallbox-Tagebuch:** Seite „Wallbox“ → **Verlauf**. Es braucht keine verknüpften Sensoren und fragt die Wallbox nichts zusätzlich. Oben stehen
Zahl und Dauer der Ausfälle in den letzten 30 Tagen, darunter Ausfälle ab etwa 2 Minuten, Neustarts über Home Assistant und Änderungen an Firmware,
WLAN, LAN, IP-Adresse, DIP-Schaltern, Kartenfreigabe und Energiemanager. Dass er nicht verbunden war, steht dort ab 5 Minuten. Das Tagebuch
beginnt mit der Installation und behält die letzten 500 Einträge. Während Home Assistant aus ist, zeichnet es nichts auf. „Nicht erreichbar“
heißt nur, dass Home Assistant keine Antwort bekam: Der Grund kann auch dein Router oder das WLAN sein. In der Diagnosedatei fehlen Adressen und
Namen aus dem Tagebuch.

**Wallbox-Check:** Seite „Wallbox“ → **Einstellungen**. Er wertet das Tagebuch und die Werte der Wallbox aus und fragt sie nichts zusätzlich. Gelb heißt:
funktioniert, ließe sich aber verbessern. Rot heißt: Hier stimmt gerade etwas nicht. Neustarts über Home Assistant zählen nicht als Ausfall.

**Automatischer Neustart:** Seite „Wallbox“ → **Einstellungen** → **Automatischer Neustart**. Ab Werk ist er aus. Eingeschaltet startet Home Assistant
die Wallbox neu, wenn ihr Energiemanager, zum Beispiel EVCC, 30 Minuten lang nicht verbunden ist. Das passiert frühestens einen Tag nach dem letzten Neustart über Home Assistant
und erst wieder, wenn der Energiemanager danach verbunden war. Voraussetzung ist eine verknüpfte Ladeleistung, die ein **eigener Stromzähler** misst. Über die Wallbox
selbst gemessene Werte reichen nicht, denn sie fehlen oft genau dann, wenn die Verbindung weg ist. Lädt ein Auto, ist eines angesteckt oder ist das unklar, startet
nichts neu. Antwortet die Wallbox gar nicht mehr, hilft nur die Sicherung. Nach jedem Neustart ist ihr Einrichtungs-Hotspot wieder offen.

**Einrichtungs-Hotspot automatisch abschalten:** Seite „Wallbox“ → **Einstellungen** → **Einrichtungs-Hotspot**. Ab Werk ist es aus. Eingeschaltet schließt
Home Assistant den Hotspot, sobald die Wallbox 5 Minuten lang über dein Heimnetz erreichbar ist. Findet sie nach einem Neustart nicht ins
Heimnetz, bleibt er offen, und du kannst sie darüber neu einrichten. Lehnt die Wallbox das Abschalten ab, versucht Home Assistant es nach einer Stunde noch einmal.

**Auslöser für Automationen:** Einstellungen → Automationen → Automation erstellen → Auslöser **Gerät** → deine Wallbox. „Nicht erreichbar“ löst nach etwa
2 Minuten aus. Einen Neustart, der nicht von Home Assistant kommt, zum Beispiel nach einem Stromausfall, erkennt OpenWallbox nur daran, dass der vorher
abgeschaltete Einrichtungs-Hotspot wieder offen ist. Bei neuer Firmware und neuer IP-Adresse stehen der alte und der neue Wert in
`trigger.event.data.old` und `trigger.event.data.new`.

**Reparaturen:** Einstellungen → System → Reparaturen. Dort meldet sich Home Assistant von selbst, wenn die Wallbox oder ihr gekoppelter Energiemanager seit
über einer Stunde nicht verbunden ist oder die DIP-Schalter ungültig stehen. Einzuschalten ist nichts. Ist das Problem behoben, verschwindet die Meldung.
Stört sie dich, kannst du sie dort ignorieren. Tritt das Problem später neu auf, erscheint sie wieder.

**Benachrichtigungen:** Seite „Wallbox“ → **Einstellungen** → **Benachrichtigungen**. Handys stehen zur Wahl, sobald die Home-Assistant-App darauf
angemeldet ist. „Energiemanager nicht verbunden“ kommt, wenn der gekoppelte Energiemanager, zum Beispiel EVCC, 5 Minuten lang nicht mit
der Wallbox verbunden ist. Das heißt nicht, dass sie aufhört zu laden, nur dass er sie gerade nicht steuern kann.

**Passwort der Wallbox ändern:** Seite „Wallbox“ → **Einstellungen** → **Passwort der Wallbox**. Danach gilt nur noch das neue, auch in der
Weboberfläche. Vergisst du es, setzt du es mit der PUK vom Aufkleber auf das ursprüngliche zurück.

**Energiemanager koppeln:** Seite „Wallbox“ → **Einstellungen** → **Energiemanager**. OpenWallbox zeigt die Geräte, die die Wallbox
gefunden hat, und die Kennungen (SKI) beider Seiten zum Vergleichen. Eine bestehende Kopplung kannst du dort aufheben. Danach
kann der Energiemanager die Wallbox nicht mehr steuern, bis du beide neu koppelst.

**Neue IP-Adresse oder neues Passwort?** Einstellungen → Geräte & Dienste → OpenWallbox → ⋮ bei der Wallbox →
**Neu konfigurieren**. Entitäten, Verlauf und verknüpfte Sensoren bleiben erhalten. Damit sich die Adresse gar nicht
erst ändert, gib der Wallbox im Router eine feste IP-Adresse.

## Dashboard-Karte

<p align="center">
  <img src="https://raw.githubusercontent.com/Olf1337/openwallbox/main/docs/card.png" width="100%" alt="Die Dashboard-Karte in ihren Varianten, hell und dunkel">
</p>

Dashboard bearbeiten → **Karte hinzufügen** → **Wallbox**. Die Integration bringt die Karte mit, eine
Ressource musst du nicht eintragen. Fehlt sie direkt nach dem Update, lade die Seite im Browser neu.

Im Karteneditor wählst du eine Wallbox, alle zusammen oder automatisch die, die gerade lädt, dazu die Größe und die
Werte. Ladestand, Ladeleistung und geladene Energie erscheinen, sobald ihre Sensoren verknüpft sind. Die
Akzentfarbe kommt von der Seite „Wallbox“. Ein Tipp auf die Karte öffnet diese Seite, ein Tipp auf einen Wert dessen Verlauf.

```yaml
type: custom:openwallbox-card
wallbox: auto       # auto, all oder die Geräte-ID einer Wallbox
size: normal        # normal oder compact
show: [soc, phases, energy, max]
```

## Gut zu wissen

- Die Wallbox nutzt ein selbstsigniertes Zertifikat, die Integration prüft es daher nicht.
- Die Werte werden alle 60 Sekunden aktualisiert.
- Einen Button für den Werksreset gibt es bewusst nicht: Er wäre zu leicht aus Versehen gedrückt.

## Fehler melden

Bitte im [Issue-Tracker](https://github.com/Olf1337/openwallbox/issues), am besten mit Diagnosedatei: auf der Seite
„Wallbox“ unter Einstellungen → Über diese Wallbox → Diagnose → **Herunterladen**. Oder unter Einstellungen → Geräte & Dienste →
OpenWallbox → ⋮ bei der Wallbox → **Diagnosedaten herunterladen**. Diesen Menüpunkt blendet Home Assistant aus, solange die
Wallbox beim Start nicht erreichbar war, der Weg über die Seite „Wallbox“ geht immer. Passwort, Adressen, WLAN-Name und
Seriennummern werden vorher entfernt.

## Entwicklung

Die Tests brauchen Python 3.13:

```bash
pip install -r requirements_test.txt
pytest
```

## Lizenz

[Apache 2.0](LICENSE). Unabhängiges Projekt, nicht mit Elli, Volkswagen oder EVBox verbunden.

---

## English summary

OpenWallbox is a local Home Assistant integration for the **Elli / VW ID. Charger Connect** (Gen 1,
EVBox G5). It talks to the wallbox's own API on your network. No flashing, no root, no exploit.

- **What you get:** a “Wallbox” page in the sidebar and a dashboard card (**Add card** → **Wallbox**), both in
  English or German, support for several wallboxes, sensors for firmware, Wi-Fi, LAN, energy manager, maximum charge current, IP and MAC addresses and other device details and, with
  measuring coils, CT current per phase, a reboot button, and selects for language and temperature unit.
- **Discovery:** Home Assistant finds wallboxes in the same network by itself and follows them to a new IP address. Otherwise add them by hand.
- **Live charging values:** the local interface that OpenWallbox uses does not offer them. An energy manager such as EVCC gets the
  current per phase over EEBUS while a car is plugged in. Link charging values from another integration on the page “Wallbox” → **Settings** → **Charging values**: power, state of charge, energy, current per phase, number of
  phases, vehicle and charging mode. With [EVCC](https://github.com/marq24/ha-evcc) one tap on the charging point links them all
  and shows them as a fixed list (**Adjust individually** unlocks it), otherwise choose each one yourself. The charging mode can be switched on the page.
- **Measuring coils:** their currents are shown only if you tick “Measuring coils (CT) are connected” during setup or later under
  **Configure**. Without coils the wallbox reports meaningless values. After an update from 0.3 they are hidden at first.
- **Connections:** on the page “Wallbox” under **Settings**, admins can set up Wi-Fi and LAN (also with a fixed IP address), switch the mobile
  network, switch off the setup hotspot and pair an energy manager such as EVCC over EEBUS. With a wrong Wi-Fi password or address the wallbox may become unreachable, and
  you then need a LAN cable or its hotspot.
- **Card authorization (RFID):** the page shows whether the wallbox only charges after a card. It cannot be switched and cards cannot be
  added from here: in a test with firmware 3.9.0 the wallbox accepted the command but ignored it.
- **Load management:** the page shows the DIP switches, what they mean, and a warning if they are invalid or do not fit together. Turns ratio
  and rated current can be changed if the switches are set to your own measuring coils. Wrong values disable the overload protection.
- **Charging log and notifications:** the page records every charging session (date, duration, kWh, vehicle, monthly sums, optional costs) from
  the linked sensors, and can notify you when charging has finished, the wallbox is not reachable, its DIP switches are invalid
  or its energy manager is not connected.

  As an alternative to EVCC, the community integration [ha-elli-cloud](https://github.com/TommyMann1234/ha-elli-cloud) (via your own Elli app account) provides live charging power, session energy, and total MID meter energy as linkable sensors.
  
- **Wallbox diary:** the page “Wallbox” → **History** also shows when the wallbox was not reachable and what changed on it (firmware, Wi-Fi, LAN,
  IP address, DIP switches, card authorization, energy manager). It needs no linked sensors and starts with the installation.
- **Wallbox check:** the page “Wallbox” → **Settings** shows known weak points at a glance, such as outages, Wi-Fi interruptions or a changing IP address.
- **Automatic restart:** off by default. Restarts the wallbox when its energy manager has not been connected for 30 minutes, at most once a day. It needs a linked
  charging power from a separate meter and never happens while a car is charging or plugged in, or when that is unclear.
- **Setup hotspot:** every restart of the wallbox opens it again. If you want, Home Assistant switches it off once the wallbox has been reachable through your
  home network for 5 minutes. If the wallbox does not find your network, the hotspot stays open.
- **Triggers for automations:** choose the wallbox as the device: not reachable, reachable again, restarted, firmware changed, IP address changed. A restart that
  Home Assistant did not cause is only noticed if the setup hotspot was switched off before.
- **Repairs:** Home Assistant shows under Settings → System → Repairs when the wallbox or its paired energy manager has not been connected for over an hour, or
  when the DIP switches are invalid. The message disappears once the problem is solved.
- **Names from EVCC:** a wallbox linked to a charging point in EVCC takes over its name.
- **Wallbox password:** can be changed on the page. Home Assistant takes the new one over right away.
- **New IP address or password:** Settings → Devices & services → OpenWallbox → ⋮ → **Reconfigure**. Entities,
  history and linked sensors are kept.
- **You need:** Home Assistant 2024.12 or newer, the wallbox's IP address and the configuration
  password from the sticker.
- **Install:** search for **OpenWallbox** in HACS, download it and restart Home Assistant. Then go to Settings → Devices &
  services → **Add integration** → **OpenWallbox**. If HACS does not find it, add `https://github.com/Olf1337/openwallbox` as a
  custom repository of type **Integration** first.

> [!WARNING]
> Five failed logins lock the wallbox, and unlocking it needs the PUK. Every password you enter, and
> every restart or reload with a wrong password, counts as one attempt.

Bug reports in English are welcome in the [issue tracker](https://github.com/Olf1337/openwallbox/issues), ideally with the
diagnostics file (“Wallbox” page → Settings → Diagnostics). Password, addresses, Wi-Fi name and serial numbers are removed.
