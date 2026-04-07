# Sierra Wireless EM7455 (Dell DW5811e) im Lenovo T480 einrichten

Anleitung zur Einrichtung eines Dell-OEM EM7455 (PID 9079) in einem Lenovo ThinkPad T480 unter Pop!_OS 24.04 (COSMIC Desktop). Die BIOS-Whitelist wird durch Umschreiben der USB-IDs und verzögerte USB-Enumeration umgangen.

---

## Voraussetzungen

- Sierra Wireless EM7455 (Dell-Variante, original PID `1199:9079`)
- Lenovo ThinkPad T480 mit WWAN-Slot (M.2 B-Key) und SIM-Kartenslot
- Pop!_OS 24.04 LTS (oder vergleichbares Linux)
- Ein zweiter Linux-Rechner oder M.2-B-Key-zu-USB-Adapter (~10 EUR) fuer die initiale Vorbereitung, da das T480-BIOS mit der unmodifizierten Karte den Boot blockiert ("1802: unauthorized network card")

### Benoetigte Pakete

```bash
sudo apt install modemmanager libqmi-utils libmbim-utils \
  network-manager-gnome mobile-broadband-provider-info screen
```

---

## Hintergrund: Warum das noetig ist

Lenovo prueft beim Kaltstart die USB Vendor/Product-ID der WWAN-Karte gegen eine Whitelist im BIOS. Die Dell-Variante (PID 9079) steht nicht drauf → "1802: unauthorized network card is plugged in - power off and remove the network card".

Die Loesung: USB-IDs auf generische Sierra-Werte umschreiben und `FASTENUMEN=2` setzen. Damit enumeriert die Karte beim Kaltstart langsam ueber USB. Das BIOS prueft die Whitelist nur in einem kurzen Zeitfenster — wenn die Karte sich in diesem Fenster nicht meldet, bootet es normal weiter. Bei Warmstarts (Reboot, Sleep/Wake) enumeriert die Karte sofort schnell und ist im OS verfuegbar.

---

## Phase 1: Modem vorbereiten (auf einem separaten Rechner)

Die Karte muss in einem System konfiguriert werden, das sie nicht blockiert (anderer Rechner ohne Whitelist oder M.2-zu-USB-Adapter).

### 1.1 Karte erkennen und Status pruefen

```bash
# Pruefen ob die Karte erkannt wird
lsusb | grep -i sierra
# Erwartete Ausgabe: ID 1199:9079 Sierra Wireless, Inc. EM7455

# Pruefen ob ttyUSB-Devices vorhanden sind
sudo dmesg -t | grep -i tty
```

### 1.2 USB-Komposition umstellen (MBIM-only → DM/NMEA/AT/MBIM)

Die Dell-Variante ist initial auf USB-Komposition 9 (MBIM only) konfiguriert — keine AT-Ports verfuegbar. Deshalb muss die Komposition ueber `qmicli` geaendert werden.

```bash
# Pruefen welches MBIM-Device vorhanden ist
ls /dev/cdc-wdm*

# Aktuelle USB-Komposition anzeigen
sudo qmicli -d /dev/cdc-wdm0 --device-open-mbim --dms-swi-get-usb-composition
# Erwartete Ausgabe:
#   USB composition 6: DM, NMEA, AT, QMI
#   USB composition 8: DM, NMEA, AT, MBIM
#   [*] USB composition 9: MBIM              ← aktiv, kein AT-Port

# Auf Komposition 8 umstellen (DM, NMEA, AT, MBIM)
sudo qmicli -d /dev/cdc-wdm0 --device-open-mbim --dms-swi-set-usb-composition=8

# Modem offline setzen und resetten
sudo qmicli -d /dev/cdc-wdm0 --device-open-mbim --dms-set-operating-mode=offline
sudo qmicli -d /dev/cdc-wdm0 --device-open-mbim --dms-set-operating-mode=reset
```

> **Hinweis:** Timeout-Errors bei den letzten Befehlen sind normal — das Modem resettet sich waehrenddessen. Einfach ignorieren.

> **Hinweis:** Das cdc-wdm Device kann je nach System `/dev/cdc-wdm0` oder `/dev/cdc-wdm1` sein. Mit `ls /dev/cdc-wdm*` pruefen.

Nach dem Reset (~10 Sekunden warten) pruefen:

```bash
sudo dmesg -t | grep -i tty
# Erwartete Ausgabe:
#   usb 1-X: Qualcomm USB modem converter now attached to ttyUSB0
#   usb 1-X: Qualcomm USB modem converter now attached to ttyUSB1
#   usb 1-X: Qualcomm USB modem converter now attached to ttyUSB2
```

Falls die ttyUSB-Devices nicht erscheinen:

```bash
sudo modprobe option
sudo modprobe qcserial
```

### 1.3 AT-Befehle zur BIOS-Whitelist-Umgehung

```bash
sudo screen /dev/ttyUSB2 115200
```

> **Tipp:** In `screen` funktioniert Backspace oft nicht. `Ctrl+H` zum Loeschen verwenden. Bei Tippfehlern einfach Enter druecken (gibt nur ERROR) und neu eintippen. `screen` beenden mit `Ctrl+A`, dann `K`, dann `Y`.

Folgende AT-Befehle nacheinander eingeben (jeder muss `OK` zurueckgeben):

```
ATE1
AT!ENTERCND="A710"
AT!USBCOMP=1,1,0000100D
AT!USBVID=1199
AT!USBPID=9071,9070
AT!USBPRODUCT="Sierra Wireless EM7455"
AT!PRIID="9904609","002.026","Generic"
AT!CUSTOM="FASTENUMEN",2
AT!RESET
```

**Was die Befehle tun:**

| Befehl | Wirkung |
|--------|---------|
| `ATE1` | Echo aktivieren (eingegebene Befehle werden angezeigt) |
| `AT!ENTERCND="A710"` | Advanced Mode aktivieren (noetig fuer geschuetzte Befehle) |
| `AT!USBCOMP=1,1,0000100D` | USB-Komposition: DM, NMEA, Modem, MBIM |
| `AT!USBVID=1199` | USB Vendor-ID auf Generic Sierra setzen |
| `AT!USBPID=9071,9070` | USB Product-ID auf Generic setzen (war Dell 9079) |
| `AT!USBPRODUCT="Sierra Wireless EM7455"` | USB-Produktname setzen |
| `AT!PRIID="9904609","002.026","Generic"` | PRI-Konfiguration auf Generic |
| `AT!CUSTOM="FASTENUMEN",2` | Langsame USB-Enumeration bei Kaltstart, schnell bei Warmstart |
| `AT!RESET` | Modem neustarten (wendet alle Aenderungen an) |

> **WARNUNG:** `FASTENUMEN` niemals auf `3` setzen! Wert 3 = schnelle Enumeration bei Cold und Hot Boot → BIOS erkennt die Karte und blockiert den Boot. Immer Wert `2` verwenden.

> **WARNUNG:** `AT!BOOTHOLD` niemals ausfuehren — friert das Modem ein, auch ueber Reboots hinweg (Soft-Brick).

Nach `AT!RESET` startet das Modem neu und die `screen`-Session bricht ab. Die Karte ist jetzt vorbereitet.

---

## Phase 2: Modem im T480 einbauen und konfigurieren

### 2.1 Hardware einbauen

1. T480 **komplett ausschalten** (herunterfahren, nicht Suspend)
2. Akku entfernen (intern + extern falls vorhanden)
3. Untere Abdeckung oeffnen
4. EM7455 in den WWAN M.2 Slot einsetzen (B-Key, neben dem WLAN-Modul)
5. WWAN-Antennen anschliessen (MAIN und AUX)
6. SIM-Karte einlegen (Slot an der Seite des T480)
7. Zusammenbauen und **kalt starten** (komplett ausschalten → einschalten)

> **Wichtig:** Beim ersten Start muss es ein **Kaltstart** sein (Power komplett aus → an), kein Reboot. Nur so greift `FASTENUMEN=2` und das BIOS ueberspringt die Whitelist-Pruefung.

### 2.2 Ueberpruefen ob das Modem erkannt wird

```bash
# USB-Geraet pruefen
lsusb | grep 1199
# Erwartete Ausgabe:
# Bus 001 Device XXX: ID 1199:9071 Sierra Wireless, Inc. AirPrime MC7455 3G/4G LTE Modem

# Geraete-Ports pruefen
ls /dev/ttyUSB* /dev/cdc-wdm*
# Erwartet: /dev/cdc-wdm0, /dev/ttyUSB0, /dev/ttyUSB1, /dev/ttyUSB2

# ModemManager pruefen
mmcli -L
# Erwartet: Sierra Wireless EM7455
```

### 2.3 FCC-Unlock einrichten (persistent)

Das Lenovo-BIOS haelt das Modem im Low Power Mode (`BIOS:1` LPM-Voter), weil es nach dem FASTENUMEN-Bypass kein FCC-Unlock-Signal sendet. Ohne FCC-Unlock bleibt das Modem im Zustand `power state: low` / `state: disabled`.

Diagnose:

```bash
# ModemManager stoppen um AT-Port freizugeben
sudo systemctl stop ModemManager

# Status pruefen (braucht screen oder pyserial)
# In screen: AT!ENTERCND="A710" → AT!PCINFO?
# Wenn "LPM voters - ... BIOS:1" → FCC-Unlock noetig
```

Loesung — automatischer FCC-Unlock ueber ModemManager:

```bash
# Verzeichnis erstellen (falls nicht vorhanden)
sudo mkdir -p /etc/ModemManager/fcc-unlock.d

# Symlink fuer PID 9071 erstellen
# Das Skript nutzt intern: qmicli --dms-set-fcc-authentication
sudo ln -sf /usr/share/ModemManager/fcc-unlock.available.d/1199 \
  /etc/ModemManager/fcc-unlock.d/1199:9071

# ModemManager neustarten
sudo systemctl restart ModemManager
```

**Ueberpruefen:**

```bash
# Warten bis Modem initialisiert ist (~10-15 Sekunden)
sleep 15 && mmcli -L

# Status pruefen
mmcli -m $(mmcli -L | grep -oP 'Modem/\K\d+') | grep -E "state|power|operator"
# Erwartete Ausgabe:
#   state: registered (oder connected)
#   power state: on
#   operator name: <dein Anbieter>
```

Falls der automatische FCC-Unlock nicht greift, einmalig manuell ausfuehren:

```bash
sudo qmicli --device-open-proxy --device=/dev/cdc-wdm0 \
  --dms-set-fcc-authentication
# Erwartete Ausgabe: Successfully set FCC authentication
```

> **Hinweis:** Der Symlink in `/etc/ModemManager/fcc-unlock.d/` ist persistent und ueberlebt Neustarts. ModemManager fuehrt den FCC-Unlock automatisch bei jedem Boot aus.

### 2.4 Carrier auf GENERIC setzen

Falls der Carrier noch auf VODAFONE oder einen anderen Dell-Standard gesetzt ist:

```bash
# ModemManager stoppen
sudo systemctl stop ModemManager

# Carrier pruefen und umstellen (ueber screen oder pyserial auf /dev/ttyUSB2)
# AT!ENTERCND="A710"
# AT!IMPREF?            → zeigt aktuellen Carrier
# AT!IMPREF="GENERIC"   → auf Generic umstellen
# AT!RESET              → Modem neustarten

# ModemManager wieder starten
sudo systemctl start ModemManager
```

> **Hinweis:** Beim Carrier-Switch kann sich die Firmware aktualisieren (z.B. von 02.24 auf 02.33). Das Modem verschwindet dabei kurz vom USB-Bus. Suspend/Resume oder Neustart hilft, falls es nicht automatisch zurueckkommt.

### 2.5 Mobilfunk-Verbindung einrichten

```bash
# GSM-Verbindung anlegen (APN an deinen Anbieter anpassen)
nmcli connection add type gsm ifname cdc-wdm0 con-name "mobilfunk" apn "internet"

# Verbindung aktivieren
nmcli connection up "mobilfunk"
```

Gaengige APNs:

| Anbieter | APN |
|----------|-----|
| o2 / Telefonica | `internet` |
| Telekom | `internet.telekom` |
| Vodafone | `web.vodafone.de` |

### 2.6 nm-applet als Tray-Icon aktivieren (COSMIC Desktop)

COSMIC Desktop startet nm-applet nicht automatisch (`NotShowIn=COSMIC` in der System-Datei). Ohne nm-applet gibt es keinen Mobilfunk-Toggle in der oberen Leiste.

```bash
# Lokale Autostart-Kopie erstellen
mkdir -p ~/.config/autostart
cp /etc/xdg/autostart/nm-applet.desktop ~/.config/autostart/nm-applet.desktop

# COSMIC aus der Ausschlussliste entfernen
sed -i 's/NotShowIn=KDE;GNOME;COSMIC;/NotShowIn=KDE;GNOME;/' \
  ~/.config/autostart/nm-applet.desktop

# Sofort starten (fuer aktuelle Session)
nm-applet &
```

Das nm-applet Icon erscheint oben rechts in der Leiste mit Ein/Aus-Toggle fuer Mobilfunk.

> **Hinweis:** Nach Suspend kann nm-applet manchmal nicht automatisch neustarten. Falls das Icon fehlt: `nm-applet &` ausfuehren.

---

## Finale Konfiguration (Referenz)

| Parameter | Wert |
|-----------|------|
| Modul | Sierra Wireless EM7455 (Dell DW5811e) |
| Original Dell PID | 1199:9079 |
| Umgeschrieben auf | VID 1199, PID 9071/9070 |
| Firmware | SWI9X30C_02.33.03.00 |
| Carrier | GENERIC |
| USB-Komposition | 0000100D (DM, NMEA, Modem, MBIM) |
| FASTENUMEN | 2 (langsam bei Kaltstart, schnell bei Warmstart) |
| PRI Customer | Generic |
| FCC-Unlock | Automatisch via ModemManager-Symlink |
| NetworkManager | GSM-Verbindung auf cdc-wdm0 |

## Persistente Aenderungen am Zielsystem (T480)

| Datei/Pfad | Aenderung |
|------------|-----------|
| `/etc/ModemManager/fcc-unlock.d/1199:9071` | Symlink → `/usr/share/ModemManager/fcc-unlock.available.d/1199` |
| `~/.config/autostart/nm-applet.desktop` | `NotShowIn=KDE;GNOME;` (COSMIC entfernt) |
| NetworkManager Verbindung | GSM, typ gsm, ifname cdc-wdm0, APN je nach Anbieter |

---

## Fehlerbehebung

**"1802: unauthorized network card" beim Boot:**
- `FASTENUMEN` muss auf `2` stehen (nicht 0, 1 oder 3)
- USB-IDs muessen auf Generic stehen (VID 1199, PID 9071) — nicht Dell (413c:81b6)
- Es muss ein **Kaltstart** sein (komplett aus → an), nicht Reboot

**Modem nicht erkannt nach Boot (`lsusb` leer):**
- Suspend/Resume durchfuehren (Deckel zu/auf)
- Pruefen ob Karte korrekt im M.2 Slot sitzt und Antennen angeschlossen sind

**`power state: low` / `state: disabled`:**
- FCC-Unlock fehlt → Symlink pruefen: `ls -la /etc/ModemManager/fcc-unlock.d/`
- Manuell: `sudo qmicli --device-open-proxy --device=/dev/cdc-wdm0 --dms-set-fcc-authentication`
- `AT!PCINFO?` pruefen — wenn `BIOS:1`, ist der FCC-Unlock nicht durchgegangen

**`Invalid transition` beim Aktivieren:**
- Modem steckt im falschen Zustand → `mmcli -m X --reset` und warten
- Oder: ModemManager neustarten: `sudo systemctl restart ModemManager`

**nm-applet Icon fehlt:**
- `pgrep nm-applet` → falls nicht laufend: `nm-applet &`
- Autostart pruefen: `grep NotShowIn ~/.config/autostart/nm-applet.desktop`
- COSMIC darf nicht in der NotShowIn-Liste stehen

**Carrier-Mismatch (falscher Anbieter/Bandauswahl):**
- `AT!IMPREF?` pruefen (ModemManager vorher stoppen)
- Mit `AT!IMPREF="GENERIC"` + `AT!RESET` korrigieren

**Keine ttyUSB-Devices nach Einbau:**
- USB-Komposition pruefen: moeglicherweise noch auf MBIM-only
- `sudo qmicli --device-open-proxy --device=/dev/cdc-wdm0 --dms-swi-get-usb-composition`
