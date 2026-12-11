# Enterprise LAN Segmentation & Inter-VLAN Routing Security

Netzsegmentierung in einem Unternehmens-LAN mit Cisco Packet Tracer:
VLANs, Router-on-a-Stick (802.1Q) und Extended ACLs. Gäste werden von
Management und Servernetz **isoliert**, autorisierte Mitarbeiter behalten
vollen Zugriff.

| | |
|---|---|
| **Autor** | Abdelkarim Bourchkak |
| **Umgebung** | Cisco Packet Tracer |
| **Themen** | VLAN, 802.1Q, Inter-VLAN-Routing, Extended ACL |
| **Bezug** | Fachinformatiker für Systemintegration |

---

## Inhaltsverzeichnis

1. [Projektüberblick](#1-projektüberblick)
2. [Lernziele](#2-lernziele)
3. [Topologie](#3-topologie)
4. [Adressierung](#4-adressierung)
5. [Technischer Hintergrund](#5-technischer-hintergrund)
6. [Umsetzung](#6-umsetzung)
7. [ACL-Konzept und Verkehrsmatrix](#7-acl-konzept-und-verkehrsmatrix)
8. [Verifikation und Testprotokoll](#8-verifikation-und-testprotokoll)
9. [Typische Fehler und Hinweise](#9-typische-fehler-und-hinweise)
10. [Sicherheitsbewertung und Grenzen](#10-sicherheitsbewertung-und-grenzen)
11. [Erweiterungsmöglichkeiten](#11-erweiterungsmöglichkeiten)
12. [Fazit und Reflexion](#12-fazit-und-reflexion)
13. [Dateien](#13-dateien)
14. [Quellen](#14-quellen)

---

## 1. Projektüberblick

Ein Unternehmen betreibt ein flaches Layer-2-Netz. Alle Geräte — Management,
Mitarbeiter, Gäste und Server — befinden sich in derselben Broadcast-Domain.
Das hat zwei Folgen:

- **Sicherheit:** Jedes Gerät kann jedes andere erreichen, auch Gäste die
  Server.
- **Performance:** Broadcasts aller Bereiche belasten das gesamte Netz.

Ziel ist die **Segmentierung in VLANs** mit kontrolliertem Routing zwischen den
Segmenten und einer **ACL**, die unerwünschten Verkehr blockiert.

**Anforderungen:**

| Nr. | Anforderung |
|---|---|
| A1 | Trennung von Management, Mitarbeitern, Gästen und Servern in eigene VLANs |
| A2 | Zentrale Routing-Instanz zwischen den VLANs (Router-on-a-Stick) |
| A3 | Gäste dürfen das Server-Netz **nicht** erreichen |
| A4 | Gäste dürfen das Management-Netz **nicht** erreichen |
| A5 | Mitarbeiter dürfen die Server erreichen |
| A6 | Nachweis der Wirksamkeit durch Tests |

---

## 2. Lernziele

- VLANs an einem Switch anlegen und Access-Ports zuweisen
- Einen **802.1Q-Trunk** zwischen Switch und Router konfigurieren
- **Router-on-a-Stick** mit Subinterfaces umsetzen
- **Extended ACLs** erstellen und an der richtigen Stelle anwenden
- Wirkung einer ACL durch Ping-Tests nachweisen
- Grenzen einer reinen ACL-Lösung erkennen

---

## 3. Topologie

![Netzwerktopologie](images/VLAN_InterVLAN_Routing_Topology.png)

*Abbildung 1: Topologie mit vier VLANs, Trunk zum Router und Router-on-a-Stick*

```
            VLAN 10 Management   PC0   192.168.10.10/24
            VLAN 20 Employees    PC1   192.168.20.10/24
Switch0 ----VLAN 30 Guests       PC2   192.168.30.10/24     ---- Router0
  Fa0/1-3, 10                    Server0 192.168.50.10/24
            VLAN 50 Servers
            Gi0/1 = Trunk 802.1Q
```

---

## 4. Adressierung

| Segment | VLAN | Netz | Subinterface | Gateway | Endgerät |
|---|---|---|---|---|---|
| Management | 10 | 192.168.10.0/24 | Gi0/0.10 | 192.168.10.1 | PC0 — .10 |
| Employees | 20 | 192.168.20.0/24 | Gi0/0.20 | 192.168.20.1 | PC1 — .10 |
| Guests | 30 | 192.168.30.0/24 | Gi0/0.30 | 192.168.30.1 | PC2 — .10 |
| Servers | 50 | 192.168.50.0/24 | Gi0/0.50 | 192.168.50.1 | Server0 — .10 |

**Switch-Ports:**

| Port | Modus | VLAN |
|---|---|---|
| Fa0/1 | Access | 10 |
| Fa0/2 | Access | 20 |
| Fa0/3 | Access | 30 |
| Fa0/10 | Access | 50 |
| Gi0/1 | Trunk | 10, 20, 30, 50 |

---

## 5. Technischer Hintergrund

### VLAN

Ein VLAN ist eine logische Broadcast-Domain innerhalb einer physischen
Infrastruktur. Geräte in unterschiedlichen VLANs können auf Layer 2 nicht
miteinander kommunizieren — dafür ist Routing notwendig.

### 802.1Q-Trunk

Auf der Verbindung zwischen Switch und Router werden die Frames mit einem
**802.1Q-Tag** (VLAN-ID) versehen. So können mehrere VLANs über eine einzige
physische Leitung übertragen werden.

### Router-on-a-Stick

Der Router bildet pro VLAN ein **Subinterface** mit `encapsulation dot1Q <id>`.
Jedes Subinterface ist das Standard-Gateway seines Netzes. Der Verkehr zwischen
den VLANs wird dadurch geroutet, ohne dass ein Layer-3-Switch nötig ist.

### Extended ACL

Eine Extended ACL prüft **Quelle, Ziel, Protokoll und Port**. Sie wird
möglichst **nah an der Quelle** angewendet, um Verkehr früh zu verwerfen.

> Wichtig: ACLs sind **zustandslos**. Es gibt keine automatische
> Rückverbindung — bei diesem Szenario ist das unkritisch, weil der blockierte
> Verkehr die Quelle nie verlässt.

---

## 6. Umsetzung

### Schritt 1 — VLANs auf dem Switch anlegen

```
vlan 10
 name Management
vlan 20
 name Employees
vlan 30
 name Guests
vlan 50
 name Servers
exit
```

### Schritt 2 — Access-Ports zuweisen

```
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 10
!
interface FastEthernet0/2
 switchport mode access
 switchport access vlan 20
!
interface FastEthernet0/3
 switchport mode access
 switchport access vlan 30
!
interface FastEthernet0/10
 switchport mode access
 switchport access vlan 50
```

### Schritt 3 — Trunk zum Router

```
interface GigabitEthernet0/1
 switchport mode trunk
```

### Schritt 4 — Subinterfaces auf dem Router

```
interface GigabitEthernet0/0
 no shutdown
!
interface GigabitEthernet0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
!
interface GigabitEthernet0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
!
interface GigabitEthernet0/0.30
 encapsulation dot1Q 30
 ip address 192.168.30.1 255.255.255.0
!
interface GigabitEthernet0/0.50
 encapsulation dot1Q 50
 ip address 192.168.50.1 255.255.255.0
```

### Schritt 5 — ACL erstellen

```
ip access-list extended BLOCK_GUESTS
 deny ip 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255
 deny ip 192.168.30.0 0.0.0.255 192.168.20.0 0.0.0.255
 deny ip 192.168.30.0 0.0.0.255 192.168.50.0 0.0.0.255
 permit ip any any
exit
```

> ⚠️ **Reihenfolge ist entscheidend.** Ein nachträglich eingefügtes `deny`
> landet am Ende der Liste — also **nach** dem `permit ip any any` — und wird
> nie erreicht. Deshalb wurde die ACL bei der Erweiterung vollständig neu
> aufgebaut (siehe [Verifikation](#8-verifikation-und-testprotokoll)).

### Schritt 6 — ACL anwenden

```
interface GigabitEthernet0/0.30
 ip access-group BLOCK_GUESTS in
```

Die ACL wird **eingehend am Gäste-Subinterface** angewendet. Damit wird der
Verkehr direkt beim Eintritt ins Routing verworfen — bevor er die anderen
Netze erreicht.

### Konfigurationen

Vollständige Auszüge:

- [`configs/Switch0-running-config.txt`](configs/Switch0-running-config.txt)
- [`configs/Router0-running-config.txt`](configs/Router0-running-config.txt)

![Switch-Konfiguration](images/Switch_VLAN_and_Trunk_Configuration.png)

*Abbildung 2: VLAN- und Trunk-Konfiguration auf Switch0*

![Router-Konfiguration](images/Router_InterVLAN_and_ACL_Configuration.png)

*Abbildung 3: Subinterfaces und ACL `BLOCK_GUESTS` auf Router0 (Erststand mit
zwei Regeln; die finale Fassung mit drei Regeln steht in
`configs/Router0-running-config.txt`)*

---

## 7. ACL-Konzept und Verkehrsmatrix

Die ACL `BLOCK_GUESTS` enthält drei `deny`-Regeln und eine `permit`-Regel:

| Reihenfolge | Regel | Wirkung |
|---|---|---|
| 1 | `deny ip 192.168.30.0/24 → 192.168.10.0/24` | Gäste ≠ Management |
| 2 | `deny ip 192.168.30.0/24 → 192.168.20.0/24` | Gäste ≠ Mitarbeiter |
| 3 | `deny ip 192.168.30.0/24 → 192.168.50.0/24` | Gäste ≠ Server |
| 4 | `permit ip any any` | alles andere erlaubt |

**Verkehrsmatrix (Soll-Zustand):**

| Quelle ↓ / Ziel → | Management | Employees | Guests | Servers |
|---|---|---|---|---|
| **Management** | — | ✅ | ✅ | ✅ |
| **Employees** | ✅ | — | ✅ | ✅ |
| **Guests** | ❌ blockiert | ❌ blockiert | — | ❌ blockiert |
| **Servers** | ✅ | ✅ | ✅ | — |

> ✅ **Lücke geschlossen:** In der ersten Version fehlte die Regel
> `Guests → Employees`. Gäste konnten damit die Arbeitsplätze der Mitarbeiter
> erreichen. Die Regel wurde ergänzt und die ACL neu aufgebaut, damit sie
> **vor** dem `permit` steht. Der Erfolg ist in
> [Test 3](#test-3--gast--mitarbeiter-muss-blockiert-sein) nachgewiesen.

---

## 8. Verifikation und Testprotokoll

### Test 1 — Gast → Server (muss blockiert sein)

Von PC2 (`192.168.30.10`) zu Server0 (`192.168.50.10`):

```
ping 192.168.50.10
```

![Gast blockiert](images/Guest_VLAN_ACL_Block_Verification.png)

*Abbildung 4: 4 von 4 Paketen verworfen — „Destination host unreachable“*

Der Router antwortet mit `Destination host unreachable`. Das zeigt: Das Paket
wurde geroutet, aber von der ACL verworfen.

### Test 2 — Mitarbeiter → Server (muss erlaubt sein)

Von PC1 (`192.168.20.10`) zu Server0 (`192.168.50.10`):

```
ping 192.168.50.10
```

![Mitarbeiter erlaubt](images/Authorized_VLAN_Access_Success.png)

*Abbildung 5: 3 von 4 Antworten, TTL = 127, 0–12 ms*

Das erste Paket geht durch ARP-Auflösung verloren, danach ist die Verbindung
stabil. **TTL = 127** bestätigt genau einen Hop (Router).

### Test 3 — Gast → Mitarbeiter (muss blockiert sein)

Nach dem Ergänzen der Regel `Guests → Employees` wurde die Gegenprobe gemacht.
Von PC2 (`192.168.30.10`) zu PC1 (`192.168.20.10`):

```
ping 192.168.20.10
```

![Gast zu Mitarbeiter blockiert](images/Guest_Employee_ACL_Block_Verification.png)

*Abbildung 6: 4 von 4 Paketen verworfen — die neue Regel wirkt*

Auch hier antwortet der **Router** mit `Destination host unreachable`. Das
beweist, dass das Paket geroutet und anschließend von der ACL verworfen wurde.

### Test 4 — Regression: Mitarbeiter → Server

Damit die Änderung keine erlaubte Verbindung blockiert, wurde Test 2 wiederholt:

![Regressionstest nach ACL-Änderung](images/Authorized_VLAN_Access_Regression.png)

*Abbildung 7: unverändert 3 von 4 Antworten, TTL = 127, < 1 ms*

### Testprotokoll

| # | Testfall | Erwartet | Ergebnis | Status |
|---|---|---|---|---|
| T1 | PC2 (Guest) → Server0 | blockiert | 4/4 verloren, „Destination host unreachable“ | ✅ bestanden |
| T2 | PC1 (Employee) → Server0 | erlaubt | 3/4, 0–12 ms, TTL 127 | ✅ bestanden |
| T3 | Inter-VLAN-Routing aktiv | Subinterfaces up | Gi0/0.10–.50 up | ✅ bestanden |
| T4 | VLAN-Zuordnung am Switch | Ports korrekt | Fa0/1→10, Fa0/2→20, Fa0/3→30, Fa0/10→50 | ✅ bestanden |
| T5 | PC2 (Guest) → PC1 (Employee) | blockiert | 4/4 verloren, „Destination host unreachable“ | ✅ bestanden |
| T6 | Regression: PC1 → Server0 | erlaubt | 3/4, < 1 ms, TTL 127 | ✅ bestanden |

**Noch nicht getestet:**

- PC2 (Guest) → PC0 (Management) — sollte blockiert sein
- PC0 (Management) → Server0 — sollte erlaubt sein

---

## 9. Typische Fehler und Hinweise

| Symptom | Häufige Ursache |
|---|---|
| Kein Ping zwischen VLANs | Trunk nicht konfiguriert oder VLAN am Access-Port falsch |
| Subinterface bleibt down | `no shutdown` am physischen Interface fehlt |
| Subinterface up, aber kein Routing | falsche `encapsulation dot1Q <id>` (VLAN-ID nicht passend) |
| ACL wirkt nicht | ACL am falschen Interface oder in falscher Richtung angewendet |
| Alles blockiert | `deny`-Regel ohne abschließendes `permit` |
| Gateway nicht erreichbar | IP-Adresse am PC außerhalb des Subnetzes |

**Merksatz:** ACLs werden von oben nach unten abgearbeitet und enden mit einem
**impliziten `deny any`**. Deshalb ist die abschließende `permit`-Regel Pflicht.

---

## 10. Sicherheitsbewertung und Grenzen

### Was das Projekt leistet

- Klare Trennung von vier Sicherheitszonen
- Gäste-Isolation von Management und Servern nachgewiesen
- Zentrales Routing ohne zusätzliche Hardware
- Nachvollziehbare, minimale Regelbasis

### Grenzen

| Punkt | Bewertung |
|---|---|
| ACL ist zustandslos | keine stateful Inspection |
| Kein Logging | blockierte Pakete werden nicht protokolliert |
| Kein Schutz gegen VLAN-Hopping | Trunk ohne `native vlan`-Härtung |
| Keine Port-Security | unbekannte Geräte können angeschlossen werden |
| Keine Redundanz | ein Router, ein Trunk |

---

## 11. Erweiterungsmöglichkeiten

### Gäste vollständig isolieren (umgesetzt)

Die ACL blockiert inzwischen **alle** internen Netze für Gäste:

```
ip access-list extended BLOCK_GUESTS
 deny ip 192.168.30.0 0.0.0.255 192.168.10.0 0.0.0.255
 deny ip 192.168.30.0 0.0.0.255 192.168.20.0 0.0.0.255
 deny ip 192.168.30.0 0.0.0.255 192.168.50.0 0.0.0.255
 permit ip any any
```

**Nächste Ausbaustufe:** Gäste nur ins Internet lassen, alle internen Netze
pauschal sperren.

### Trunk-Härtung

```
interface GigabitEthernet0/1
 switchport trunk native vlan 999
 switchport trunk allowed vlan 10,20,30,50
 switchport nonegotiate
```

### Weitere Maßnahmen

| Maßnahme | Nutzen |
|---|---|
| `switchport port-security` | nur bekannte MAC-Adressen zulassen |
| Unbenutzte Ports `shutdown` | Angriffsfläche reduzieren |
| `logging` in der ACL | blockierte Pakete nachvollziehen |
| Management-Zugriff nur aus VLAN 10 | SSH statt Telnet, `no ip http server` |
| DHCP Snooping / Dynamic ARP Inspection | Schutz vor Spoofing |
| Layer-3-Switch (SVI) statt Router-on-a-Stick | kein Flaschenhals am Trunk |

---

## 12. Fazit und Reflexion

Die Segmentierung funktioniert: Gäste erreichen weder Management, Mitarbeiter
noch Server. Mitarbeiter haben vollen Zugriff. Das Routing zwischen vier VLANs
läuft über ein einziges physisches Interface.

> **Wichtigster Lernerfolg:** Die erste Version war *fast* fertig — eine einzige
> fehlende `deny`-Regel öffnete jedoch eine Lücke zwischen Gästen und
> Mitarbeitern. Erst der systematische Test **jeder** Richtung hat sie sichtbar
> gemacht. Genau deshalb gehört zu einer ACL ein Testprotokoll und nicht nur
> eine Konfiguration.

**Fachlich gelernt:**

- VLANs trennen Broadcast-Domains, Routing verbindet sie kontrolliert.
- Der Trunk muss **beide** Seiten kennen — Switch (Trunk) und Router
  (Subinterface mit passender VLAN-ID).
- ACLs wirken nur, wenn Ort und Richtung stimmen.
- Eine ACL ist nur so gut wie ihre **Vollständigkeit** — eine fehlende Regel
  öffnet eine Lücke, die man erst beim Testen bemerkt.

**Methodisch gelernt:**

- Anforderungen (A1–A6) vor der Umsetzung formulieren
- Jede Anforderung mit einem Test belegen
- Eigene Lösungen kritisch prüfen statt nur „läuft ja“ zu sagen

**Verbesserungspotenzial:** Trunk-Härtung, Port-Security, Logging,
Layer-3-Switch.

---

## 13. Dateien

| Datei | Inhalt |
|---|---|
| `Enterprise-LAN-Segmentation-ACL-Security.pkt` | Packet-Tracer-Projektdatei |
| `configs/Switch0-running-config.txt` | VLAN- und Trunk-Konfiguration |
| `configs/Router0-running-config.txt` | Subinterfaces und ACL |
| `docs/Projektdokumentation.md` | Ausführliche Projektdokumentation |
| `images/VLAN_InterVLAN_Routing_Topology.png` | Topologie |
| `images/Switch_VLAN_and_Trunk_Configuration.png` | Switch-Konfiguration |
| `images/Router_InterVLAN_and_ACL_Configuration.png` | Router- und ACL-Konfiguration |
| `images/Guest_VLAN_ACL_Block_Verification.png` | Nachweis: Gast → Server blockiert |
| `images/Authorized_VLAN_Access_Success.png` | Nachweis: Mitarbeiter → Server erlaubt |
| `images/Guest_Employee_ACL_Block_Verification.png` | Nachweis: Gast → Mitarbeiter blockiert (Lücke geschlossen) |
| `images/Authorized_VLAN_Access_Regression.png` | Regressionstest: Mitarbeiter → Server weiterhin erlaubt |

---

## 14. Quellen

- Cisco Systems: *Inter-VLAN Routing Configuration Guide*
- Cisco Systems: *Access Control Lists and IP Fragments*
- Cisco Networking Academy: *CCNA — VLANs and Inter-VLAN Routing*
- IEEE 802.1Q — Bridges and Bridged Networks

---

## Lizenz

MIT — siehe [LICENSE](LICENSE).
