# Projektdokumentation — Enterprise LAN Segmentation & ACL Security

| | |
|---|---|
| **Projekt** | Segmentierung eines Unternehmens-LAN mit VLANs und ACLs |
| **Autor** | Abdelkarim Bourchkak |
| **Ausbildungsberuf** | Fachinformatiker für Systemintegration |
| **Umgebung** | Cisco Packet Tracer |
| **Datum** | Oktober 2026 |

---

## 1. Einleitung

In vielen kleineren Unternehmen wachsen Netzwerke historisch: Alle Geräte
hängen an einem Switch in einer gemeinsamen Broadcast-Domain. Das ist einfach,
aber unsicher und schlecht skalierbar. Gäste erhalten damit technisch Zugriff
auf Server und Management. Ziel dieses Projekts ist die Segmentierung in vier
VLANs mit kontrolliertem Routing und einer Firewall-Regel auf dem Router.

## 2. Ist-Zustand

- Ein flaches Layer-2-Netz ohne Segmentierung
- Management, Mitarbeiter, Gäste und Server in einer Broadcast-Domain
- Jedes Gerät kann jedes andere erreichen
- Broadcasts aller Bereiche belasten das gesamte Netz
- Keine Möglichkeit, Gäste einzuschränken

**Risiken:** unautorisierter Zugriff auf Server und Management, Ausbreitung von
Malware, hohe Broadcast-Last, keine Nachvollziehbarkeit.

## 3. Soll-Zustand

| Nr. | Anforderung | Umsetzung |
|---|---|---|
| A1 | Vier getrennte VLANs | VLAN 10/20/30/50 am Switch |
| A2 | Routing zwischen VLANs | Router-on-a-Stick, 802.1Q-Subinterfaces |
| A3 | Gäste ≠ Server | Extended ACL `BLOCK_GUESTS` |
| A4 | Gäste ≠ Management | Extended ACL `BLOCK_GUESTS` |
| A4b | Gäste ≠ Mitarbeiter | Extended ACL `BLOCK_GUESTS` (nachträglich ergänzt) |
| A5 | Mitarbeiter → Server erlaubt | `permit ip any any` |
| A6 | Wirksamkeitsnachweis | Ping-Tests mit Screenshots |

## 4. Projektumfang und Abgrenzung

**Enthalten:** VLAN-Planung, Access-Ports, Trunk, Subinterfaces, ACL,
Verifikation.

**Nicht enthalten:** Port-Security, DHCP, DNS, WLAN, Redundanz, Monitoring,
Layer-3-Switching.

## 5. Netzplan

| Segment | VLAN | Netz | Gateway | Endgerät |
|---|---|---|---|---|
| Management | 10 | 192.168.10.0/24 | 192.168.10.1 | PC0 — .10 |
| Employees | 20 | 192.168.20.0/24 | 192.168.20.1 | PC1 — .10 |
| Guests | 30 | 192.168.30.0/24 | 192.168.30.1 | PC2 — .10 |
| Servers | 50 | 192.168.50.0/24 | 192.168.50.1 | Server0 — .10 |

**Switch-Ports:** Fa0/1 → VLAN 10, Fa0/2 → VLAN 20, Fa0/3 → VLAN 30,
Fa0/10 → VLAN 50, Gi0/1 → Trunk.

Die Topologie ist in `../images/VLAN_InterVLAN_Routing_Topology.png`
dokumentiert.

## 6. Zeitplanung

| Phase | Tätigkeit | Geplante Zeit |
|---|---|---|
| 1 | Planung: VLANs, Netze, Ports | 30 min |
| 2 | VLANs und Access-Ports am Switch | 20 min |
| 3 | Trunk und Subinterfaces | 30 min |
| 4 | ACL erstellen und anwenden | 30 min |
| 5 | Tests und Fehlersuche | 30 min |
| 6 | Dokumentation | 45 min |
| | **Gesamt** | **ca. 3 h** |

## 7. Umsetzung

Vollständige Konfigurationen:

- `../configs/Switch0-running-config.txt`
- `../configs/Router0-running-config.txt`

Kurzbeschreibung:

1. VLANs 10, 20, 30, 50 mit Namen anlegen
2. Access-Ports den VLANs zuweisen
3. Gi0/1 als Trunk konfigurieren
4. Subinterfaces Gi0/0.10–.50 mit `encapsulation dot1Q` und Gateway-IP
5. Extended ACL `BLOCK_GUESTS` erstellen
6. ACL eingehend am Subinterface Gi0/0.30 anwenden

## 8. Testprotokoll

| # | Testfall | Erwartetes Ergebnis | Ergebnis | Status |
|---|---|---|---|---|
| T1 | PC2 (Guest) → Server0 | blockiert | 4/4 verloren, „Destination host unreachable“ | bestanden |
| T2 | PC1 (Employee) → Server0 | erlaubt | 3/4, 0–12 ms, TTL 127 | bestanden |
| T3 | Subinterfaces aktiv | alle up | Gi0/0.10–.50 up | bestanden |
| T4 | VLAN-Zuordnung | Ports korrekt | Fa0/1→10, Fa0/2→20, Fa0/3→30, Fa0/10→50 | bestanden |
| T5 | PC2 (Guest) → PC1 (Employee) | blockiert | 4/4 verloren, „Destination host unreachable“ | bestanden |
| T6 | Regression: PC1 (Employee) → Server0 | erlaubt | 3/4, < 1 ms, TTL 127 | bestanden |

**Bewertung:** Die Anforderungen A1–A5 sind nachgewiesen. T2 und T6 verlieren
das erste Paket durch ARP-Auflösung; ab dem zweiten Paket ist die Verbindung
stabil.

**Nachbesserung:** Im ersten Entwurf fehlte die Regel `Guests → Employees`.
Dadurch konnten Gäste die Arbeitsplätze der Mitarbeiter erreichen. Die Regel
wurde ergänzt und die ACL neu aufgebaut, damit sie **vor** dem
`permit ip any any` steht. T5 und T6 belegen die Korrektur.

## 9. Fehlersuche

Während der Umsetzung waren folgende Punkte zu prüfen:

| Beobachtung | Prüfung |
|---|---|
| Subinterface bleibt down | `no shutdown` am Gi0/0 gesetzt? |
| Falsches VLAN am Port | `show vlan brief` |
| Trunk überträgt kein VLAN | `show interfaces trunk` |
| ACL ohne Wirkung | Interface und Richtung (`in`) prüfen |
| Alles blockiert | abschließendes `permit` vorhanden? |

**Grundregel:** ACLs werden von oben nach unten geprüft und enden mit einem
impliziten `deny any`. Deshalb muss die abschließende `permit`-Regel vorhanden
sein.

## 10. Wirtschaftlichkeit

| Position | Bewertung |
|---|---|
| Kosten | Keine zusätzliche Hardware; vorhandener Router genügt |
| Nutzen | Schutz von Servern und Management, weniger Broadcast-Last |
| Aufwand | Einmalige Konfiguration, geringer Betriebsaufwand |
| Alternative | Layer-3-Switch (bessere Performance, höhere Kosten) |
| Risiko | Ein einzelner Router/Trunk ist ein Single Point of Failure |

## 11. Sicherheitsbewertung

**Umgesetzt:** Trennung der Zonen, minimale Regelbasis, Blockade nachgewiesen.

**Schwachstellen:**

| Schwachstelle | Auswirkung | Gegenmaßnahme |
|---|---|---|
| ACL ohne Logging | keine Nachvollziehbarkeit | `log` an den Regeln |
| Trunk ohne Härtung | VLAN-Hopping denkbar | `native vlan 999`, `nonegotiate` |
| Keine Port-Security | fremde Geräte möglich | `switchport port-security` |
| Unbenutzte Ports aktiv | Angriffsfläche | `shutdown` |

## 12. Fazit und Reflexion

Die Segmentierung ist umgesetzt und nachgewiesen: Gäste erreichen weder
Management, Mitarbeiter noch Server. Mitarbeiter haben vollen Zugriff.

**Fachlich gelernt:**

- VLANs trennen Broadcast-Domains, Routing verbindet sie kontrolliert.
- Trunk und Subinterface müssen dieselbe VLAN-ID verwenden.
- Eine ACL wirkt nur an der richtigen Stelle in der richtigen Richtung.
- Vollständigkeit ist entscheidend: Eine fehlende Regel bleibt unbemerkt,
  bis man sie gezielt testet.

**Methodisch gelernt:**

- Anforderungen vor der Umsetzung formulieren (A1–A6)
- Jede Anforderung mit einem Test belegen
- Eigene Ergebnisse kritisch hinterfragen

**Verbesserungspotenzial:** Trunk-Härtung, Port-Security, Logging,
Layer-3-Switch.

## 13. Quellen

- Cisco Systems: *Inter-VLAN Routing Configuration Guide*
- Cisco Systems: *Access Control Lists*
- Cisco Networking Academy: *CCNA — VLANs and Inter-VLAN Routing*
- IEEE 802.1Q
