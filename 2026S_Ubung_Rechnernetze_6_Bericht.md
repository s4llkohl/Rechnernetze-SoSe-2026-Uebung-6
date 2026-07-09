# Rechnernetze 2026-SS - Übungsblatt 06

`#19D9DA - s4joregn`

## Aufgabe 1: Konzepte

### a)

Erklären Sie in eigenen Worten, was Sliding-Window, TCP Tahoe, TCP Reno und TCP Vegas sind, wie
sie funktionieren, und wofür man diese Techniken braucht. Schreiben Sie ihre Beschreibung in eine
Textdatei oder PDF und zeichnen Sie mindestens eine Grafik, die irgendeines dieser Konzepte verdeutlicht.

- **Sliding-Window** wird verwendet, um die Bandbreite eines Netzes besser ausnutzen zu können. Ohne Sliding Window müsste nach jedem Senden auf ein ACK gewartet werden. Das Prinzip legt eine Window-Size fest, mit der Pakete ohne direkte Antwort gesendet werden können. Bei einer Bestätigung wandert das Fenster weiter.
- **TCP Tahoe** erkennt Datenverlust durch Fehler und bremst den Sender radikal ab, indem das Staufenster sofort auf das Minimum zurückgesetzt wird.
- **TCP Reno** optimiert den Datenfluss, indem es bei kleinen Fehlern das Fenster nur halbiert (Fast Recovery) statt komplett von vorne zu beginnen.
- **TCP Vegas** agiert vorausschauend und drosselt das Tempo bereits bei längeren Paket-Laufzeiten, noch bevor es überhaupt zu Datenverlusten kommt.

### b)

Schreiben Sie eine Liste aller Protokolle, die in der Vorlesung vorgekommen sind, und in welcher Schicht
des ISO/OSI-Modells diese sich befinden (mit kurzer Begründung).

| OSI-Schicht | Einordnung                       | TCP/IP-Modell         | Einordnung  | Protokollbeispiele                                                                                   | Einheiten                          | Kopplungselemente                                |
| :---------- | :------------------------------- | :-------------------- | :---------- | :--------------------------------------------------------------------------------------------------- | :--------------------------------- | :----------------------------------------------- |
| **7**       | Anwendung<br>(Application)       | Anwendungs-orientiert | Anwendung   | HTTP, HTTPS<br>FTP, TFTP<br>DNS, DHCP\*<br>SMTP, IMAP, POP3, XMPP, MQTT<br>LDAP<br>RTP               | Daten                              | Gateway, Proxy, Content-Switch, Layer-4-7-Switch |
| **6**       | Darstellung<br>(Presentation)    | Anwendungs-orientiert | Anwendung   | TLS, SSL, MIME, ASCII, JPEG                                                                          | Daten                              | Gateway, Proxy                                   |
| **5**       | Sitzung<br>(Session)             | Anwendungs-orientiert | Anwendung   | RPC, NetBIOS, SOCKS, NetBEUI                                                                         | Daten                              | Gateway, Proxy                                   |
| **4**       | Transport<br>(Transport)         | Transport-orientiert  | Transport   | TCP<br>UDP<br>SCTP<br>SPX                                                                            | TCP = Segmente<br>UDP = Datagramme | Layer-4-Switch                                   |
| **3**       | Vermittlung / Paket<br>(Network) | Transport-orientiert  | Internet    | IP<br>ICMP<br>IGMP<br>IPsec<br>IPX                                                                   | Pakete                             | Router, Layer-3-Switch                           |
| **2**       | Sicherung<br>(Data Link)         | Transport-orientiert  | Netzzugriff | Punkt-zu-Punkt<br>IEEE 802.3 (Ethernet)<br>IEEE 802.11 (WLAN)<br>MAC<br>FDDI<br>Token Ring<br>ARCNET | Frames                             | Bridge, Layer-2-Switch, Wireless Access Point    |
| **1**       | Bitübertragung<br>(Physical)     | Transport-orientiert  | Netzzugriff | Ende-zu-Ende<br>Multihop<br>1000BASE-T<br>Glasfaser<br>ARCNET<br>Token Ring                          | Bits / Symbole                     | Kabel, Repeater, Hub, Antenne, Äther             |

## Aufgabe 2: Nmap

Finden Sie folgende Dinge mithilfe von Nmap heraus. Falls Sie Windows verwenden, werden Sie eventuell
zusätzlich dieses Tool benötigen, das Ihnen Informationen über IP-Adressen liefern kann. Verwenden Sie
es mit „whois <ip- adresse>“. Beschreiben Sie die einzelnen Nmap-Befehle und deren Befehlselemente (-v,
-T4, etc.), die sie verwendet haben. Sehen Sie sich dazu auch in Wireshark die Pakete an, die dabei
gesendet werden.

### a)

Wie viele Hosts befinden sich in ihrem lokalen Klasse-C-Netz?

```
nmap -sn -v 192.168.178.0/24

Nmap done: 256 IP addresses (4 hosts up) scanned in 2.52 seconds
```

### b)

Welches Betriebssystem wird von scanme.nmap.org verwendet?

```
nmap -O -v scanme.nmap.org

Aggressive OS guesses: Linux 2.6.32 (92%), Linux 2.6.32 or 3.10 (92%), Linux 4.4 (92%), Linux 2.6.32 - 2.6.35 (91%), Linux 2.6.32 - 2.6.39 (90%), Linux 2.6.32 - 3.0 (89%), Linux 5.0 - 5.4 (89%), Linux 3.11 - 4.1 (89%), Linux 3.2 - 3.8 (89%), Linux 2.6.18 (89%)
No exact OS matches for host
```

### c)

An welchem Datum wurde die Webseite nmap.org registriert?

```
whois nmap.org

Creation Date: 1999-01-18T05:00:00Z
```

### d)

Wie kann man möglichst effektiv eine größere Menge an Adressen nach offenen TCP-Ports scannen?

```
nmap -sS -p 80,443 --min-rate 5000 -n -Pn 192.168.178.0/24
```

### e)

Wie funktioniert der SYN-Scan und für was kann man ihn verwenden?

```
1. Scanner sendet ein SYN-Paket.
2. Ziel antwortet mit einem SYN-ACK-Paket (Port ist geöffnet). oder Zielsystem antwortet direkt mit einem RST-Paket (Port ist geschlossen)
3. Wenn offen: Scanner sendet sofort ein RST-Paket (Reset), anstatt mit einem ACK zu antworten. Die Verbindung wird sofort geschlossen
```

### f)

Welches sind die offenen Ports, die bei Ihren bisherigen Nmap-Scans am häufigsten auftreten, und wofür
werden sie verwendet?

```
22: SSH
80: HTTP
443: HTTPS
```

## Aufgabe 3: DHCP

### a)

Erkären Sie, anhand eines anschaulichen Beispiels, wofür das DHCP-Protokoll verwendet wird.

```
Ein Smartphone ist mit einem neuen Netzwerk verbunden. Damit man die Adressen nicht manuell eingeben muss, ginbt es einen DHCP Server. Das Smartphone fragt an und bekommt dann automatisch IP Adresse, Subnetzmaske, Gateway und DNS-Serveradresse zurück.
```

### b)

Stellen Sie eine Situation her, in der in Ihrem Netzwerk DHCP-Pakete ausgetauscht werden. Nutzen Sie
Wireshark, um mindestens vier DHCP-Pakete aufzuzeichnen. Verwenden Sie dabei einen geeigneten
Capture-Filter, sodass die PCAP-Datei ausschließlich DHCP-Pakete enthält. Geben Sie den verwendeten
Capture-Filter an.

```
Filter: dhcp

DHCP DISCOVER
DHCP OFFER
DHCP REQUEST
DHCP ACK
```

### c)

Erklären Sie anhand von Screenshots der „Packet Details“ (der Bereich links unten in Wireshark) mit
eigenen Worten, wie das Protokoll funktioniert. Beschreiben Sie dafür,

- 1. Welche Aufgaben die einzelnen Nachrichten erfüllen.
- 2. Welche Informationen in den jeweiligen Nachrichten übertragen werden und wie Diese genutzt werden.

```
DHCP DISCOVER (Broadcast): Der Client ruft ins Netzwerk: "Ich bin neu hier und brauche eine IP-Adresse! Ist da ein Server?" Da er noch keine IP hat, wird dies an alle Geräte gesendet (255.255.255.255).

DHCP OFFER (Unicast oder Broadcast): Der DHCP-Server antwortet: "Ja, ich bin hier. Ich hätte die IP-Adresse 192.168.1.50 für dich frei." Dieses Paket enthält auch Subnetzmaske, Gateway und DNS-Server.

DHCP REQUEST (Broadcast): Der Client antwortet: "Das Angebot für die 192.168.1.50 nehme ich gerne an!" Dies wird als Broadcast gesendet, damit eventuelle andere DHCP-Server im Netz wissen, dass ihr Angebot abgelehnt wurde.

DHCP ACK (Acknowledgment - Unicast oder Broadcast): Der Server bestätigt final: "Alles klar, die IP gehört jetzt offiziell für die nächsten 24 Stunden dir. Du darfst sie ab jetzt nutzen."

DHCP NAK (Negative Acknowledgment): Der Server sagt: "Nein, diese IP darfst du nicht haben." Das passiert, wenn die Lease-Zeit abgelaufen ist oder der Client eine IP anfordert, die mittlerweile an ein anderes Gerät vergeben wurde. Der Client muss den Prozess von vorne starten.

DHCPDECLINE: Der Client sagt zum Server: "Ich kann diese IP nicht annehmen." Dies geschieht, wenn der Client nach dem Erhalt der IP per ARP-Abfrage prüft, ob die IP bereits im Netz existiert, und feststellt, dass sie unerlaubt doppelt belegt ist (IP-Konflikt).

 DHCP RELEASE: Der Client teilt dem Server freiwillig mit: "Ich melde mich ordnungsgemäß ab und gebe meine IP-Adresse vorzeitig wieder frei.".

 DHCPINFORM: Der Client hat bereits eine manuell (statisch) eingestellte IP-Adresse, fragt den DHCP-Server aber nach zusätzlichen Parametern (wie der IP des lokalen DNS-Servers, NTP-Zeitservers oder WPAD für Proxy-Einstellungen). Der Server antwortet darauf direkt mit einem DHCPACK, ohne eine IP zu vergeben.
```

## Aufgabe 4: Routing

### a)

Erklären Sie in eigenen Worten, wie mithilfe des Bellman-Ford-Algorithmus Distanz-Vektor basierte
Routingtabellen berechnet werden können. Gehen Sie dabei auf das unten stehende Netzwerkbeispiel ein
und erläutern Sie die einzelnen Schritte des Verfahrens.
Die Knoten stellen dabei Netzwerke dar, die Kanten die Kosten einer direkten Verbindung zwischen zwei
Netzwerken.
Vergleichen Sie das Distanz-Vektor Verfahren anschließend mit Link-State basierten Verfahren und
erläutern Sie die wesentlichen Unterschiede. Gibt es Anwendungsfälle in denen eine hybride Nutzung
beider Verfahren sinnvoll wäre?

```
Distanz-Vektor-Routing (z. B. RIP / Bellman-Ford)
Prinzip: Router kennen anfangs nur direkte Nachbarn und deren Kosten.
Ablauf: Nachbarn tauschen regelmäßig Routingtabellen aus und aktualisieren Pfade bei günstigeren Alternativen.
Konvergenz: Der Prozess wiederholt sich, bis alle kürzesten Wege im Netz gefunden sind.
Beispiel: Router A wechselt vom direkten Weg zu C (Kosten 23) auf den Weg über B (Kosten 5), sobald er B's Daten erhält.

Vergleich: Distanz-Vektor vs. Link-State (Dijkstra)
Link-State: Kennt die gesamte Netzwerktopologie, konvergiert schneller und vermeidet Schleifen, braucht aber mehr Speicher/Rechenleistung.
Distanz-Vektor: Einfacher aufgebaut, ideal für kleine Netze, reagiert aber langsamer auf Topologieänderungen.

Hybrider Ansatz (z. B. bei neuen Routern)
Initialisierung: Link-State liefert dem neuen Router sofort ein vollständiges Netzabbild.
Betrieb: Distanz-Vektor übernimmt danach den ressourcensparenden Austausch bei Änderungen mit Nachbarn.
```

### b)

Bestimmen Sie die Routingtabellen in jedem Schritt, indem Sie den Distanz-Vektor-basierten
Algorithmus anwenden. Geben Sie danach den kostengünstigsten Weg von Router „z“ zu Router „x“ an.
Sie können die Lösungen einfach direkt in die Tabellen der PDF einfügen und diese in den Pull Request
hinzufügen.

```mermaid
graph LR
    X --- |3| Y
    Y --- |1| Z
    Z --- |7| X
```

#### Von x:

| von x    | via x | via y | via z |
| -------- | ----- | ----- | ----- |
| **zu x** | /     | /     | /     |
| **zu y** | /     | 3     |       |
| **zu z** | /     |       | 7     |

| von x    | via x | via y | via z |
| -------- | ----- | ----- | ----- |
| **zu x** | /     | /     | /     |
| **zu y** | /     | 3     |       |
| **zu z** | /     | 4     | 7     |

| von x    | via x | via y | via z |
| -------- | ----- | ----- | ----- |
| **zu x** | /     | /     | /     |
| **zu y** | /     | 3     | 8     |
| **zu z** | /     |       | 7     |

#### Von y:

| von y    | via x | via y | via z |
| -------- | ----- | ----- | ----- |
| **zu x** | 3     | /     |       |
| **zu y** | /     | /     | /     |
| **zu z** |       | /     | 1     |

| von y    | via x | via y | via z |
| -------- | ----- | ----- | ----- |
| **zu x** | 3     | /     |       |
| **zu y** | /     | /     | /     |
| **zu z** | 10    | /     | 1     |

| von y    | via x | via y | via z |
| -------- | ----- | ----- | ----- |
| **zu x** | 3     | /     | 8     |
| **zu y** | /     | /     | /     |
| **zu z** | 10    | /     | 1     |

#### Von z:

| von z    | via x | via y | via z |
| -------- | ----- | ----- | ----- |
| **zu x** | 7     |       | /     |
| **zu y** |       | 1     | /     |
| **zu z** | /     | /     | /     |

| von z    | via x | via y | via z |
| -------- | ----- | ----- | ----- |
| **zu x** | 7     | 4     | /     |
| **zu y** |       | 1     | /     |
| **zu z** | /     | /     | /     |

| von z    | via x | via y | via z |
| -------- | ----- | ----- | ----- |
| **zu x** | 7     | 4     | /     |
| **zu y** | 10    | 1     | /     |
| **zu z** | /     | /     | /     |

#### Kostengünstigster Weg von z zu x ist 4

### c)

Die Kosten zwischen „x“ und „y“ steigen nun von 3 auf 7. Berechnen Sie die neuen Routingtabellen.
Ändert sich der kostengünstigste Pfad von „z“ nach „x“?

```mermaid
graph LR
    X --- |7| Y
    Y --- |1| Z
    Z --- |7| X
```

#### Von x:

| von x    | via x | via y | via z |
| -------- | ----- | ----- | ----- |
| **zu x** | /     | /     | /     |
| **zu y** | /     | 7     |       |
| **zu z** | /     |       | 7     |

| von x    | via x | via y | via z |
| -------- | ----- | ----- | ----- |
| **zu x** | /     | /     | /     |
| **zu y** | /     | 7     | 8     |
| **zu z** | /     |       | 7     |

| von x    | via x | via y | via z |
| -------- | ----- | ----- | ----- |
| **zu x** | /     | /     | /     |
| **zu y** | /     | 7     | 8     |
| **zu z** | /     | 8     | 7     |

#### Von y:

| von y    | via x | via y | via z |
| -------- | ----- | ----- | ----- |
| **zu x** | 7     | /     |       |
| **zu y** | /     | /     | /     |
| **zu z** |       | /     | 1     |

| von y    | via x | via y | via z |
| -------- | ----- | ----- | ----- |
| **zu x** | 7     | /     |       |
| **zu y** | /     | /     | /     |
| **zu z** | 14    | /     | 1     |

| von y    | via x | via y | via z |
| -------- | ----- | ----- | ----- |
| **zu x** | 7     | /     | 8     |
| **zu y** | /     | /     | /     |
| **zu z** | 14    | /     | 1     |

#### Von z:

| von z    | via x | via y | via z |
| -------- | ----- | ----- | ----- |
| **zu x** | 7     |       | /     |
| **zu y** |       | 1     | /     |
| **zu z** | /     | /     | /     |

| von z    | via x | via y | via z |
| -------- | ----- | ----- | ----- |
| **zu x** | 7     | 8     | /     |
| **zu y** |       | 1     | /     |
| **zu z** | /     | /     | /     |

| von z    | via x | via y | via z |
| -------- | ----- | ----- | ----- |
| **zu x** | 7     | 8     | /     |
| **zu y** | 14    | 1     | /     |
| **zu z** | /     | /     | /     |

#### Kostengünstigster Weg von z zu x ist 7

### d)

Sehen Sie sich den unteren Graphen an. Router „D“ fällt nun auf einmal aus. Vergleichen Sie, für
Distanz-Vektor basierte Verfahren und Link-State basierte Verfahren, ob und wann die anderen Router
merken, dass keine Verbindung mehr zu „D“ möglich ist

```mermaid
graph LR
    A --- |3| B
    B --- |6| C
    B --- |1| D
    B --- |2| E
    C --- |2| D
    D --- |1| E
    E --- |2| A
```

```
 Distanz-Vektor-Verfahren
 Erkennung: Zuerst bemerken nur die direkten Nachbarn (B, C, E) den Ausfall.
 Verbreitung: Information wandert langsam und schrittweise über periodische Tabellen-Updates von Nachbar zu Nachbar.
 Problem: Hohe Konvergenzzeit. Es drohen temporäre Routing-Schleifen und das Count-to-Infinity-Problem (z. B. B und C verweisen im Kreis nacheinander auf D).

 Link-State-Verfahren
 Erkennung: Direkte Nachbarn (B, C, E) registrieren den Ausfall sofort.
 Verbreitung: Nachbarn senden augenblicklich eine Link-State-Meldung (LSA) per Flood an alle Router im Netz.
 Ablauf: Jeder Router aktualisiert sofort seine Topologiekarte und berechnet die Wege neu via Dijkstra-Algorithmus.
 Vorteil: Extrem schnelle Konvergenz und effektive Vermeidung von Routing-Schleifen
```
