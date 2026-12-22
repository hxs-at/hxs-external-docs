# KI-Plattform (Open WebUI): Anleitung für Anwenderinnen und Anwender

Diese Anleitung erklärt die wichtigsten Funktionen der KI-Plattform, die HXS für Ihr Unternehmen betreibt. Sie basiert auf [Open WebUI](https://openwebui.com) und funktioniert ähnlich wie ChatGPT, mit einigen zusätzlichen Möglichkeiten.

Welche Modelle und Funktionen bei Ihnen freigeschaltet sind, legt Ihr Unternehmen fest. Einzelne Punkte dieser Anleitung können daher bei Ihnen fehlen oder anders benannt sein. Funktionen, die nicht überall freigeschaltet sind, sind in der Anleitung als solche gekennzeichnet.

*Stand: Open WebUI 0.14.3, Dezember 2026. Die Screenshots stammen aus einer Demo-Umgebung mit Beispieldaten; bei Ihnen können Modelle und Menüeinträge etwas anders aussehen.*

*English version: [User guide](guide.md).*

## Inhalt

1. [Anmelden und loslegen](#1-anmelden-und-loslegen)
2. [Das richtige Modell wählen](#2-das-richtige-modell-wählen)
3. [Im Web suchen](#3-im-web-suchen)
4. [Mit Dateien arbeiten](#4-mit-dateien-arbeiten)
5. [Microsoft 365: Mails, Kalender und Dateien](#5-microsoft-365-mails-kalender-und-dateien)
6. [Wissensdatenbanken](#6-wissensdatenbanken)
7. [Eigene Assistenten und Prompt-Vorlagen](#7-eigene-assistenten-und-prompt-vorlagen)
8. [Automatisierungen und Kalender](#8-automatisierungen-und-kalender)
9. [Bilder erstellen und bearbeiten](#9-bilder-erstellen-und-bearbeiten)
10. [PowerPoint-Präsentationen](#10-powerpoint-präsentationen)
11. [Word-Dokumente und E-Mails](#11-word-dokumente-und-e-mails)
12. [Diagramme und Auswertungen](#12-diagramme-und-auswertungen)
13. [Programmieren und Dateien erzeugen: Dateien & Werkzeuge](#13-programmieren-und-dateien-erzeugen-dateien--werkzeuge)
14. [Sprache: diktieren und vorlesen](#14-sprache-diktieren-und-vorlesen)
15. [Maskierung personenbezogener Daten](#15-maskierung-personenbezogener-daten)
16. [Weitere Funktionen](#16-weitere-funktionen)
17. [Zusatzfunktionen von HXS im Überblick](#17-zusatzfunktionen-von-hxs-im-überblick)
18. [Gute Prompts schreiben](#18-gute-prompts-schreiben)
19. [Datenschutz und Vertraulichkeit](#19-datenschutz-und-vertraulichkeit)
20. [Häufige Fragen](#20-häufige-fragen)

---

## 1. Anmelden und loslegen

- Öffnen Sie die Adresse, die Sie von Ihrer IT erhalten haben.
- Melden Sie sich mit Ihrem **Microsoft-Firmenkonto** an (dasselbe wie für Outlook oder Teams). Ein eigenes Passwort für die Plattform gibt es nicht.
- Unten im Fenster schreiben Sie Ihre Frage oder Aufgabe und schicken sie mit **Enter** ab. **Umschalt + Enter** macht einen Zeilenumbruch.
- Links finden Sie Ihre bisherigen Chats. Jeder Chat bekommt automatisch einen Titel.
- Über Ihr **Profilbild links unten** erreichen Sie **Bibliothek** (Notizen und gespeicherte Inhalte), **Kalender**, **Automatisierungen** (Abschnitt 8) und die **Einstellungen**. Diese Seiten öffnen sich als Tab neben dem aktuellen Chat. Was Sie oft brauchen, heften Sie mit dem Pin-Symbol, das beim Darauf-Zeigen neben dem Eintrag erscheint, links in die Seitenleiste.
- Sprache der Oberfläche ändern: links unten auf Ihr Profilbild → **Einstellungen → Allgemein → Sprache**.

![Menü hinter dem Profilbild links unten: Bibliothek, Kalender, Automatisierungen, Einstellungen](images/benutzermenue.png)

### Zusatzfunktionen am Eingabefeld

Über das **+** links im Eingabefeld erreichen Sie alles Weitere für den aktuellen Chat:

- **Datei(en) hochladen**
- **Aufnahme**: Foto mit der Kamera, Audio aufnehmen oder hochladen, Screenshot
- **Anhänge**: Webseite anhängen, aus der Bibliothek anhängen (z. B. Notizen), früher hochgeladene Dateien, Wissen anhängen, frühere Chats referenzieren, **Microsoft OneDrive** (Abschnitt 4)
- **Werkzeuge**: die Zusatzwerkzeuge des Modells (z. B. PowerPoint, E-Mail; sie sind schon ausgewählt) und, falls freigeschaltet, **Konnektoren** wie Microsoft 365 oder Jira & Confluence (Abschnitt 5)
- **Bild** (Bildgenerierung) und **Websuche**: Schalter für diesen Chat
- **Unmasked**: Schalter für die Maskierung personenbezogener Daten, nur bei Modellen mit Maskierung (Abschnitt 15)

![Das Plus-Menü am Eingabefeld: Hochladen, Aufnahme, Anhänge, Werkzeuge, Unmasked, Bild, Websuche](images/schalter-eingabefeld.png)

### Dateien & Werkzeuge (wichtig für Dateien)

**Dateien & Werkzeuge** ist Ihr persönlicher Ordner auf dem Server, in dem die KI arbeitet: Sie kann dort Dateien erstellen und bearbeiten (Excel, Word, CSV …), Programme ausführen und Ihnen das Ergebnis zum Herunterladen geben. Andere Personen sehen Ihre Dateien nicht.

In der Regel ist **Dateien & Werkzeuge** bei den Modellen schon eingeschaltet. Am **Wolken-Symbol** am Eingabefeld sehen Sie, ob es aktiv ist. Steht dort nicht *Dateien & Werkzeuge*, klicken Sie auf das Wolken-Symbol und wählen es aus; dort schalten Sie es für einen Chat auch wieder aus. Ist das Fenster schmal, finden Sie diese Auswahl im **+**-Menü unter **Rechner**.

![Dateien & Werkzeuge: Auswahl am Wolken-Symbol im Eingabefeld](images/terminal-auswahl.png)

### Unterschied zu ChatGPT

Sie können zwischen Modellen verschiedener Anbieter wählen (z. B. OpenAI, Google, Anthropic). Ihre Chats, Dateien und Einstellungen speichert die Plattform, die HXS für Ihr Unternehmen betreibt. Für die Antwort wird Ihre Anfrage aber an den Anbieter des gewählten Modells übermittelt (mehr dazu in den Abschnitten 15 und 19).

## 2. Das richtige Modell wählen

Das Modell wählen Sie **rechts im Eingabefeld** (dort steht der Name des aktuellen Modells). Ein Modell ist voreingestellt (meist GPT-6.1 Terra), die wichtigsten sind zusätzlich links in der Seitenleiste angeheftet. Die genaue Auswahl ändert sich laufend, weil die Anbieter neue Modelle veröffentlichen. Als Faustregel:

| Art von Modell | Erkennbar an | Gut für |
|---|---|---|
| **Schnell und günstig** | Namen wie *Flash-Lite*, *Luna*, *Haiku* | Alltagsfragen, kurze Texte, Zusammenfassungen, Übersetzungen |
| **Stark / Allround** | Namen wie *Terra*, *Hydrogen*, *Sonnet* | Längere Texte, Analysen, anspruchsvolle Formulierungen, Code, Arbeit mit Werkzeugen |
| **Besonders leistungsfähig** | Namen wie *Sol*, *Argon*, *Opus* | Schwierige Aufgaben, lange Dokumente, mehrstufiges Denken. Langsamer und teurer |

Die besonders leistungsfähigen Modelle sind meist nur für **Power-User** freigeschaltet. Wer das ist, legt Ihr Unternehmen fest.

**Reihenfolge:** In der Modellauswahl und in der Seitenleiste stehen die Modelle nach Anbieter geordnet (Claude, Gemini, GPT) und innerhalb eines Anbieters von **günstig und schnell** zu **teuer und leistungsfähig**, z. B. Claude Haiku → Sonnet → Opus oder GPT-6 Luna → GPT-6.1 Terra → GPT-6.2 Sol. Je weiter unten ein Modell bei seinem Anbieter steht, desto stärker und teurer ist es. Eigene Assistenten Ihres Unternehmens stehen am Ende der Liste.

Modelle mit **(EU)** im Namen werden nur in Rechenzentren in der EU verarbeitet (falls Ihr Unternehmen solche Modelle hat). Ein Chat, der mit einem EU-Modell begonnen wurde, lässt sich nur mit EU-Modellen fortsetzen (siehe Abschnitt 19).

![Modellauswahl im Eingabefeld](images/modellauswahl.png)

Die kurze Beschreibung beim Modell (Info-Symbol) hilft bei der Auswahl. Starten Sie mit dem voreingestellten Modell und wechseln Sie nur, wenn das Ergebnis nicht passt. Sie können das Modell auch mitten im Chat wechseln.

### Was eine Anfrage kostet

Die Anbieter rechnen nach **Tokens** ab. Ein Token ist ein Wortteil; eine Seite Text sind grob 500 bis 800 Tokens. Bezahlt wird für alles, was an das Modell geht (Ihre Frage, der bisherige Chatverlauf, angehängte Dateien, Suchergebnisse aus dem Web, Ergebnisse von Werkzeugen), und für alles, was zurückkommt (die Antwort, bei "denkenden" Modellen auch das Nachdenken). Antworten sind pro Token deutlich teurer als Eingaben. Unter jeder Antwort zeigt die Plattform, wie viele Tokens sie gebraucht hat (Abschnitt 16).

Je nach Modell liegen die Preise sehr weit auseinander. Beispiele (Listenpreise in US-Dollar pro **1 Million Tokens**, Stand 22. Dezember 2026, ohne Gewähr):

| Modell | Eingabe | Antwort |
|---|---|---|
| Claude Haiku 5.5 | 0,10 $ | 0,50 $ |
| GPT-6 Luna | 0,10 $ | 0,50 $ |
| Gemini 3.5 Flash-Lite | 0,30 $ | 2,50 $ |
| GPT-6.1 Terra | 1,00 $ | 5,00 $ |
| Gemini 4 Hydrogen | 1,50 $ | 7,50 $ |
| Claude Sonnet 5.5 | 2,00 $ | 10,00 $ |
| GPT-6.2 Sol | 2,00 $ | 10,00 $ |
| Gemini 4 Argon | 4,00 $ | 20,00 $ |
| Claude Opus 5.5 | 4,00 $ | 20,00 $ |


Eine Antwort von Claude Opus kostet also rund das 40-Fache derselben Antwort von Claude Haiku. Aktuelle Preise: [Anthropic](https://www.anthropic.com/pricing), [OpenAI](https://openai.com/api/pricing/), [Google](https://ai.google.dev/gemini-api/docs/pricing).

So halten Sie die Kosten niedrig:

- Für Alltägliches die schnellen Modelle verwenden, die großen nur für schwierige Aufgaben.
- Für ein neues Thema einen **neuen Chat** beginnen. In einem langen Chat wird bei jeder Frage der ganze bisherige Verlauf erneut mitgeschickt.
- Nur die Dateien anhängen, die für die Frage nötig sind.
- Websuche ausschalten, wenn Sie keine aktuellen Informationen brauchen.
- Bei Werkzeugen wie Microsoft 365 um wenige, gezielte Ergebnisse bitten ("die 5 neuesten Mails", nicht "alle Mails").

## 3. Im Web suchen

Die Websuche ist bei den meisten Modellen bereits eingeschaltet. Das Modell sucht selbst, wenn die Frage aktuelle Informationen braucht, und nennt die Quellen als Link.

- Ein- und ausschalten: Schalter **Websuche** im **+**-Menü (siehe Abschnitt 1).
- Tipp: Schreiben Sie ausdrücklich "Recherchiere im Web …", wenn Sie sichergehen wollen, dass aktuell gesucht wird.

> Beispiel: *Recherchiere im Web die wichtigsten Änderungen bei der Pendlerpauschale 2026 und nenne die Quellen.*

## 4. Mit Dateien arbeiten

Ziehen Sie eine Datei ins Chatfenster oder hängen Sie sie über das **Plus-Symbol** an. Geeignet sind z. B. PDF, Word, Excel, PowerPoint, Text, Bilder, Outlook-Nachrichten (.msg), OpenDocument-Text (.odt) und E-Books (.epub).

- Das Modell liest die Datei bei Bedarf selbst, auch lange Dokumente vollständig, und nennt in der Antwort den **Dateinamen als Quelle**. Mit einem Klick auf die Quellennummer sehen Sie die Stelle im Dokument (Abschnitt 16).
- Mehrere Dateien gleichzeitig sind möglich: bis zu 10 Dateien pro Nachricht, je bis zu 50 MB (Ihr Unternehmen kann andere Grenzen festlegen).
- Bilder und Screenshots kann das Modell "sehen": z. B. eine Fehlermeldung, ein Diagramm oder eine handschriftliche Notiz.
- Auch eingescannte PDFs (Papierseiten ohne Text darin) kann das Modell lesen: Die Plattform erkennt den Text automatisch.
- Alte Office-Formate (.doc, .ppt) speichern Sie vorher in Word bzw. PowerPoint als .docx bzw. .pptx.
- Soll die KI eine Datei ändern (z. B. eine Spalte in Ihrer Excel-Datei ergänzen), legt sie eine Kopie in **Dateien & Werkzeuge** an (Abschnitt 1), bearbeitet sie dort und gibt Ihnen die geänderte Fassung zum Herunterladen.

> Beispiel: *Fasse den angehängten Vertrag in 10 Punkten zusammen und markiere alle Fristen.*

### Dateien aus OneDrive und SharePoint

*Nur wenn Ihr Unternehmen das freigeschaltet hat.* Sie holen Dateien direkt aus OneDrive oder SharePoint in den Chat, ohne sie vorher herunterzuladen.

1. Im Chat auf das **+** klicken → **Anhänge** → **Microsoft OneDrive** → **Microsoft OneDrive (Arbeit/Schule)**.
2. Es öffnet sich ein eigenes Fenster (Pop-up) mit Ihrem OneDrive und den SharePoint-Seiten. Beim ersten Mal melden Sie sich dort mit Ihrem Firmenkonto an, falls Sie gefragt werden.
3. Eine oder mehrere Dateien auswählen und bestätigen. Sie erscheinen im Chat wie angehängte Dateien.

![Plus-Menü → Anhänge: hier liegt Microsoft OneDrive](images/anhaenge-onedrive.png)

Gut zu wissen:

- Sie sehen nur Dateien, die Sie auch in OneDrive bzw. SharePoint öffnen dürfen.
- Die Datei wird als **Kopie** in den Chat übernommen. Ändert jemand die Datei später in SharePoint, bekommt der Chat das nicht mit: für den neuen Stand die Datei erneut auswählen.
- Die Plattform liest die Datei, nicht das Modell. Deshalb funktioniert das mit jedem Modell, das Dateien annimmt.
- Öffnet sich kein Fenster, blockiert der Browser das Pop-up. Im Edge erscheint dann rechts in der Adressleiste ein Symbol: darauf klicken, **Pop-ups und Umleitungen immer zulassen** wählen und die Auswahl noch einmal öffnen (siehe Häufige Fragen).

## 5. Microsoft 365: Mails, Kalender und Dateien

*Nur wenn Ihr Unternehmen das freigeschaltet hat; oft zuerst nur für einen Teil der Benutzerinnen und Benutzer.*

Mit dem Konnektor **Microsoft 365** fragt die KI Ihre eigenen Mails, Ihren Kalender und Ihre Dateien in OneDrive und SharePoint ab. Sie arbeitet dabei mit **Ihren** Rechten: Sie sieht nur, was Sie selbst in Outlook, OneDrive oder SharePoint sehen.

**Einmalig verbinden:**

1. Im Chat auf das **+** klicken → **Werkzeuge**. Unter **Konnektoren** steht **Microsoft 365**.
2. Beim ersten Mal führt ein Klick darauf zur Microsoft-Anmeldung (in einem neuen Tab oder Fenster). Melden Sie sich mit Ihrem Firmenkonto an und bestätigen Sie.
3. Danach ist Microsoft 365 im **Werkzeuge**-Menü auswählbar. Für jeden Chat, in dem Sie es brauchen, schalten Sie es dort ein.

![Plus-Menü → Werkzeuge: Microsoft 365 unter Konnektoren](images/werkzeuge-konnektoren.png)

Die Plattform erneuert die Anmeldung von selbst. Werden Sie doch wieder gefragt (z. B. nach längerer Pause oder einer Passwortänderung), melden Sie sich einfach erneut an.

> Beispiele:
> *Welche Mails habe ich seit gestern 17 Uhr bekommen? Absender, Betreff und eine Zeile Inhalt.*
> *Was steht morgen in meinem Kalender, und wann habe ich eine Stunde frei?*
> *Suche in OneDrive und SharePoint nach dem Angebot für das Projekt Lagerhalle.*

Gut zu wissen:

- **In der Regel nur lesen:** Die KI liest Mails, Termine und Dateien, sendet aber keine Mails, legt keine Termine an und ändert keine Dateien. Manche Unternehmen schalten auf Wunsch auch das Schreiben frei; dann sagen Sie genau, was die KI senden oder anlegen soll, und prüfen Sie den Entwurf vorher.
- **Nur Ihr eigenes Postfach**, Ihr Kalender und Ihre Dateien. Freigegebene Postfächer oder Kalender von Kolleginnen und Kollegen erreicht sie nicht.
- **Dateien finden, nicht lesen:** Die Suche liefert Namen und Ablageorte. Den Inhalt einer Datei holen Sie über die OneDrive-Auswahl in den Chat (Abschnitt 4).
- **Wenige Ergebnisse anfragen:** Mail-Listen und Dateisuchen sind groß. Eine breite Dateisuche kann eine Minute dauern und deutlich mehr kosten als eine normale Frage.
- Mails und Dateinamen gehen zur Beantwortung an den Anbieter des gewählten Modells. Bei Modellen mit Maskierung werden sie maskiert (Abschnitt 15); Namen in Mail-Listen erkennt die Maskierung aber nicht immer.

### Jira und Confluence

*Nur für Unternehmen mit Atlassian Cloud, wenn es freigeschaltet ist.* Der Konnektor **Jira & Confluence** im **Werkzeuge**-Menü funktioniert wie Microsoft 365: Beim ersten Mal melden Sie sich mit Ihrem Atlassian-Konto an, danach arbeitet die KI mit Ihren Atlassian-Rechten. Sie kann auch **schreiben**, also Tickets anlegen oder Confluence-Seiten ändern. Sagen Sie deshalb genau, was sie anlegen oder ändern soll, und prüfen Sie das Ergebnis in Jira bzw. Confluence.

> Beispiel: *Zeig mir meine offenen Jira-Tickets mit Priorität Hoch.*

## 6. Wissensdatenbanken

Eine Wissensdatenbank ist eine Sammlung von Dokumenten, auf die das Modell immer wieder zugreifen kann, z. B. Handbücher, Richtlinien oder Produktunterlagen.

- **Verwenden:** Im Chat **#** eintippen und die Wissensdatenbank auswählen, oder **+ → Anhänge → Wissen anhängen**. Viele Wissensdatenbanken sind auch fest einem Assistenten zugeordnet (siehe nächster Abschnitt).
- **Anlegen und teilen** dürfen in der Regel nur **Power-User**: **Arbeitsbereich → Wissen → Neu**, Namen vergeben und Dateien hochladen. Teilen können sie die Wissensdatenbank mit Kolleginnen und Kollegen oder Gruppen. Alle anderen nutzen die Wissensdatenbanken, die mit ihnen geteilt wurden.

## 7. Eigene Assistenten und Prompt-Vorlagen

Assistenten und Vorlagen **verwenden** alle; **anlegen und teilen** dürfen in der Regel nur Power-User. Wer Power-User ist, legt Ihr Unternehmen fest.

**Assistenten** (Arbeitsbereich → Modelle → Neu): Ein Assistent besteht aus einem Basismodell und einer festen Anweisung ("Du bist unser Assistent für Angebotstexte, antworte immer im Firmenstil …"), optional mit Wissensdatenbank und Werkzeugen. Er erscheint dann in der Modellauswahl und kann mit Gruppen geteilt werden. Ein Assistent wird maskiert wie sein Basismodell (Abschnitt 15). Damit ein Assistent auch in Automatisierungen auf Microsoft 365 zugreift, muss der Konnektor im Assistenten eingetragen sein (Abschnitt 8).

**Prompt-Vorlagen** (Arbeitsbereich → Prompts): Häufig genutzte Anweisungen werden als Vorlage gespeichert. Im Chat rufen Sie sie mit **/** und dem Namen auf.

**Skills** (Arbeitsbereich → Skills): Textanleitungen, die das Modell bei passenden Aufgaben dazunimmt, z. B. "So schreiben wir Angebote". Ausgewählt werden sie im **+**-Menü unter **Skills**.

> Beispiel für eine Vorlage `/protokoll`: *Erstelle aus den folgenden Notizen ein Besprechungsprotokoll mit Teilnehmern, Entscheidungen und offenen Punkten (Wer, Was, Bis wann):*

## 8. Automatisierungen und Kalender

### Automatisierungen: Prompts nach Zeitplan

Eine Automatisierung schickt einen Prompt zu festen Zeiten an ein Modell, zum Beispiel jeden Montag um 8 Uhr. Die Antwort landet in einem Chat, den Sie lesen, wann es Ihnen passt. So bekommen Sie wiederkehrende Recherchen, Zusammenfassungen oder Erinnerungen, ohne jedes Mal daran denken zu müssen.

**Anlegen:**

1. Links unten auf Ihr Profilbild klicken, **Automatisierungen** öffnen und oben rechts auf **+** klicken.
2. **Mit Chat erstellen**: Sie beschreiben in einem Chat, was passieren soll und wie oft ("Schick mir jeden Montag um 8 Uhr einen Wochenrückblick zu …"), und die KI legt die Automatisierung für Sie an.
   **Manuell erstellen**: Sie füllen das Formular selbst aus.
3. Prüfen Sie die Angaben und speichern Sie.

![Automatisierungen: Übersicht mit drei Beispielen und dem Menü "Mit Chat erstellen" / "Manuell erstellen"](images/automatisierungen.png)

**Die Angaben im Formular:**

| Feld | Bedeutung |
|---|---|
| **Zeitplan** | Ab wann, wie oft (täglich, wöchentlich, monatlich …), an welchen Tagen und um welche Uhrzeit. Werktags und am Wochenende können unterschiedliche Zeiten gelten. |
| **Läuft ab** | Optional: Datum, ab dem die Automatisierung nicht mehr läuft, z. B. am Ende eines Projekts. |
| **Prompt** | Die Anweisung, die jedes Mal an das Modell geht. Schreiben Sie sie so, als würden Sie sie im Chat eintippen. |
| **Modell** | Welches Modell antwortet. Für Recherchen mit Websuche reichen meist die schnellen Modelle. |
| **Ziel** | **Neuer Chat** (jeder Lauf ein eigener Chat) oder **Fortlaufender Chat** (alle Läufe in einem Chat untereinander, gut für Verläufe). |
| **Status** | Ein- und ausschalten, ohne die Automatisierung zu löschen, z. B. im Urlaub. |

Mit der Schaltfläche **▷** (*Jetzt ausführen*) oben rechts probieren Sie eine Automatisierung sofort aus. Unter **Verlauf der Durchläufe** sehen Sie, wann sie gelaufen ist und ob es geklappt hat.

![Eine Automatisierung im Detail: Zeitplan, Prompt, Modell und Ziel](images/automatisierung-editor.png)

**Ideen für Automatisierungen:**

> **Wochenrückblick** (montags, 8 Uhr): *Recherchiere im Web die wichtigsten Neuigkeiten zum Thema Elektromobilität in Österreich aus der letzten Woche und fasse sie in 5 Punkten mit Quellen zusammen.*

> **Branchen-News am Morgen** (Montag bis Freitag, 7:30 Uhr): *Suche die drei wichtigsten Nachrichten von gestern aus der österreichischen Baubranche und fasse jede in zwei Sätzen mit Quelle zusammen.*

> **Tägliche Zusammenfassung** (werktags, 16 Uhr): *Fasse die heutigen Pressemitteilungen von [Firma/Behörde] zusammen und markiere alles, was unsere Branche betrifft.*

> **Monatliche Erinnerung** (am 1. des Monats, 9 Uhr): *Erinnere mich freundlich daran, meine Reisekostenabrechnung für den letzten Monat abzugeben, und gib mir eine kurze Checkliste der nötigen Belege.*

> **Gesetzes- und Normen-Monitor** (wöchentlich): *Gibt es seit letzter Woche Änderungen bei [Gesetz/Norm]? Wenn nein, antworte nur "Keine Änderungen".*

**Gut zu wissen:**

- Pro Person sind bis zu **5 Automatisierungen** möglich, höchstens **einmal pro Stunde**.
- Jeder Lauf kostet ungefähr so viel wie eine normale Frage mit Werkzeugen. Eine Automatisierung, die jeden Werktag läuft, sind rund 20 Fragen im Monat.
- Die Automatisierung läuft auf dem Server, auch wenn Ihr Computer aus ist. Das Ergebnis finden Sie in Ihren Chats.
- Eine Automatisierung nutzt die Werkzeuge des **Modells**, auf dem sie läuft, nicht die Schalter aus einem Chat. Für ein Morgen-Briefing aus Mails und Kalender braucht es daher einen Assistenten, in dem Microsoft 365 eingetragen ist (fragen Sie Ihre Power-User oder Ihre IT).
- Schreiben Sie in den Prompt, wofür das Ergebnis gedacht ist und wie lang es sein soll. Ein Prompt, der für einen einzelnen Chat gut ist, ist auch für eine Automatisierung gut.

### Kalender

Unter **Kalender** (Profilbild links unten) tragen Sie eigene Termine und Erinnerungen ein und können öffentliche Kalender über einen iCal-Link abonnieren (nur lesen). Dieser Kalender ist **nicht** mit Ihrem Outlook-Kalender verbunden; Ihre Outlook-Termine fragen Sie über Microsoft 365 ab (Abschnitt 5).

## 9. Bilder erstellen und bearbeiten

1. Über das **+** am Eingabefeld den Schalter **Bild** einschalten. Ohne den Schalter beschreiben manche Modelle das Bild nur oder zeichnen eine einfache Grafik als Code.
2. Das gewünschte Bild möglichst genau beschreiben: Motiv, Stil, Farben, Format.
- Bearbeiten: Bild anhängen und beschreiben, was geändert werden soll ("Hintergrund weiß", "Logo entfernen").

> Beispiel: *Erstelle ein Bild: ein modernes, helles Büro mit Blick auf die Wiener Innenstadt, Laptop auf dem Schreibtisch, freundliche Stimmung.*

![Erzeugtes Bild im Chat](images/bild-erstellen.png)

Hinweis: Bei Personen, Marken und Logos gelten Einschränkungen der Anbieter. Prüfen Sie Bildrechte, bevor Sie Bilder extern verwenden.

## 10. PowerPoint-Präsentationen

Die Plattform erstellt echte PowerPoint-Dateien (.pptx) zum Herunterladen.

**Neue Präsentation:**

> *Erstelle eine PowerPoint-Präsentation mit 8 Folien zum Thema "Einführung KI im Kundenservice": Titel, Ausgangslage, 3 Anwendungsfälle, Nutzen in Zahlen, Fahrplan, nächste Schritte.*

![PowerPoint-Datei zum Download im Chat](images/powerpoint.png)

**Im Firmendesign:** Die Plattform erstellt Präsentationen in einem eigenen, neutralen Design. Ihre Firmenvorlage (Folienmaster, Schriften, Farben) übernehmen Sie anschließend in PowerPoint:

1. Präsentation auf der Plattform erstellen lassen und herunterladen.
2. In PowerPoint eine neue Präsentation aus Ihrer Firmenvorlage öffnen und die Folien übernehmen: **Start → Neue Folie → Folien wiederverwenden**, dabei "Quellformatierung beibehalten" ausschalten.

Tipps: Inhalt und Gliederung zuerst im Chat abstimmen, dann die Präsentation erstellen lassen. Feinschliff (Bilder, exakte Positionen) machen Sie anschließend in PowerPoint.

## 11. Word-Dokumente und E-Mails

**Word:** Unter jeder Antwort gibt es eine Schaltfläche **"Export to Word"**. Sie erhalten die Antwort als formatierte .docx-Datei mit Überschriften, Listen und Tabellen.

- Eigene Word-Vorlagen (.dotx) werden dabei nicht verwendet. Für Briefe im Firmenlayout den Text exportieren und in Ihre Vorlage einfügen.

**E-Mails:** Bitten Sie um eine E-Mail, erscheint sie als Karte, die Sie bearbeiten, kopieren oder als .eml-Datei herunterladen und in Outlook öffnen können.

> Beispiel: *Schreibe eine freundliche E-Mail an einen Kunden, dass sich die Lieferung um eine Woche verzögert, mit Entschuldigung und neuem Termin 14.11.*

## 12. Diagramme und Auswertungen

**Ablaufdiagramme, Organigramme, Zeitpläne:** Bitten Sie um ein **Mermaid-Diagramm**. Es wird direkt im Chat gezeichnet.

> Beispiel: *Zeichne als Mermaid-Diagramm den Ablauf unserer Urlaubsbeantragung: Antrag, Prüfung durch Teamleitung, Genehmigung oder Rückfrage, Eintrag im Kalender.*

![Mermaid-Diagramm im Chat](images/mermaid-diagramm.png)

**Interaktive Grafiken im Chat:** Viele Modelle zeichnen kleine Diagramme, Übersichten oder Rechner direkt in die Antwort ("Zeig mir das als Diagramm").

**Diagramme aus Zahlen (Balken, Linien, Torten) als Datei:** Daten einfügen oder Excel-Datei anhängen und um eine Auswertung mit Diagramm bitten. Mit **Dateien & Werkzeuge** rechnet das Modell in Python und gibt Ihnen das Diagramm als Bild oder in einer Excel-Datei zum Herunterladen.

> Beispiel: *Werte die angehängte Excel-Tabelle aus: Umsatz pro Monat als Liniendiagramm und die drei stärksten Produkte als Balkendiagramm.*

## 13. Programmieren und Dateien erzeugen: Dateien & Werkzeuge

**Dateien & Werkzeuge** ist eine eigene Linux-Umgebung pro Person auf dem Server. Dort erzeugt und bearbeitet die KI Dateien (Excel, Word, CSV …), rechnet Auswertungen, zeichnet Diagramme und führt auch größere Skripte aus.

- Das Modell schreibt den Code, führt ihn aus und erklärt das Ergebnis.
- **Für Dateien zum Herunterladen muss Dateien & Werkzeuge eingeschaltet sein** (meist ist es das schon, siehe Abschnitt 1). Ist es ausgeschaltet, kann die KI keine Datei erzeugen.
- Die fertige Datei zeigt die KI direkt im Chat an, mit Vorschau und Download-Schaltfläche. Alle Ihre Dateien finden Sie außerdem im Seitenfenster **Dateien**.
- Ihre Dateien bleiben in Ihrem Ordner erhalten; andere Personen sehen sie nicht.
- Für Programmier- und Rechenaufgaben die starken Modelle wählen (siehe Abschnitt 2). Schnelle Modelle weichen eher aus und liefern nur Code zum Selbst-Ausführen.

> Beispiel (Dateien & Werkzeuge): *Erstelle mit Python eine Excel-Datei mit Beispiel-Umsätzen für 12 Monate und 3 Produkte inklusive Diagramm und gib mir die Datei zum Download.*

![Dateien & Werkzeuge: erzeugte Excel-Datei mit Vorschau und Download im Chat](images/terminal-excel.png)

## 14. Sprache: diktieren und vorlesen

- **Diktieren:** Mikrofon-Symbol im Eingabefeld. Ihr gesprochener Text wird in Text umgewandelt.
- **Vorlesen:** Lautsprecher-Symbol unter einer Antwort.
- **Sprachgespräch:** Über das Anruf-Symbol sprechen Sie direkt mit dem Modell.

## 15. Maskierung personenbezogener Daten

*Nur bei Modellen, für die Ihr Unternehmen die Maskierung mit HXS vereinbart hat. Sie erkennen sie an der Zeile mit dem Schloss 🔒 unter der Antwort.*

Bei diesen Modellen ersetzt die Plattform personenbezogene Daten durch Platzhalter, **bevor** Ihre Anfrage zum Anbieter des Modells geht. In der Antwort setzt sie die echten Werte wieder ein. Der Anbieter sieht die Daten also nicht, Sie lesen die Antwort trotzdem mit den richtigen Namen.

```
Sie schreiben:        Schreib eine Mail an Anna Bauer, anna.bauer@example.com
Der Anbieter sieht:   Schreib eine Mail an <PERSON_1>, <EMAIL_ADDRESS_1>
Sie lesen:            Hallo Anna Bauer, …
```

Maskiert werden: Namen, E-Mail-Adressen, Telefonnummern, IBANs, Kreditkartennummern, IP-Adressen, Sozialversicherungsnummern, Adressen sowie Passwörter und Schlüssel. Das gilt für Ihre Nachrichten, für angehängte Dateien und für Ergebnisse von Werkzeugen (z. B. Mails aus Microsoft 365). Assistenten, die auf einem maskierten Modell aufbauen, werden genauso maskiert.

**Die Statuszeile unter der Antwort:**

- 🔒 **Maskiert: 2 Namen, 1 E-Mail-Adresse**: Das wurde in Ihrer letzten Nachricht ersetzt. Daneben stehen die Token-Zahlen (Abschnitt 16).
- 🔒 **Maskierung aktiv, nichts erkannt**: In Ihrer letzten Nachricht war nichts zu maskieren. Namen aus früheren Nachrichten bleiben trotzdem maskiert, sie werden nur nicht mehr gezählt.
- 🔓 **Maskierung für diesen Chat aus**: Sie haben den Schalter *Unmasked* eingeschaltet (siehe unten).
- Ein Klick auf die Zeile klappt sie auf: Dort steht jeder maskierte Wert mit dem Grund, z. B. *Name „Anna Bauer“: erkannt, Sicherheit 85 %, Deutsch*. So sehen Sie, was ersetzt wurde und was nicht.

![Antwort mit Statuszeile: Maskiert: 1 Name, 1 E-Mail-Adresse](images/maskierung-statuszeile.png)

![Aufgeklappte Statuszeile mit jedem maskierten Wert](images/maskierung-details.png)

**Maskierung für einen Chat ausschalten: Schalter "Unmasked"**

Manchmal stört die Maskierung, etwa bei einer Recherche zu einer bekannten Person: Aus dem Namen wird `<PERSON_1>`, und das Modell kann sein Wissen über die Person nicht nutzen. Dann schalten Sie im **+**-Menü den Schalter **Unmasked** (offenes Schloss) ein.

- Er gilt nur für **diesen Chat** und nur in diesem Browser. Jeder neue Chat beginnt wieder mit Maskierung.
- Schalten Sie ihn nur ein, wenn der Chat keine vertraulichen Personendaten enthält: Mit dem Schalter geht auch der bisherige Verlauf unmaskiert an den Anbieter.
- Bei Assistenten fehlt der Schalter manchmal; dann wählen Sie für diese Frage das Basismodell.

**Fehler melden: "Maskierung falsch?"**

Unter einer maskierten Antwort gibt es eine Schaltfläche mit geschlossenem Schloss: **Maskierung falsch?**. Damit melden Sie mit ein, zwei Klicks, dass

- etwas maskiert wurde, das kein Name war (z. B. „Outlook“ war kein Name),
- ein Name oder etwas anderes (E-Mail, Telefon, IBAN …) nicht maskiert wurde, oder
- die Antwort wegen der Maskierung schlechter war.

Gespeichert wird nur, **wo** die Stelle in Ihrem Chat steht, nie der Wert selbst. HXS verbessert damit die Erkennung. Nach dem Melden erscheint in der Statuszeile ein 💬.

![Dialog „Maskierung falsch?“](images/maskierung-feedback.png)

**Grenzen:**

- Die Erkennung ist automatisch und nicht perfekt. Seltene Namen, Namen in Tabellen oder Listen können durchrutschen, gewöhnliche Wörter werden manchmal für Namen gehalten.
- Die Maskierung ersetzt nicht die Regeln aus Abschnitt 19: Passwörter, Zugangsdaten und besonders schützenswerte Daten geben Sie trotzdem nicht ein.
- Weil das Modell nur Platzhalter sieht, kann es z. B. nicht erkennen, ob eine Person männlich oder weiblich ist. Prüfen Sie Anreden.

## 16. Weitere Funktionen

- **Token-Anzeige:** Unter jeder Antwort steht eine Zeile mit den Tokens der Anfrage (⬆︎) und der Antwort (⬇︎), der Auslastung des Chats und der Dauer. So sehen Sie, wann ein Chat teuer wird.
- **Quellen:** Antworten auf Dateien, Wissensdatenbanken und gelesene Webseiten tragen Quellennummern in eckigen Klammern. Mit der Maus darüber sehen Sie einen Auszug, ein Klick öffnet die Quelle neben dem Chat, bei PDFs mit der Seite.
- **Lange Chats:** Wird ein Chat sehr lang, fasst das Modell die älteren Nachrichten zusammen; im Chat steht dann **Kontext verdichtet**. Mit **/status** sehen Sie, wie voll der Chat ist. Für ein neues Thema ist ein neuer Chat trotzdem besser.
- **Nachfragen zu einer Stelle:** Text in einer Antwort markieren und **Fragen** wählen.
- **Erinnerungen (Memory):** Die KI kann sich Dinge über Sie merken (z. B. "Ich arbeite im Vertrieb, antworte kurz"). Verwalten unter **Einstellungen → Personalisierung**. Dort können Sie Einträge ansehen und löschen. Achtung: Erinnerungen, die in einem geteilten **Ordner** entstehen, gehören zum Ordner und sind für alle Mitglieder des Ordners sichtbar.
- **Temporärer Chat:** Wird nicht gespeichert und hinterlässt keine Erinnerungen. Einschalten in der Modellauswahl oben. Wollen Sie ihn doch behalten, können Sie ihn nachträglich speichern.
- **Ordner:** Chats in Ordner sortieren (links in der Seitenleiste).
- **Notizen:** In der **Bibliothek** eigene Notizen anlegen und mit der KI überarbeiten. Im Chat holen Sie sie über **+ → Anhänge → Aus der Bibliothek anhängen** dazu.
- **Chat teilen:** Über das Menü eines Chats einen Link erzeugen, den angemeldete Kolleginnen und Kollegen öffnen können.
- **Mehrere Modelle vergleichen:** In der Modellauswahl ein zweites Modell hinzufügen. Dieselbe Frage wird dann von beiden beantwortet.
- **Antworten bewerten:** Daumen hoch/runter unter einer Antwort hilft, die Plattform zu verbessern.
- **Sub-Agenten** (nur Power-User): Bei großen Aufgaben kann das Modell Teilaufgaben an weitere Modell-Läufe abgeben und sie parallel erledigen lassen.

## 17. Zusatzfunktionen von HXS im Überblick

Neben den Funktionen von Open WebUI richtet HXS auf der Plattform eigene Zusatzfunktionen (Plugins) ein. Einige gibt es überall, andere nur, wenn Ihr Unternehmen sie freigeschaltet hat.

| Funktion | Wo Sie sie sehen | Verfügbar |
|---|---|---|
| **Export to Word** | Schaltfläche unter jeder Antwort (Abschnitt 11) | überall |
| **E-Mail-Karte** | wenn Sie um eine E-Mail bitten (Abschnitt 11) | überall |
| **PowerPoint** | wenn Sie um eine Präsentation bitten (Abschnitt 10) | überall |
| **Datei nach Dateien & Werkzeuge kopieren** | im Hintergrund, wenn die KI eine angehängte Datei ändern soll (Abschnitt 4) | überall |
| **Token-Anzeige** | Zeile unter jeder Antwort (Abschnitt 16) | überall |
| **Markdown-Korrektur** | im Hintergrund: repariert fehlerhafte Tabellen und Listen in Antworten | überall |
| **Modellwechsel nach Werkzeugen** | im Hintergrund: Sie können das Modell auch wechseln, nachdem ein anderes Modell Werkzeuge benutzt hat | überall |
| **Maskierung**: Statuszeile, Schalter *Unmasked*, *Maskierung falsch?* | unter der Antwort und im **+**-Menü (Abschnitt 15) | Modelle mit Maskierung |
| **Datenzonen-Schutz** | Meldung, wenn ein EU-Chat mit einem Modell außerhalb der EU weitergehen soll (Abschnitt 19) | Unternehmen mit EU-Modellen |
| **OneDrive- und SharePoint-Auswahl** | **+ → Anhänge** (Abschnitt 4) | nach Freischaltung |
| **Microsoft 365** (Mail, Kalender, Dateisuche) | **+ → Werkzeuge** (Abschnitt 5) | nach Freischaltung |
| **Jira & Confluence** | **+ → Werkzeuge** (Abschnitt 5) | nach Freischaltung, nur mit Atlassian Cloud |

## 18. Gute Prompts schreiben

1. **Ziel nennen:** Was soll am Ende herauskommen? ("eine E-Mail", "eine Tabelle", "5 Ideen")
2. **Kontext geben:** Für wen, wozu, welcher Hintergrund? Lieber zu viel als zu wenig.
3. **Form festlegen:** Länge, Tonfall, Struktur ("max. 150 Wörter", "Du-Form", "als Tabelle").
4. **Beispiele zeigen:** Ein Beispiel für den gewünschten Stil wirkt besser als jede Beschreibung.
5. **Nachbessern:** Die erste Antwort ist ein Entwurf. Sagen Sie konkret, was anders sein soll.

KI kann sich irren und Fakten erfinden. Prüfen Sie wichtige Aussagen, Zahlen und Zitate, besonders bevor Sie sie weitergeben.

## 19. Datenschutz und Vertraulichkeit

- Die Plattform wird von HXS für Ihr Unternehmen betrieben. Ihre Chats sind für andere Benutzerinnen und Benutzer nicht sichtbar, sofern Sie sie nicht selbst teilen.
- Ihre Eingaben werden zur Beantwortung an den Anbieter des gewählten Modells übermittelt (z. B. OpenAI, Google, Anthropic). Die Anbieter verwenden diese Daten laut ihren Geschäftsbedingungen für Firmenkunden nicht zum Training ihrer Modelle.
- Bei Modellen mit **Maskierung** gehen Namen, E-Mail-Adressen und ähnliche Daten nur als Platzhalter an den Anbieter (Abschnitt 15).
- Modelle mit **(EU)** im Namen werden nur in der EU verarbeitet. Damit ein Chat nicht versehentlich die EU verlässt, lässt er sich nach einem EU-Modell nur mit EU-Modellen fortsetzen. Wählen Sie ein anderes Modell, erscheint die (englische) Meldung *"This chat used … Please start a new chat …"*: Beginnen Sie für dieses Modell einen neuen Chat.
- **Konnektoren** (Microsoft 365, Jira & Confluence) arbeiten mit Ihren eigenen Rechten. Was sie finden, geht wie Ihre Nachrichten an den Anbieter des Modells.
- **Nicht eingeben:** Passwörter, Zugangsdaten, Kreditkarten- und Bankdaten sowie besondere Kategorien personenbezogener Daten (z. B. Gesundheitsdaten), sofern Ihr Unternehmen das nicht ausdrücklich erlaubt. Das gilt auch bei eingeschalteter Maskierung.
- Personenbezogene Daten von Kundinnen und Kunden oder Kolleginnen und Kollegen nur, soweit es für die Aufgabe nötig ist. Oft reicht es, Namen zu ersetzen ("Kunde A").
- Es gelten die internen Richtlinien Ihres Unternehmens zur KI-Nutzung. Im Zweifel fragen Sie Ihre IT oder Ihre Datenschutzbeauftragte bzw. Ihren Datenschutzbeauftragten.
- Ergebnisse der KI sind Vorschläge: Die Verantwortung für den weiteren Gebrauch liegt bei Ihnen.

## 20. Häufige Fragen

**Ich sehe ein Modell oder eine Funktion aus dieser Anleitung nicht.**
Ihr Unternehmen schaltet Modelle und Funktionen frei. Wenden Sie sich an Ihre IT.

**Ich kann keinen Assistenten, keine Wissensdatenbank oder Vorlage anlegen.**
Das dürfen in der Regel nur Power-User. Ihr Unternehmen legt fest, wer dazugehört.

**Die Antwort ist abgeschnitten oder bricht ab.**
"Weiter" schreiben, oder die Antwort mit dem Pfeil-Symbol neu erzeugen lassen. Bei sehr langen Chats hilft ein neuer Chat.

**Die KI sagt, sie habe eine Datei erstellt, aber ich kann sie nicht herunterladen.**
Prüfen Sie am Wolken-Symbol, ob **Dateien & Werkzeuge** eingeschaltet ist, und lassen Sie die Datei neu erstellen. Wenn die Datei nur als Text oder Link ohne Download erscheint: "Zeig mir die Datei an" schreiben.

**Das Modell kennt aktuelle Ereignisse nicht.**
Websuche einschalten bzw. "Recherchiere im Web …" schreiben.

**In der Antwort steht `<PERSON_1>` statt eines Namens, oder das Modell kennt eine bekannte Person nicht.**
Das ist die Maskierung (Abschnitt 15). Normalerweise setzt die Plattform die Namen in der Antwort wieder ein. Braucht das Modell die echte Person (z. B. für eine Recherche), schalten Sie im **+**-Menü **Unmasked** ein. Fehler der Erkennung melden Sie mit **Maskierung falsch?**.

**Beim Modellwechsel erscheint "This chat used … Please start a new chat".**
Der Chat lief mit einem EU-Modell und darf nicht mit einem Modell außerhalb der EU weitergehen. Beginnen Sie einen neuen Chat für das andere Modell.

**Beim Klick auf OneDrive passiert nichts.**
Der Browser hat das Pop-up-Fenster blockiert. Im Edge (und in Chrome) zeigt ein Symbol rechts in der Adressleiste das an: darauf klicken, Pop-ups für die Adresse der Plattform immer zulassen und die Auswahl erneut öffnen.

**Microsoft 365 oder Jira & Confluence fragt wieder nach der Anmeldung.**
Die Anmeldung ist abgelaufen. Im **+**-Menü unter **Werkzeuge** auf den Konnektor klicken und erneut anmelden.

**Ich komme nicht mehr hinein.**
Die Anmeldung läuft über Ihr Microsoft-Firmenkonto. Nach einem Update der Plattform müssen Sie sich manchmal neu anmelden. Wenden Sie sich an Ihre IT, wenn die Anmeldung dort nicht klappt oder Sie keinen Zugriff auf die Plattform haben.
