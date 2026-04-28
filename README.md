# Small Business Network – Cisco Packet Tracer

## Projektübersicht

In diesem Projekt wurde ein kleines Firmennetzwerk mit Cisco Packet Tracer geplant, umgesetzt und getestet. Ziel war es, ein einfaches, funktionsfähiges Netzwerk eigenständig aufzubauen und die grundlegenden Schritte der Netzwerkkonfiguration praktisch anzuwenden.

## Ziel des Projekts

Im Mittelpunkt standen folgende Aufgaben:

- Aufbau einer einfachen Netzwerktopologie
- Vergabe fester IP-Adressen
- Konfiguration eines Routers
- Durchführung von Verbindungstests
- Dokumentation des Aufbaus

Das Netzwerk wurde vollständig eigenständig geplant und umgesetzt.

## Verwendete Geräte

- 1 Router
- 1 Switch
- 1 Server
- 3 PCs

## IP-Adressierung

Alle Geräte befinden sich im selben Netzwerk mit der Subnetzmaske `255.255.255.0`.

- Router: `192.168.10.1`
- Server: `192.168.10.10`
- PC0: `192.168.10.20`
- PC1: `192.168.10.21`
- PC2: `192.168.10.22`

Das Standard-Gateway aller Endgeräte ist die IP-Adresse des Routers: `192.168.10.1`.

## Netzwerktopologie

![Netzwerktopologie](images/topology.png)

## VLAN Konfiguration

![VLAN Übersicht](images/VLAN.png)

## Routing Konfiguration

![Routing](images/VLAN_brief.png)

## Switch Konfiguration

![Switch](images/interface_brief.png)

## Verbindungstest

![Ping Test](images/ping.png)

## Router-Konfiguration

Für die Konfiguration wurde die Schnittstelle `GigabitEthernet0/0` verwendet. Dort wurde die IP-Adresse gesetzt und das Interface aktiviert.

```bash
enable
configure terminal
interface gigabitEthernet 0/0
ip address 192.168.10.1 255.255.255.0
no shutdown
exit
exit
write
```

## Verbindungstest

Die Kommunikation im Netzwerk wurde mit `ping` überprüft. Ein Test von PC0 zum Server unter der Adresse `192.168.10.10` war erfolgreich.

Damit wurde bestätigt, dass alle Geräte korrekt miteinander kommunizieren.

## Ergebnis

Das Netzwerk wurde erfolgreich aufgebaut und funktioniert im Test fehlerfrei. Alle Geräte befinden sich im gleichen Subnetz und sind miteinander erreichbar.

## Mögliche Erweiterungen

Das Projekt kann in Zukunft erweitert werden, zum Beispiel durch:

- einen DHCP-Server zur automatischen IP-Vergabe
- VLANs zur logischen Trennung einzelner Bereiche
- einen DNS-Server
- einen Webserver auf dem vorhandenen Server

## Projektdatei

Die vollständige Netzwerkdatei befindet sich im Repository als .pkt Datei und kann direkt in Cisco Packet Tracer geöffnet werden.
