# MikroTik RouterOS - Deutsche Glasfaser Konfiguration

Optimierte MikroTik RouterOS 7.x Konfiguration für einen **Deutsche Glasfaser FTTH-Anschluss** (300/300 Mbit/s).

## Netzwerk-Layout

```
Deutsche Glasfaser ONT
        │
    ether1 (WAN, DHCP, CGNAT IPv4, SLAAC IPv6)
        │
   ┌────┴────┐
   │ MikroTik│
   │  hEX S  │
   └────┬────┘
        │
   ether2-4, sfp1 ──── LAN Bridge (192.168.42.0/24)
        │
   ether5 ──────────── Gastnetz (192.168.88.0/24, isoliert)
        │
   WireGuard ────────── VPN (192.168.89.0/24, Back-to-Home)
```

## Features

| Feature | Details |
|---------|---------|
| **Gastnetz** | Eigene Bridge auf ether5, komplett isoliert vom LAN, kein PoE |
| **DNS-over-HTTPS** | Cloudflare (1.1.1.1) mit Zertifikatspruefung |
| **SQM** | fq_codel auf 145/295 Mbit/s (Bufferbloat-Kontrolle) |
| **Multicast / IPTV** | IGMP Proxy aktiv; IGMP Snooping aus fuer stabiles Bonjour/AirPlay (bei Multicast-IPTV optional aktivierbar) |
| **mDNS / Bonjour** | AirPlay, Chromecast, Drucker-Discovery nativ im LAN (`mdns-repeat-ifaces` nur bei Multi-VLAN noetig) |
| **NTP Server** | Zeitserver fuer alle LAN-Geraete |
| **DHCP-to-DNS** | Geraete automatisch als `<hostname>.lan` erreichbar (Lease-Script direkt im DHCP-Server) |
| **IPv6** | SLAAC + ULA-Adressen + RDNSS (Router als DNS) + NAT Masquerade (DG liefert kein Prefix Delegation) |
| **VPN** | MikroTik Back-to-Home VPN (WireGuard, umgeht CGNAT) |
| **DynDNS** | MikroTik Cloud (ip cloud) |
| **Auto-Update** | Stable Channel, taeglich 4 Uhr |
| **Sicherheit** | Telnet/FTP/HTTP/API/UPnP deaktiviert, SSH+Winbox nur aus LAN/VPN |

## Deutsche Glasfaser Besonderheiten

- **CGNAT**: DG vergibt IPv4-Adressen aus dem `100.64.0.0/10` Bereich — kein Port-Forwarding moeglich
- **Kein Prefix Delegation**: IPv6 nur als einzelne `/128` per SLAAC, kein routebares Prefix
- **DoH**: Quad9 funktioniert nicht hinter DG CGNAT, Cloudflare (1.1.1.1) geht
- **VPN**: Klassisches Port-Forwarding unmoeglich wegen CGNAT — MikroTik Back-to-Home VPN als Loesung

## Installation

### 1. Backup erstellen

```routeros
/system backup save name=vor-optimierung
/export file=vor-optimierung
```

### 2. Konfiguration anpassen

- Subnetze, IP-Bereiche und Interface-Zuordnung nach Bedarf aendern
- MAC-Adressen (`XX:XX:XX:XX:XX:XX`) durch eigene ersetzen
- Statische DHCP-Leases fuer eigene Geraete anpassen

### 3. Importieren

```routeros
/import file-name=mikrotik-deutsche-glasfaser.rsc
```

> **Hinweis zu CA-Zertifikaten (DoH & Adlists):** Ab **RouterOS 7.21+** ist der eingebaute Root-CA-Store (`builtin-trust-store=default`) bereits aktiv — ein manueller Import von `cacert.pem` ist nicht mehr noetig. Unter **RouterOS 7.19–7.20** reicht einmalig `/certificate/settings/set builtin-trust-anchors=trusted`. Nur auf aelteren Versionen (**< 7.19**) muss `cacert.pem` manuell geladen und importiert werden.

### 4. Back-to-Home VPN aktivieren

```routeros
/ip cloud set back-to-home-vpn=enabled ddns-enabled=yes
```

QR-Code fuer die WireGuard App wird automatisch generiert.

### 5. Pruefen

```routeros
:put [:resolve google.com]
/ip cloud print
/interface wireguard print
/queue simple print
/ip dns static print where comment="DHCP auto"
```

## SQM Tuning

Die Queue ist auf 95% der Leitungskapazitaet (285 Mbit/s) eingestellt. Testen mit:
- [Waveform Bufferbloat Test](https://www.waveform.com/tools/bufferbloat)
- [DSLReports Speed Test](http://www.dslreports.com/speedtest)

Falls Bandbreite zu stark beschnitten: `max-limit` auf `290M/290M` erhoehen.

## Lizenz

Public Domain — nutzen, anpassen, weitergeben wie gewuenscht.
