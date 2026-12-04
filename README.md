# allskyhub für Home Assistant / allskyhub for Home Assistant

[Deutsch](#deutsch) · [English](#english)

## Deutsch

Diese Integration bringt eine allskyhub-Kamera in [Home Assistant](https://www.home-assistant.io),
ohne MQTT und ohne Zugang zum lokalen Netz der Kamera. Sie liest beim Hub mit einem
Nur-Lese-Schlüssel, der genau eine Kamera zeigt und nichts an ihr ändern kann.

Hängt deine Kamera im selben Netz wie Home Assistant, geht es auch ohne Hub: Schalte in den
Kamera-Einstellungen MQTT ein, dann meldet sie sich dort selbst an (SPEC §7.7).

### Was du bekommst

| Entität | Inhalt |
|---|---|
| Kamera „Livebild“ | das neueste Bild |
| Kamera „Keogramm“, „Sternspuren“ | die der letzten Nacht |
| Sensor „Bewölkung“ | in Prozent, nur nachts |
| Sensor „Himmelshelligkeit“ | in mag/arcsec², nur nachts |
| Sensor „Sterne“ | gefundene Sterne, nur nachts |
| Sensor „Transparenz (Dämpfung)“ | wie stark der Himmel die Sterne dämpft, in Magnituden (0 = so klar wie in den klarsten Nächten der Kamera) |
| Binärsensor „Regen auf der Kuppel“ | nur mit Regensensor |
| Binärsensor „Sicherheitsmonitor“ | „unsicher“, solange der Sicherheitsmonitor der Kamera (Alpaca) unsicher meldet: das eigene Urteil der Kamera (SPEC §7.5), nur wenn N.I.N.A. oder ein Alpaca-Teleskop eingerichtet ist |
| Binärsensor „Verbunden“ | ob die Kamera gerade mit dem Hub verbunden ist |

Die Werte kommen einmal pro Minute, Keogramm und Sternspuren höchstens alle 10 Minuten.
Fehlt ein Wert (zum Beispiel tagsüber), steht der Sensor auf „unbekannt“.

### Einrichten

1. Installiere die Integration über [HACS](https://hacs.xyz): **HACS → ⋮ → Benutzerdefinierte
   Repositories**, trage `https://github.com/benhartwich/allskyhub-homeassistant` mit dem Typ
   **Integration** ein, suche dann nach **allskyhub**, lade sie herunter und starte Home
   Assistant neu. Ohne HACS kopierst du den Ordner `custom_components/allskyhub` in den Ordner
   `custom_components` deiner Home-Assistant-Konfiguration.
2. Öffne in der allskyhub-App die Kamera und tippe auf **Home Assistant**. Die App erzeugt
   einen Schlüssel und zeigt ihn zum Kopieren.
3. In Home Assistant: **Einstellungen → Geräte & Dienste → Integration hinzufügen →
   allskyhub**. Trage die Adresse des Hubs (meist `https://allskyhub.org`) und den
   Schlüssel ein.

Für jede weitere Kamera wiederholst du Schritt 2 und 3. Ein neuer Schlüssel für dieselbe
Kamera ersetzt den alten; Home Assistant fragt dann nach dem neuen. Der Schlüssel des
Android-Widgets bleibt davon unberührt.

Die Kamera selbst und der Hub sind Open Source: [allskyhub](https://github.com/benhartwich/allskyhub).

## English

This integration brings an allskyhub camera into [Home Assistant](https://www.home-assistant.io),
without MQTT and without access to the camera's local network. It reads from the hub with a
read-only key that shows exactly one camera and cannot change anything on it.

If your camera is on the same network as Home Assistant, you can do without the hub: switch
on MQTT in the camera settings and it announces itself there (SPEC §7.7).

### What you get

| Entity | What it shows |
|---|---|
| Camera "Live image" | the latest picture |
| Camera "Keogram", "Star trails" | those of last night |
| Sensor "Cloud cover" | in percent, at night only |
| Sensor "Sky brightness" | in mag/arcsec², at night only |
| Sensor "Stars" | stars found, at night only |
| Sensor "Transparency (dimming)" | how much the sky dims the stars, in magnitudes (0 = as clear as the camera's clearest nights) |
| Binary sensor "Rain on the dome" | with a rain sensor only |
| Binary sensor "Safety monitor" | "unsafe" while the camera's safety monitor (Alpaca) says unsafe: the camera's own verdict (SPEC §7.5), only when N.I.N.A. or an Alpaca telescope is configured |
| Binary sensor "Connected" | whether the camera is connected to the hub right now |

Values come once a minute, keogram and star trails at most every 10 minutes. A missing
value (by day, for example) shows as "unknown".

### Setup

1. Install the integration with [HACS](https://hacs.xyz): **HACS → ⋮ → Custom repositories**,
   add `https://github.com/benhartwich/allskyhub-homeassistant` with the type **Integration**,
   then search for **allskyhub**, download it and restart Home Assistant. Without HACS, copy
   the folder `custom_components/allskyhub` into the `custom_components` folder of your Home
   Assistant configuration.
2. In the allskyhub app, open the camera and tap **Home Assistant**. The app creates a key
   and shows it for copying.
3. In Home Assistant: **Settings → Devices & services → Add integration → allskyhub**.
   Enter the hub's address (usually `https://allskyhub.org`) and the key.

Repeat steps 2 and 3 for each further camera. A new key for the same camera replaces the
old one; Home Assistant then asks for the new one. The Android widget's key is not
affected.

The camera and the hub are open source too: [allskyhub](https://github.com/benhartwich/allskyhub).

## Lizenz / License

Apache-2.0, see [LICENSE](LICENSE).
