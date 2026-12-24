# Beobachtungsstudie-Verhaltensweisen
Systematische Verhaltensbeobachtungen, Kommunikationsmuster und zwischenmenschliche Dynamiken. Eine strukturierte, anonymisierte JSON-Datenbank zur Untersuchung von Worten vs. Taten, Konfliktstrategien und Vorhersage-Abgleichen (persönliche Arbeitshypothesen, keine Diagnosen).
# Muster der Fassade
**Systematische Verhaltensbeobachtungen, Kommunikationsmuster und zwischenmenschliche Dynamiken**

> **Methodischer & rechtlicher Hinweis:**  
> Dieses Repository dokumentiert persönliche Erfahrungsberichte, anonymisierte Fallbeispiele und subjektive Arbeitshypothesen über menschliches Kommunikations- und Konfliktverhalten. Die verwendeten Typisierungen und Musterbeschreibungen dienen ausschließlich der strukturierten Selbstreflexion, Mustererkennung und literarisch-analytischen Aufbereitung. Sie stellen **keine klinischen Diagnosen**, **keine psychologischen Gutachten** und **keine wissenschaftlich validierten Aussagen** dar. Alle beteiligten Personen, Orte und Institutionen sind zum Schutz der Persönlichkeitsrechte vollständig anonymisiert (`Person_A` bis `Person_O`).

---

## Über das Projekt

Im Alltag entsteht oft eine deutliche Diskrepanz zwischen dem, was Menschen sagen (*Fassade*), und dem, was sie tatsächlich tun (*Verhalten*). Dieses Projekt sammelt, strukturiert und vergleicht wiederkehrende Verhaltensweisen über verschiedene soziale Kontexte hinweg – von familiären Systemen und unverbindlichen Bekanntschaften bis hin zu geschäftlichen Kooperationen und bürokratischen Institutionen.

Ein besonderer Fokus liegt auf der **Differenzierung scheinbar ähnlicher Verhaltensweisen**: Warum zieht sich eine Person aus Machtkalkül zurück, eine andere aus Konfliktscheu und eine dritte aus neurodivergenter Überlastung (*Executive Dysfunction*)?

### Kernprinzipien der Dokumentation
1. **Strikte Ebenentrennung:** Objektive Beobachtungen und wörtliche Gesprächsauszüge (`Q1`/`Q2`) werden konsequent von eigenen Deutungen und Hypothesen (`ist_hypothetisch: true`) getrennt.
2. **Keine vorschnelle Pathologisierung:** Verhaltensweisen werden zunächst als neutrale Abläufe erfasst, bevor Erklärungsmodelle geprüft werden.
3. **Pflicht zu Gegenhypothesen:** Jedes erkannte Muster wird durch alternative Erklärungen und Gegenbeispiele überprüft, um Bestätigungsfehler (*Confirmation Bias*) zu vermeiden.
4. **KI-Meta-Analyse:** Das Archiv dokumentiert zusätzlich, wie Sprachmodelle (LLMs) durch Prompting, Kontext-Fragmentierung oder Bestätigungsschleifen eigene Verzerrungen erzeugen.

---

## Datenbank-Architektur (Relationales 4-Tabellen-Modell)

Die Datenbasis ist maschinenlesbar im JSON-Format aufgebaut und lässt sich direkt in relationale Datenbanken (z. B. SQLite) überführen:

* **`01_personen_profile.json` (`Person_A`–`Person_O` + `Analystin_Self`):** Vollständig anonymisierte Akteurs-Stammdaten, Kontext, vermutete Verhaltenstypen (Arbeitshypothesen), Haupt-Trigger sowie Red-Flag-/Green-Flag-Tags.
* **`02_vorfaelle.json` (`V001`–`Vxxx`):** Chronologisches Ereignis-Log mit Auslöser, beobachteter Kommunikationsstrategie (z. B. Motivumdeutung, DARVO, Verantwortungs-Umkehr, Pflichtkommunikation) und anonymisierten Originalzitaten.
* **`03_vorhersagen.json` (`PR001`–`PRxxx`):** Prädiktions-Modul zur Überprüfung eigener Verhaltensprognosen anhand realer Reaktionen (inklusive Zeitstempeln `erstellt_am` und `geprueft_am`).
* **`04_praegung_regeln.json` (`IM001`–`IMxxx` & `R01`–`R04`):** Gegenüberstellung früherer emotionaler Reaktionen und des heutigen analytischen Beobachter-Modus sowie formale WENN-DANN-Verhaltensregeln inklusive expliziter Gegenhypothesen.

---

## Repository-Struktur

```text
/muster-der-fassade
│
├── README.md                     # Projektbeschreibung, Methodik & Disclaimer
├── /data                         # Strukturierte, anonymisierte JSON-Datensätze
│   ├── 01_personen_profile.json
│   ├── 02_vorfaelle.json
│   ├── 03_vorhersagen.json
│   └── 04_praegung_regeln.json
├── /scripts                      # Python-Skripte für SQLite-Import & Auswertung
└── /lektuere                     # Ausgearbeitete Kapitel & Fallstudien
```

---

## Status
* **Version:** 1.0-GITHUB-SAFE
* **Lizenz / Nutzung:** Privates Forschungs- und Buchprojekt. Alle Rechte vorbehalten.
* {
  
