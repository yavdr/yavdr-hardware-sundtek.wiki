# yavdr-hardware-sundtek

Dieses Paket ermöglicht die Konfiguration und Nutzung von Sundtek Empfängern mit yaVDR.

## Einführung

Der Sundtek-Treiber kann als Userspace-Treiber DVB-Geräteknoten für Sundtek-Geräte anlegen, die entweder lokal angeschlossen sind oder vom Sundtek `mediasrv` im Netzwerk bereitgestellt werden. Um Anwendungen die Nutzung dieser Geräteknoten zu ermöglichen, müssen diese mit der Umgebungsvariable `LD_PRELOAD=/opt/lib/libmediaclient.so` gestartet werden.

Da der Treiber nur statisch in der Konfigurationsdatei hinterlegte  Netzwerkgeräte selbstständig zur Laufzeit einbinden kann , schaffen wir mit dem  `avahi-sundtek-mounter` die Möglichkeit über avahi/Zeroconf angekündigte Geräte dynamisch einzubinden.

Da sich einige Plugins für den VDR nicht besonders gut mit dem dynamite-Plugin vertragen, soll außerdem eine statische Konfiguration möglich sein.

### Konfiguration des Treibers

Die Konfigurationsdatei `/etc/sundtek.conf` wird im Sundtek-Wiki beschrieben: http://wiki.sundtek.de/index.php/TreiberKonfiguration

Die Konfigurationsdatei wird von yavdr-backend bzw. beim Setzen von Einstellungen über das Webfrontend aus einem Template erzeugt. Für eigene (permanente) Änderungen sollte daher das Template angepasst werden.

```conf
# Geräte im Netzwerk anbieten
enablenetwork=[on|off]
# Vorgabe für Callback-Skripte
device_attach=/usr/bin/attach_sundtek DEVID
device_detach=/usr/bin/detach_sundtek DEVID

# für jeden erkannten Sundtek-Stick (über die Seriennummer eindeutig) wird ein Abschnitt generiert:
[Seriennummer]
# DEVID wird vom mediasrv automatisch durch die tatsächliche device-ID ersetzt!
# Callback-Skript bei erkanntem Empfänger
device_attach=/usr/bin/attach_sundtek DEVID
# Callback-Skript bei entferntem Empfänger
device_detach=/usr/bin/detach_sundtek DEVID

# nur für Empfänger, die DVB-C und DVB-T beherrschen
initial_dvb_mode=[DVBT|DVBC]
# nur für Empfänger, die mehrere IR-Protokolle decodieren können
ir_protocol=[RC5|NEC|RC6|RC6A]
# Keymap für den IR-Empfänger
rcmap=/lib/udev/rc_keymaps/sundtek-black
# IR-Empfänger für Stick deaktivieren
ir_disabled=[0|1]

# für die statische Konfiguration von Netzwerk-Empfängern
# Pro Gerät muss jeweils IP und DEVID am Server angegeben werden
[NETWORK]
device=[IP:DEVID]
```



## Systemd Unit für mediasrv

Der Sundtek `mediasrv` wird über die Systemd Unit `sundtek.service` gestartet.

Das dynamische Einbinden von erkannten Empfängern für den VDR wird mit dem `vdr-plugin-dynamite` im zusammenspiel mit dem `vdr-plugin-sundtek` realisiert.

Wenn das `vdr-plugin-dynamite` nicht genutzt werden soll, besteht die Möglichkeit einer statischen Konfiguration. Dazu das `vdr-plugin-sundtek` deaktivieren und in der Datei `/etc/default/sundtek` folgende Zeile anlegen:

````bash
OPTIONS="--wait-for-devices"
````

Dadurch wartet der `mediasrv` beim Start auf die Initialisierung aller in der `/etc/sundtek.conf` konfigurierten Geräte und der VDR wird erst danach gestartet.

**Wichtig:** Im falle einer statischen Konfiguration darf es im laufenen Betrieb keine Änderungen an den angesteckten oder per Netzwerkfreigabe verfügbar gemachten Sundtek-Empfängern geben!

### udev-Regel aus dvb-driver-sundtek-libs übersteuern

Um nicht bei jedem Event für ein USB-Gerät `mediaclient` aufzufen zu müssen, wird die udev-Regel aus dem Paket `dvb-driver-sundtek-libs` deaktiviert. `mediasrv` wird ausschließlich durch Systemd gestartet.

## Sundtek-Konfiguration

### Hooks

Der Sundtek-Treiber erlaubt es beim An- bzw. Abstecken eines lokal angeschlossenen Empfänger und beim Ein- bzw. Aushängen von im Netzwerk geteilten Sundtek-Empfängern Skripte ausführen zu lassen. Wenn ein derartiges Ereignis auftritt, werden die in der Konfigurationsdatei definierten Skripte für `device_attach` bzw `device_detach`  ausgführt. Dabei wird das Argument `DEVID` durch die tatsächliche Device-ID ersetzt.

Wir nutzen diese Funktionalität, um bei Bedarf dafür Avahi-Announcements für erkannte Empfänger zu generieren und das `yavdr-backend` über angesteckte Sticks zu informieren.

#### Attach-Hooks

Als Befehl für `device_attach` wird das Skript `/usr/bin/attach_sundtek` mit dem Argument `DEVID` ausgeführt.

Die Hook-Skripte für lokal angesteckte Empfänger liegen im Verzeichnis `/etc/sundtek.d/attach/`.

Für jeden vom  `mediasrv` eingebundenen Stick werden die folgenden Attribute ermittelt:

* Seriennummer

* lokal angestecktes oder übers Netzwerk gemountetes Gerät

* Geräteinformationen für yavdr-backend (lokales/entferntes Gerät, Seriennummer, Name, IP, Capabilities (Empfangswege, IR, Netzwerkgerät usw.))

  ````json
  {
    "local": [],
    "network": [
      {
        "ip": "192.168.1.104",
        "id": 0,
        "devicename": "Sundtek MediaTV Pro (USB 2.0)",
        "serial": "DEADBEEF",
        "capabilities": {
          "value": 13415,
          "analog_tv": 1,
          "dvbt": 1,
          "dvbt2": 0,
          "dvbc": 1,
          "dvbc2": 0,
          "dvbs2": 0,
          "atsc": 1,
          "radio": 1,
          "remote": 1,
          "digitalci": 0,
          "digitalca": 0
        }
      },
    ]
  }
  ````

  ​

Für den angesteckten Stick kann optional noch ein Avahi-Announcement erzeugt werden, das es anderen yaVDRs im Netzwerk erlaubt den Stick lokal einzubinden. Dazu prüft das Skript, ob die Seriennummer des Sticks in der Datei`/etc/yavdr/sundtek/avahi/publish_devices` enthalten ist.

#### Detach-Hooks

Die Hook-Skripte für lokale Empfänger, die beim Abstecken ausgeführt werden, liegen im Verzeichnis `/etc/sundtek.d/detach`.

Wenn ein Empfänger abgesteckt wird, wird sein Avahi-Announcement zurückgezogen und das Gerät via dbus2vdr über das sundtek- bzw. dynamite-Plugin ausgehängt (SVDRP-Befehl FDTD "$FRONTEND"). 

Der Status in `/run/yavdr/sundtek/$DEVID/` wird danach entsprechend aktualisiert und das yavdr-backend benachrichtigt.

## automatischer Mount von Sundtek-Sticks mit Avahi-Announcement

Der `sundtek-avahi-mounter` reagiert auf Avahi-Announcements für Sundtek-Sticks. Die Service-Dateien sollten dieses Format haben, $DEVID entspricht der durch den Mediaclient vergebenen Device-ID, $SERIAL der Seriennummer:

```xml
<!--/etc/avahi/services/sundtek-$DEVID.service -->
<?xml version="1.0" standalone='no'?>
<!DOCTYPE service-group SYSTEM "avahi-service.dtd">

<service-group>
    <name replace-wildcards="yes">sundtek remote device $DEVID at %h</name>
    <service protocol="ipv4">
        <type>_dvb._tcp</type>
        <port>9234</port>
        <txt-record>id=${DEVID}</txt-record>
        <txt-record>serial=${SERIAL}</txt-record>
        <txt-record>ts=$(date +%s)</txt-record>
    </service>
</service-group>
```

Wenn die Seriennummer eines Sticks in der Datei `/etc/yavdr/sundtek/mount` enthalten ist, wird der entfernte Stick lokal mit Hilfe des Sundtek `mediaclient` eingehängt. Beim Verschwinden der Ankündigung wird der Stick automatisch wieder ausgehängt.

# Umstellung des Pakets von yaVDR 0.6 - Arbeitsliste

- [ ] Das WFE benötigt einen Ersatz für signalsession (Benachrichtigung der Clients über SSE, dass sich Daten geändert haben)
- [x] Systemd-Unit sundtek.service optimieren - sollte auch mit statischer Konfiguration ohne das dynamite-Plugin nutzbar sein.
- [x] json-Ausgabe statt dbset/dbremove/dbget für scansundtek
- [ ] Überarbeitung der Mount-Skripte und der Datenstrukturen
- [ ] Funktionalität nach Standby sicherstellen (brauchen wir acpid?)

