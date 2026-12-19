# Lastenheft — Open NET nftables Adapter

**Version:** 0.1.0

**Status:** Draft

**Datum:** 2026-12-18

<!--
**Version:** 0.1.0 (`Major.Minor.Patch`). Ab `Accepted` ist der Bump der
Fußabdruck des Change Requests; **welche Stelle** steigt, deklariert dein Repo
in `harness/conventions.md`.
-->

<!--
**Status:** Draft | In Review | Accepted — gilt dem **Dokument**, nicht der
einzelnen Anforderung. Vor `Accepted` frei änderbar, ohne Change Request, ohne
Historie-Zeile; ab `Accepted` ist jede Änderung eine Vertragsänderung.
-->

## 1. Zweck und Geltungsbereich

Open NET nftables Adapter ist eine unabhängig veröffentlichbare Bibliothek zur Provisionierung
genehmigter Kommunikationsregeln in Linux-nftables. Open NET bestimmt Sollzustand, Freigaben,
Übernahme und Verifikation; der Adapter setzt ausschließlich die freigegebene Zielvorgabe um und
implementiert den produktunabhängigen Zielvertrag des Open-Net-Frameworks (LH-FA-13 des
Open-Net-Lastenhefts). Keine eigene Runtime, keine eigene Datenbank, keine Änderungen am Kern.

Der Adapter adressiert nftables **als Netzwerk-Zielsystem** über die nftables-Schnittstelle des
Kernels (Netlink-Batches; als Kandidat auch über das `nft`-Werkzeug). Er verwaltet erlaubende
Zugriffsregeln in einer eigenen, je Zielbindung benannten Tabelle samt ihrer Ketten, Regeln und
Basis-Hooks; fremde Tabellen und Regeln bleiben unberührt. Routing, NAT, Load Balancing und
allgemeine Systemverwaltung sind nicht Gegenstand.

Bezugsgrundlage: <https://github.com/ida-open/open-net> (LH-FA-06, LH-FA-07, LH-FA-08, LH-FA-09,
LH-FA-13 des Open-Net-Lastenhefts; die Port-Verträge der BLF-Provisionierung). 

**Geltungsbereich im Ziel:**

- Ein nftables-Filter (Kernel-Regelwerk eines Hosts oder Containers) je Zielbindung.
- Ein Host ist kein Open-NET-Mandant; die Mandanten der Open-NET-Installation gehören zu deren
  Datenhaltung, welchen ein Auftrag meint, trägt der Aufruf.
- Physisches Löschen von fremdem Regelbestand ist nicht vorgesehen.

## 2. Stakeholder

| Stakeholder            | Erwartung                                             |
| ---------------------- | ----------------------------------------------------- |
| Maintainer             | Unabhängige Releases                                  |
| Netzwerkbetrieb        | Kontrollierte Änderungen und Schutz des Fremdbestands |
| Informationssicherheit | Least Privilege, Entzug, Funktionstrennung            |
| Open-NET-Integratoren  | Stabile Ports, unabhängige Bibliothek                 |
| Auditoren              | Nachvollziehbare Zielzustände                         |

## 3. Funktionale Anforderungen

<!--
Regeln dieser Sektion: ID-Schema `LH-FA-<NN>`. Jede Anforderung trägt drei
Pfade — Happy · Boundary · Negative — plus Out-of-Scope. Eine Anforderung,
deren Bedarf ersatzlos entfällt, wird nicht gelöscht, sondern trägt den
Vermerk *zurückgezogen* im Titel; die Nummer bleibt vergeben.
-->

### LH-FA-01 — Einbindung als Netzwerk-Ziel

**Beschreibung:** Der Adapter implementiert den öffentlichen Zielvertrag des Open-Net-Frameworks
ohne Änderungen am Kern; das Framework stellt das Testkit und den simulierten Netzwerk-Zieladapter
als Nachweisgegenstand, der Adapter das produktkonforme Gegenstück.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Eine kompatible Komposition. Wenn: ein Ziel registriert wird. Dann: ist
  der Zieltyp `nftables` verfügbar.
- **Boundary:** Gegeben: Mehrere Zielbindungen auf verschiedene Hosts. Wenn: Aufträge ausgeführt
  werden. Dann: bleiben Sitzungen und verwaltete Tabellen getrennt.
- **Negative:** Gegeben: Ein Kernel ohne nftables-Unterstützung oder ohne erforderliche Rechte.
  Wenn: die Bindung geprüft wird. Dann: wird der Adapter nicht freigegeben.

**Out-of-Scope:** Kernänderungen; hostübergreifende Aufträge.

### LH-FA-02 — Betreiberbindung, Host und Zugang

**Beschreibung:** Zugriffe erfolgen ausschließlich über freigegebene Gegenstellen und delegierte
technische Rechte. Die Zielbindung nennt den Verwaltungsbereich (Netzwerk-Stack, Namensraum,
verwaltete Tabelle) und die technische Identität; Zugangsdaten und Berechtigungen kommen
ausschließlich über den Secret-Port, nie aus Quelltext oder Repository.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Eine gültige Bindung. Wenn: ein Auftrag ausgeführt wird. Dann: wird nur
  der gebundene Netzwerk-Namensraum und die gebundene Tabelle angesprochen.
- **Boundary:** Gegeben: Ein Wechsel des Verwaltungsbereichs im Ziel. Wenn: derselbe Auftrag erneut
  läuft. Dann: bleibt die Zuordnung über die stabile Kennung erhalten.
- **Negative:** Gegeben: Fehlende Berechtigung am Kernel-Netlink. Wenn: ein Schreiben verlangt wird.
  Dann: werden keine Änderungen durchgeführt.

**Out-of-Scope:** Verwaltung von Host-Benutzern und Berechtigungen; Systemverwaltung des Hosts.

### LH-FA-03 — Abbildungsprüfung

**Beschreibung:** Nicht unterstützte Selektoren, Aktionen und Hook-Kombinationen werden vor
Ausführung abgelehnt; eine Vorgabe wird nie abgeschwächt, um ausführbar zu werden (LH-FA-07 des
Open-Net-Lastenhefts).

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Eine unterstützte Regelvorgabe. Wenn: die Abbildungsprüfung des
  Zielvertrags aufgerufen wird. Dann: wird sie ohne Netzwerk geprüft.
- **Boundary:** Gegeben: Ein Grenzfall. Wenn: der Vertrag ausgeführt wird. Dann: bleiben fehlende
  optionale Angaben unverändert.
- **Negative:** Gegeben: Ein nicht unterstützter Selektor oder eine nicht unterstützte Aktion.
  Wenn: die Vorgabe geprüft wird. Dann: wird sie mit Feldpfad abgewiesen.

**Out-of-Scope:** beliebige Netlink-Operationen; Stateful-Firewall-Funktionen jenseits der
freigegebenen Regeln.

### LH-FA-04 — Istzustand und Regelidentifikation

**Beschreibung:** Verwaltete Regeln werden eindeutig identifiziert; Wiederverwendung von Namen
oder Match-Ausdrücken darf keine fremden Regeln übernehmen. Stabile Kennung ist das Kernel-Handle
der Regel; Position und Reihenfolge in der Kette sind keine Kennung.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Eine verwaltete Regel. Wenn: der Istzustand gelesen wird. Dann: werden
  Kennungen, Zustand und Differenzen geliefert.
- **Boundary:** Gegeben: Eine verschobene Regel in der verwalteten Kette. Wenn: der Vorab-Abgleich
  läuft. Dann: wird sie über die stabile Kennung erkannt.
- **Negative:** Gegeben: Mehrdeutige Treffer im Vorab-Abgleich. Wenn: geschrieben werden soll.
  Dann: findet kein Schreiben statt.

**Out-of-Scope:** automatische Übernahmeentscheidung.

### LH-FA-05 — Regelanlage und -pflege

**Beschreibung:** Der Adapter legt erlaubende Regeln gemäß Auftrag in der verwalteten Tabelle an
und setzt die freigegebenen Match-Selektoren, Aktionen und Referenzen (z. B. Mengen), soweit
freigegeben.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Ein freigegebener Anlageauftrag. Wenn: er ausgeführt wird. Dann:
  entsteht genau die verlangte Regel in der gebundenen Tabelle.
- **Boundary:** Gegeben: Ein erneuter Auftrag für dieselbe Regel. Wenn: er erneut ausgeführt wird.
  Dann: entsteht keine zweite Regel.
- **Negative:** Gegeben: Ein fehlender Eigentumsnachweis. Wenn: eine fremde Regel betroffen wäre.
  Dann: verhindert der Adapter die Änderung.

**Out-of-Scope:** Connection Tracking und Stateful-Regelwerke; QoS; Regelziel jenseits erlaubender
Zugriffsregeln.

### LH-FA-06 — Entzug und Verbindungsverhalten

**Beschreibung:** Der Adapter entfernt verwaltete Regeln gemäß Auftrag. Der Entzug wirkt auf
nachfolgende Pakete; eine Zusage über die Beendigung bestehender Verbindungen wird nicht
ausgesprochen, sondern das Verhalten des Ziels im Anwendungsfall ausgewiesen (LH-FA-07 des
Open-Net-Lastenhefts).

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Eine verwaltete Regel. Wenn: ihr Entzug verlangt wird. Dann: wird sie
  entfernt und der Zielzustand gelesen.
- **Boundary:** Gegeben: Eine bereits entfernte Regel. Wenn: derselbe Auftrag wiederholt wird.
  Dann: erfolgt kein unnötiger Schreibzugriff.
- **Negative:** Gegeben: Eine fremde oder geschützte Regel. Wenn: ihr Entzug verlangt wird. Dann:
  wird sie nicht verändert.

**Out-of-Scope:** aktives Beenden bestehender Verbindungen; Eingriffe in Verbindungsstände
außerhalb des verwalteten Regelumfangs.

### LH-FA-07 — Tabellen, Ketten und Hooks

**Beschreibung:** Der Adapter verwaltet die je Zielbindung benannte eigene Tabelle mit Ketten und
Basis-Hooks (etwa Eingehend, Ausgehend, Weitergeleitet) und gleicht die Hook-Bindungen ab. Fremde
Tabellen und Ketten bleiben unverändert.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Eine freigegebene Tabelle mit Ketten. Wenn: der Abgleich läuft. Dann:
  sind die Hook-Bindungen eingerichtet und lesbar.
- **Boundary:** Gegeben: Eine fremde Tabelle oder Kette. Wenn: der Abgleich läuft. Dann: bleibt
  sie unverändert.
- **Negative:** Gegeben: Eine nicht freigegebene Tabelle oder ein fremder Netzwerk-Namensraum.
  Wenn: eine Änderung verlangt wird. Dann: wird der Auftrag abgewiesen.

**Out-of-Scope:** Anlage und Verwaltung fremder Tabellen; Flushing des gesamten Regelwerks.

### LH-FA-08 — Isolations- und Semantiknachweis

**Beschreibung:** Der Adapter weist je Ziel nach: Regelkombination, Rückverkehr und Wirkung
verwalteter Regeln; fremde additive Regeln, die eine Isolationszusage beeinträchtigen, werden
erkannt und gemeldet, nicht stillschweigend ignoriert. Eine Default-Deny-Zusage gilt nur für
einen nachweislich isolierten Verwaltungsbereich.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Ein geeigneter Verwaltungsbereich. Wenn: die Semantik nachgewiesen
  wird. Dann: ist die verwaltete Regel eingerichtet und gelesen.
- **Boundary:** Gegeben: Eine fremde additive Regel erlaubt weiteren Verkehr. Wenn: die eigene
  Regel verifiziert wird. Dann: wird keine vollständige Isolation bestätigt.
- **Negative:** Gegeben: Eine Zielkonfiguration ohne nachgewiesene Durchsetzung. Wenn: der Bereich
  für eine Isolationszusage freigegeben werden soll. Dann: wird die Freigabe verweigert.

**Out-of-Scope:** aktive Erreichbarkeitstests als Teil der Konfigurationsverifikation.

### LH-FA-09 — Bestandsaufnahme und Drift

**Beschreibung:** Der lesbare Regelbestand im zugesagten Umfang wird vollständig und ohne
Schreibzugriff erfasst; Abweichungen und verwaiste Regeln werden erkannt, fremde Regeln gemeldet
(LH-FA-08 und LH-FA-09 des Open-Net-Lastenhefts).

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Mehrere verwaltete Regeln. Wenn: der Bestand aufgezogen wird. Dann:
  werden alle Regeln im Umfang geliefert.
- **Boundary:** Gegeben: Ein unvollständiger Inventarlauf. Wenn: er ausgewertet wird. Dann: werden
  fehlende Regeln nicht als entfernt gewertet.
- **Negative:** Gegeben: Eine abgeschnittene Antwort. Wenn: sie erkannt wird. Dann: wird sie nicht
  als vollständig ausgegeben.

**Out-of-Scope:** Inventarisierung nicht lesbarer Zielbereiche; Erfassung von Konfiguration
außerhalb des Regelumfangs.

### LH-FA-10 — Sichere Auftragsausführung

**Beschreibung:** Jeder Schreibschritt respektiert die Freigabe und Sperren der ApplySession. Der
Adapter nutzt die transaktionale Batch-Semantik von nftables (Netlink-Batch); der Batch gilt erst
mit gelesenem Zielzustand als erfolgreich.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Ein freigegebener Auftrag. Wenn: ein Schreibschritt ansteht. Dann: wird
  die Sitzung vor dem Schreiben geprüft und der Batch nur vollständig ausgeführt.
- **Boundary:** Gegeben: STOP nach Teilerfolg. Wenn: die Sitzung unterbrochen wird. Dann: werden
  keine weiteren Batches begonnen; der bereits abgeschickte Batch bleibt unangetastet.
- **Negative:** Gegeben: Ein unbekannter Ausgang (Timeout nach dem Batch). Wenn: er eintritt. Dann:
  führt er nicht zu blindem Wiederholen.

**Out-of-Scope:** eigene Auftragswarteschlange; hostübergreifende Atomarität.

### LH-FA-11 — Fehler und Schutzgrenzen

**Beschreibung:** Fehler werden vertragsgemäß klassifiziert; geschützte und fremde Regeln bleiben
unberührt. Netlink- und nftables-Fehler werden auf die Fehlercodes des Vertrags abgebildet, ohne
Secrets oder interne Angaben weiterzugeben; Teilwirkungen werden nicht als vollständiger Erfolg
gemeldet.

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Ein Netlink-Fehler. Wenn: eine Antwort ausgewertet wird. Dann: wird ein
  bereinigter Vertragsfehler geliefert.
- **Boundary:** Gegeben: Ein fehlschlagender Batch nach Teilschritten. Wenn: er gemeldet wird.
  Dann: wird keine Wirkung des nicht übernommenen Zustands als Erfolg gemeldet.
- **Negative:** Gegeben: Ein Timeout nach dem Schreiben. Wenn: es eintritt. Dann: wird es als
  unbekannter Ausgang behandelt.

**Out-of-Scope:** eigene Freigabe- oder Lebenszykluslogik.

### LH-FA-12 — Eigentumsnachweis

**Beschreibung:** Der Adapter kennzeichnet verwaltete Regeln und Ketten über das Kommentarfeld
(`comment`) von nftables (fester Schlüssel, Werte aus dem Auftrag), damit Eigentumsnachweis und
freigegebener Änderungsumfang getrennt geprüft werden können (LH-FA-08 des Open-Net-Lastenhefts).

**Akzeptanzkriterien:**

- **Happy Path:** Gegeben: Eine verwaltete Regel. Wenn: sie angelegt wird. Dann: trägt sie die
  Eigentums-Merkmale.
- **Boundary:** Gegeben: Eine Regel ohne Merkmale mit gleichem Match. Wenn: der Vorab-Abgleich
  läuft. Dann: wird sie als fremd behandelt.
- **Negative:** Gegeben: Widersprüchliche oder fremde Merkmale. Wenn: sie gelesen werden. Dann:
  führt das Schreiben nicht zur Übernahme.

**Out-of-Scope:** beliebige, vom Kunden frei konfigurierbare Kommentarfelder im Ziel.

## 4. Nichtfunktionale Anforderungen und Randbedingungen

### LH-QA-01 — Sicherheit

**Anforderung:** Operation nur mit den erforderlichen Kernelrechten (Netlink-Berechtigung); keine
Erhöhung von Rechten durch den Adapter.

**Nachweis:** Negativtests für fehlende Berechtigung, fremden Namensraum und geschützte Objekte.

### LH-QA-02 — Mandantentrennung

**Anforderung:** Keine gemeinsam genutzten Sitzungen oder personenbezogenen Logs.

**Nachweis:** Zwei Bindungen und Logprüfung.

### LH-QA-03 — Ressourcenlimits

**Anforderung:** Begrenzte Antwortgrößen, Laufzeiten und Regelbestände; Kernelgrenzen (etwa
Regelanzahl und Kettenlänge) werden respektiert und gemeldet.

**Nachweis:** Grenztests; konkrete Abnahmewerte vor Freigabe festlegen.

### LH-QA-04 — Vertragskompatibilität

**Anforderung:** Öffentliche API und Ziel-Port-Contract-Testkit von Open NET verwenden.

**Nachweis:** Alle anwendbaren Vertrags- und Isolationsfälle bestehen.

### LH-QA-05 — Reale Integrationstests

**Anforderung:** Reproduzierbare nftables-Testumgebung (eigener Netzwerk-Namensraum oder
Container mit ausreichenden Rechten) mit synthetischem Regelbestand; Anlage, Abgleich, Entzug,
Drift und Wiederholung gegen den echten Kernel prüfen.

**Nachweis:** E2E-Lauf gegen gepinnte Testumgebung unter Linux (x86_64 oder arm64).

### LH-QA-06 — Dokumentation

**Anforderung:** Bindung, Rechte, unterstützte Kernel- und nftables-Versionen, Grenzen,
Semantiknachweis und Wiederanlauf dokumentieren.

**Nachweis:** Integration anhand Anleitung nachvollziehen.

### LH-QA-07 — Redaction und Bedrohungsregister

**Anforderung:** Kein Secret oder interne Fehlermeldung des Ziels in Logs, Audit oder Berichten;
Eintrag im Bedrohungsregister der Netzwerk-Zielsysteme mit den Risiken von Kernelrechten,
Namensraum-Grenzen, Fremdbestand und Drift durch externe Schreiber.

**Nachweis:** Log- und Auditprüfung; Register-Sicht.

### LH-RB-01 — Library-First

**Anforderung:** Keine eigene Runtime, Datenbank oder Kernänderung.

**Nachweis:** Abhängigkeitsprüfung.

### LH-RB-02 — Lizenz

**Anforderung:** MIT für eigenständigen Adapter vorgesehen.

**Nachweis:** Lizenzprüfung aller Abhängigkeiten und Testumgebungen.

### LH-RB-03 — Schnittstelle

**Anforderung:** nftables-Kernel-Netlink-Schnittstelle (transaktionale Batches) als Kandidat;
Zugangsdaten ausschließlich über den Secret-Port, nie aus Quelltext oder Repository.

**Nachweis:** API-Vertrag und unterstützte Kernel- und nftables-Version vor Freigabe bestätigen.

### LH-RB-04 — Rechte im Ziel

**Anforderung:** Die technische Identität erhält nur die für den Verwaltungsbereich erforderlichen
Kernelrechte; die Positivliste für Regeln, Ketten, Hooks und Namensräume ist Bestandteil der
Zielbindung; überlappende unkoordinierte Schreibbereiche werden nicht freigegeben.

**Nachweis:** Prüfung der Rechte gegen die Positivliste; Negativtest mit überhöhten Rechten und
überlappenden Bindungen.

## 5. Globale Out-of-Scope-Punkte

Routing, NAT, Load Balancing, TLS-Terminierung, Gateway-Konfiguration (Open-Net-Grenzen),
Connection Tracking und Stateful-Firewall-Funktionen, Verwaltung fremder Tabellen und des gesamten
Regelwerks, Verwaltung des Hosts und seiner Namensräume, aktive Erreichbarkeitstests,
Benutzeroberflächen, physisches Löschen außerhalb des Regelumfangs, Quelladapter.

## 6. Glossar

- **nftables:** Firewall-Subsystem des Linux-Kernels mit Tabellen, Ketten und Regeln.
- **Netlink-Batch:** transaktionale Übergabe von Regeländerungen an den Kernel.
- **Tabelle/Kette:** Struktur des nftables-Regelwerks; Basisketten hängen an Kernel-Hooks.
- **Hook:** Kernel-Einsatzpunkt (Eingehend, Ausgehend, Weitergeleitet).
- **Netzwerk-Namensraum:** isolierter Netzwerk-Stack eines Linux-Systems.
- **Verwaltungsbereich:** freigegebener Umfang der Zielbindung (Namensraum, Tabelle, Hooks).
- **Positivliste:** Ausschließlich durch die Abbildung verwaltete Regeln, Ketten und Hooks.

## 7. Historie

<!--
Ab Status `Accepted` ist jede Änderung an diesem Dokument eine Vertragsänderung;
sie entsteht nur aus einem Change Request. Fußabdruck pro angenommenem CR:
Version-Bump oben plus eine Zeile hier, mit dem CR unter „Verweis".
-->
