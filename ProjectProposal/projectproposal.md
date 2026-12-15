# Interaktive Web-App zum Lösen und Lernen des 3x3-Zauberwürfels

## 1. Ausgangslage

### 1.1. Ist-Situation

Schülerinnen, Schüler sowie private Anwender stehen beim Erlernen des 3x3-Zauberwürfels vor dem Problem, dass viele Anleitungen auf der Singmaster-Notation (z. B. `R U R' U'`) basieren. Das Übertragen dieser Buchstabenkombinationen in reale Drehbewegungen erfordert viel Abstraktionsvermögen.

Für die einzelnen Teilbereiche gibt es bereits gute Online-Angebote:

| Kategorie | Beispiele | Stärken | Schwächen |
| --- | --- | --- | --- |
| Online-Solver mit 3D-Würfel | ruwix.com, grubiks.com, cube-solver.com | Farbeingabe, Lösungsberechnung (Kociemba, ca. 20–25 Züge), animierte Lösung am 3D-Würfel | Die Computer-Lösung folgt keiner Lernmethode und ist für Anfänger nicht nachvollziehbar. Kein Lernpfad, kein Fortschritt. |
| Lernseiten | jperm.net, speedcubedb.com, Ruwix-Anleitung | Ausführliche Erklärungen der Anfängermethode und von CFOP, vollständige Algorithmenlisten | Überwiegend englisch, Algorithmen meist als Video oder Buchstabenfolge. Ein Fall kann nicht direkt an einem interaktiven 3D-Würfel geübt werden. |
| Timer | csTimer | Professioneller Speedcubing-Timer mit Scrambles und Statistiken | Richtet sich an Fortgeschrittene, enthält keine Lerninhalte. |

Die bestehenden Angebote decken also jeweils nur einen Teilbereich ab. Wer den Würfel lernen will, muss zwischen mehreren Webseiten wechseln.

### 1.2. Verbesserungspotenziale

- **Hohe mentale Hürde:** Die Übersetzung abstrakter Notationen wie `R'` in echte Drehungen führt bei Anfängern zu Frustration und oft zum Abbruch des Lernversuchs.
- **Getrennte Tools:** Solver, Lernseiten und Timer sind auf verschiedene Webseiten verteilt, was zu einem ständigen Wechsel zwingt.
- **Kein Üben am 3D-Modell:** Lernseiten zeigen Algorithmen meist als Text oder Video. Man kann einen bestimmten Fall nicht gezielt an einem interaktiven 3D-Würfel nachspielen und üben.

**Was unsere Lösung anders macht:**

1. **Ein 3D-Modell für alles:** Solver und Lernbereich verwenden dasselbe interaktive 3D-Modell.
2. **Algorithmen zum Durchklicken:** Jeder Algorithmus im Lernbereich ist am 3D-Würfel Zug für Zug vor- und zurückspielbar.
3. **Übungsfälle auf Knopfdruck:** Zu jedem Lernschritt erzeugt die App einen passenden Würfelzustand, an dem genau dieser Fall geübt werden kann.
4. **Deutschsprachiger Lernpfad:** Klare Reihenfolge von der Anfängermethode bis zu fortgeschrittenen Methoden (CFOP, Roux), mit gespeichertem Fortschritt.
5. **Timer mit Bezug zum Lernen:** Die gemessenen Zeiten zeigen, wie sich das Gelernte auswirkt.

### 1.3. Stakeholder

| Stakeholder | intern / extern | Interest |
| --- | --- | --- |
| Betreuungslehrkraft (Birgit Schröder) | intern | Freigabe des Projektantrags, Begleitung und Abnahme der Meilensteine, Bewertung |
| Projektteam | intern | Erfolgreiche Umsetzung des Projekts, Einhaltung der Vorgaben und Vertiefung der Web-Entwicklungskompetenzen |
| Schüler und Einsteiger | extern | Einfaches, frustfreies Erlernen des Zauberwürfels durch visuelle Unterstützung |
| Hobby- und Speedcuber | extern | Messung von Bestzeiten, Highscores, Erlernen fortgeschrittener Methoden |
| Registrierte Nutzer | extern | Sicherer Umgang mit ihren Login-Daten und gespeicherten Zeiten, Möglichkeit, das eigene Konto zu löschen |
| Datenschutz (DSGVO, Schule als Verantwortliche) | intern | Datenschutzkonforme Verarbeitung personenbezogener Daten: so wenige Daten wie möglich, Passwörter nur gehasht |
| Affiliate-Partner (Shops) | extern | Platzierung von Empfehlungslinks für Zauberwürfel und Zubehör |

## 2. Zielsetzung

### 2.1. Goals

Mindmap-Struktur der Kernfunktionen:

- **UI/UX & Layout:** Einheitliches Design, responsive Struktur
- **3D-Modell & Solver:** 3x3-Ansicht, freie Drehung, Farb-Editor, automatischer Solver, animierte Züge
- **Lernbereich:** Anfängermethode (Layer-by-Layer) für Einsteiger, fortgeschrittene Methoden (CFOP, Roux), Methodenvergleich, Übungsfälle
- **Timer & Konten:** Speedcubing-Timer, Benutzer-Login, Highscores
- **Shop-Empfehlungen:** Affiliate-Links zu Zauberwürfeln und Zubehör
- **Optional:** Battle-Modus (Entscheidung noch offen), weitere Würfel (z. B. 2x2, 4x4), sobald der 3x3 vollständig funktioniert

| Goal | Type | For whom | How you can tell (success criterion) |
| --- | --- | --- | --- |
| Bereitstellung eines interaktiven 3D-Modells mit Farb-Editor | outcome goal | Alle Nutzer | Eine Testperson kann den 3x3-Würfel im Browser frei rotieren, alle 6 Ebenen (U, D, L, R, F, B) manuell drehen und alle 54 Felder über den Farb-Editor neu einfärben. |
| Bereitstellung eines automatischen Solvers mit 3D-Animation | outcome goal | Einsteiger & Cuber | Unterstützt werden alle gültigen 3x3-Zustände (6 verschiedene Mittelsteine, jeweils genau 9 Felder pro Farbe und gültige Stein-Orientierung); ungültige Farbeingaben werden erkannt und mit einer klaren Fehlermeldung abgelehnt. Bei mindestens 10 getesteten gemischten Würfeln führt die berechnete Zugfolge am Ende zu 6 einfarbigen Seiten, und die 3D-Animation führt exakt dieselben Züge in derselben Reihenfolge aus wie der angezeigte Lösungstext. |
| Bereitstellung eines strukturierten Lernbereichs | outcome goal | Einsteiger & Fortgeschrittene | Die Lernseite enthält: (1) eine bebilderte Erklärung der Singmaster-Notation (`R`, `R'`, `L`, `L'`, `U`, `U'`, `D`, `D'`, `F`, `F'`, `B`, `B'`), (2) für **Einsteiger** eine vollständige Schritt-für-Schritt-Anleitung für die 7 Phasen der Layer-by-Layer-Anfängermethode inklusive interaktiver 3D-Beispielanimation pro Schritt sowie (3) für **Fortgeschrittene** mindestens zwei Methoden: **CFOP** (Cross, F2L, 2-Look-OLL mit 10 und 2-Look-PLL mit 6 Algorithmen) und **Roux** (First Block, Second Block, CMLL, letzte sechs Kanten), jeweils mit Schritt-für-Schritt-Erklärung, Algorithmentabelle und 3D-Animation. (4) Eine Vergleichsseite zeigt für jede Methode Schwierigkeit, Anzahl der Algorithmen und durchschnittliche Zuganzahl, damit Nutzer nach der Anfängermethode die passende Methode wählen können. Zu jedem Schritt kann ein passender Übungsfall erzeugt werden. |
| Implementierung eines Speedcubing-Timers | outcome goal | Speedcuber | Eine Testperson kann den Timer per Leertaste bzw. Antippen starten und stoppen. Vor jedem Versuch wird ein zufälliger Scramble angezeigt. Nach 12 Versuchen werden Bestzeit, Ao5 und Ao12 korrekt angezeigt. Ohne Login bleiben die Zeiten nach einem Neuladen der Seite lokal im Browser erhalten. |
| Implementierung von Benutzerkonten und Highscores | outcome goal | Speedcuber | Eine Testperson kann sich registrieren und anmelden, eine gemessene Zeit unter ihrem Account speichern und diese in der Highscore-Liste wiederfinden. Sie kann einen zweiten Test-Account als Freund hinzufügen und dessen Bestzeiten in einer Freundes-Rangliste sehen. Nach einem Logout und erneutem Login auf einem anderen Gerät sind Zeiten und Lernfortschritt noch vorhanden. Die Testperson kann ihr Konto samt allen Daten selbst löschen. |
| Einbindung von Affiliate-Links | outcome goal | Einsteiger & Cuber | Auf einer eigenen Empfehlungsseite und im Lernbereich werden mindestens 3 Zauberwürfel bzw. Zubehörartikel mit Affiliate-Link angezeigt. Jeder Link ist als Werbung gekennzeichnet und öffnet den Shop in einem neuen Tab. Die App ist ohne Klick auf einen Link vollständig nutzbar. Die kommerzielle Nutzung ist vorab mit der Betreuungslehrkraft abgeklärt. |
| Battle-Modus (optional, Umsetzung noch offen) | outcome goal | Speedcuber | Zwei angemeldete, miteinander befreundete Test-Accounts können ein 1-gegen-1-Battle im Modus „First to 3“ starten: Beide erhalten pro Runde denselben Scramble, sehen die Zeit des Gegners in Echtzeit, wer zuerst 3 Runden gewinnt, wird als Sieger angezeigt. Ob dieses Ziel umgesetzt wird, entscheidet das Team zu Beginn von M4 gemeinsam mit der Betreuungslehrkraft. |
| Weitere Würfel (optional, erst nach fertigem 3x3) | outcome goal | Alle Nutzer | Mindestens ein weiterer Würfel (z. B. 2x2 oder 4x4) kann im 3D-Modell angezeigt, frei rotiert und Ebene für Ebene gedreht werden. Für diesen Würfel gibt es eine Anfänger-Anleitung mit 3D-Animation, und der Timer kann für ihn genutzt werden. Mit der Umsetzung wird erst begonnen, wenn alle Ziele für den 3x3-Würfel erfüllt sind. |

(Konkurrierende Ziele: Sollte die Entwicklungszeit knapp werden, hat die Stabilität der Kernfunktionen — interaktives 3D-Modell und Solver — oberste Priorität vor dem Lernbereich, dem Timer, den Benutzerkonten und den Affiliate-Links. Im Lernbereich gilt die Reihenfolge Anfängermethode, CFOP, Roux. Der Battle-Modus und weitere Würfel haben die niedrigste Priorität.)

### 2.2. Non-Goals

- Es soll nicht einfach nur eine Anleitung zum Lösen eines Zauberwürfels sein.
- Es wird **kein eigener Lösungsalgorithmus** geschrieben, sondern eine bestehende Bibliothek verwendet (siehe Kapitel 5).
- Es gibt **keinen eigenen Shop** und keine Zahlungsabwicklung in der App. Käufe finden ausschließlich bei den verlinkten Partner-Shops statt.
- Weitere Würfel werden erst entwickelt, wenn der 3x3-Würfel vollständig funktioniert. Andere Puzzle-Formen (z. B. Pyraminx, Megaminx) sind nicht geplant.
- Es gibt keine Farberkennung per Kamera.
- Es wird keine native mobile App für iOS oder Android entwickelt.
- Es wird kein automatisches Backup-System oder Cloud-Speicher für Gast-Nutzer bereitgestellt (Daten von Nicht-Registrierten werden ausschließlich lokal im Browser verwaltet).
- Der Markenname „Rubik's“ ist eine eingetragene Marke und wird weder im Projektnamen noch im Logo verwendet.

## 3. Chancen und Risiken

**Chancen:**

- Das Team erwirbt fundierte Praxiserfahrung in der Implementierung von 3D-Grafiken im Browser, in Angular und in der Entwicklung eines Backends mit Login.
- Klare Alleinstellung gegenüber bestehenden Angeboten durch die Verbindung von Solver, Lernbereich und Übungsfällen in einem gemeinsamen 3D-Modell.

**Risiken:**

| Risiko | Gegenmaßnahme |
| --- | --- |
| Technische Komplexität bei 3D-Animationen (Gimbal Lock / Drehungslogik) | Frühzeitige Erstellung eines Prototyps mit three.js, Nutzung bewährter Beispiele. |
| Solver-Bibliothek passt nicht zum eigenen Datenmodell | Früh testen, in welchem Format die Bibliothek den Würfelzustand erwartet (54-Zeichen-Facelet-String), und das eigene Modell daran ausrichten. Ausweichmöglichkeit: Bibliothek `cube-solver`. |
| Initialisierung des Solvers dauert einige Sekunden und blockiert die Oberfläche | Solver in einem Web Worker ausführen, Ladeanzeige. |
| Unlösbare Konfigurationen durch manuelle Farbeingabe | Validierende Logik vor Übergabe an den Solver. |
| Sicherheitslücken bei Login und gespeicherten Daten | Passwörter mit bcrypt hashen, bewährte Bibliotheken verwenden, möglichst wenige personenbezogene Daten speichern, Code-Review durch eine zweite Person. |
| Lerninhalte für mehrere Methoden sind aufwendiger als geplant | Methoden nacheinander umsetzen: zuerst die Anfängermethode vollständig, dann CFOP, dann Roux. Alle Methoden verwenden dieselbe Seitenstruktur und dasselbe 3D-Modell. |
| Weitere Würfel erfordern Umbau des 3D-Modells | Das 3D-Modell wird von Anfang an für beliebige Würfelgrößen (NxN) aufgebaut, auch wenn zuerst nur der 3x3 genutzt wird. |
| Für weitere Würfel gibt es keine passende Solver-Bibliothek | Der Solver ist für weitere Würfel kein Pflichtteil. Diese bekommen zuerst nur 3D-Modell, Anleitung und Timer. |
| Affiliate-Links werden von der Schule nicht freigegeben | Vorab mit der Betreuungslehrkraft abklären. Die Links sind ein eigenständiges Modul und können ohne Auswirkung auf die restliche App weggelassen werden. |
| Battle-Modus (Echtzeit-Kommunikation) ist zu aufwendig | Wird zu Beginn von M4 entschieden und innerhalb von M4 als letzte Funktion umgesetzt, nachdem alle anderen Ziele erfüllt sind. |

**Annahmen & Quellen:**

- Standardisierte Algorithmen (Layer-by-Layer-Methode, CFOP) lassen sich fehlerfrei in Web-Technologien darstellen (Quelle: dokumentierte Cubing-Algorithmen, z. B. jperm.net, und Singmaster-Konventionen).
- Die Solver-Bibliothek cubejs löst jeden gültigen Zustand in höchstens 22 Zügen (Quelle: Dokumentation auf github.com/ldez/cubejs).

## 4. Planning

Finanzieller Rahmen: 0 € (Open-Source-Tools und freie Hosting-Plattformen). Personalrahmen: 4 Teammitglieder im Rahmen des Unterrichts.

Meilenstein M1 ist abgeschlossen. Bis Juni 2027 folgen drei große Meilensteine: zuerst Planung und Design, dann der Kern (3D-Modell und Solver), danach schrittweise die Lern- und Extrafunktionen. Die Meilensteine im Antrag und in GitHub sind identisch. Jedes Issue in GitHub erhält eine Beschreibung mit Akzeptanzkriterien, eine verantwortliche Person und einen dieser Meilensteine.

| Milestone (verifiable result) | Date | Responsible | Effort (h) |
| --- | --- | --- | --- |
| M1: Projektauftrag, Repository-Struktur ✅ | 01.12.2026 | Valentin E., Fabian B., Matheo K., Richard P. | 3–4 h |
| M2: Planung & Website-Design – Website-Struktur, Layout und grundlegendes Design sind festgelegt, Mockups liegen im Ordner `docs`, das Angular-Grundgerüst läuft | 29.06.2027 | Valentin E., Fabian B., Matheo K., Richard P. | [ca. 15 h] |
| M3: Kern der Website – interaktives 3D-Modell mit Orbit Controls, drehbaren Ebenen und Farb-Editor (Squares Coloring), Solver mit 3D-Animation (Goals 1 und 2 erfüllt) | 29.06.2027 | Valentin E., Fabian B., Matheo K., Richard P. | [ca. 30 h] |
| M4: Lern- und Extrafunktionen – Lernbereich mit Anfängermethode, CFOP, Roux und Methodenvergleich (Goal 3), Timer (Goal 4), Benutzerkonten mit Freunden und Highscores (Goal 5), Affiliate-Links (Goal 6), falls beschlossen Battles zwischen Freunden (Goal 7); Tests, Dokumentation und Präsentation | 29.06.2027 | Valentin E., Fabian B., Matheo K., Richard P. | [ca. 20 h] |

Innerhalb von M4 gilt die Reihenfolge: Lernbereich (Anfängermethode, CFOP, Roux), Timer, Konten mit Freunden und Highscores, Affiliate-Links, zuletzt Battles. Weitere Würfel (Goal 8) werden nur umgesetzt, wenn nach M4 noch Zeit bleibt, oder als Erweiterung nach Juni 2027.

## 5. Technology

- **Language:** TypeScript wird im Frontend und im Backend genutzt. So arbeitet das ganze Team mit einer Sprache, und Fehler werden durch die Typisierung früher erkannt.
- **Framework:** Angular wird verwendet, da es in WMC-3 unterrichtet wird und eine klare, komponentenbasierte Struktur für die einzelnen Bereiche (3D-Modell, Solver, Lernbereich, Timer, Profil) bietet.
- **3D-Bibliothek:** three.js wird für das 3D-Modell verwendet. Es ist die verbreitetste WebGL-Bibliothek, bietet viele Beispiele für Würfel-Animationen und lässt sich in eine Angular-Komponente einbinden. Das Modell wird für beliebige Würfelgrößen (NxN) programmiert, damit später weitere Würfel ohne Neuentwicklung ergänzt werden können.
- **Solver:** Der Lösungsalgorithmus wird nicht selbst geschrieben. Wir verwenden die Open-Source-Bibliothek **cubejs** (MIT-Lizenz), die den Zwei-Phasen-Algorithmus von Herbert Kociemba umsetzt. Ein eigener Solver würde einen großen Teil des Projektaufwands verbrauchen. Die Bibliothek läuft direkt im Browser in einem Web Worker. Die berechnete Lösung ist kurz, folgt aber keiner Lernmethode; die Methoden werden im Lernbereich vermittelt. cubejs unterstützt nur den 3x3-Würfel. Für weitere Würfel wird bei Bedarf eine eigene Bibliothek gesucht.
- **Backend:** Node.js mit Express stellt eine REST-API für Registrierung, Login (JWT), Zeiten, Highscores und Lernfortschritt bereit.
- **Data Storage:** SQLite dient der Speicherung von Benutzerkonten (Passwörter nur als bcrypt-Hash), Bestzeiten und Lernfortschritt. Die Datenbank ist eine einfache Datei, braucht keinen externen Dienst und reicht für die erwartete Datenmenge. Daten von Gast-Nutzern werden nur im localStorage des Browsers gespeichert.
- **Echtzeit (nur bei Battle-Modus):** Falls der Battle-Modus umgesetzt wird, läuft die Echtzeit-Kommunikation über WebSockets (Socket.IO) im bestehenden Node.js-Backend.
- **Zusammenarbeit:** GitHub mit Issues, Milestones und Pull Requests; der `main`-Branch ist geschützt, jede Änderung wird von einer zweiten Person geprüft.
- **Target Platform:** Die moderne Webbrowser-Umgebung (Desktop und Mobile) wird als Zielplattform gewählt, um eine Nutzung ohne lokale Installationen zu ermöglichen.
