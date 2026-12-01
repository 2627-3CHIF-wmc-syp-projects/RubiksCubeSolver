# Interaktive Web-App zum Lösen und Lernen des 3x3-Zauberwürfels

## 1. Ausgangslage

### 1.1. Ist-Situation
Schülerinnen, Schüler sowie private Anwender stehen beim Erlernen des 3x3-Zauberwürfels vor dem Problem, dass herkömmliche Anleitungen rein textbasiert sind und auf der Singmaster-Notation (z. B. `R U R' U'`) basieren. Das Übertragen dieser Buchstabenkombinationen in reale Drehbewegungen erfordert viel Abstraktionsvermögen. Im schulischen und privaten Umfeld existiert derzeit keine zentrale Webplattform, die interaktive Lerninhalte mit einer Lösungsberechnung und einem 3D-Modell verknüpft.

### 1.2. Verbesserungspotenziale
* **Hohe mentale Hürde:** Die Übersetzung abstrakter Notationen wie `R'` in echte Drehungen führt bei Anfängern zu Frustration und oft zum Abbruch des Lernversuchs. 
* **Getrennte Tools:** Bestehende Angebote bieten entweder nur statische Erklärungen oder reine Rechner, was zu einem ständigen Wechsel zwischen verschiedenen Webseiten zwingt.
* **Fehlende Visualisierung:** Ohne dreidimensionale Darstellung individueller Würfelzustände ist der Lerneffekt stark eingeschränkt (unnötiger Zeitverlust und Fehlversuche).

### 1.3. Stakeholder

| Stakeholder | internal / extern | Interest |
| --- | --- | --- |
| Projektteam | intern | Erfolgreiche Umsetzung des Projekts, Einhaltung der Vorgaben und Vertiefung der Web-Entwicklungskompetenzen |
| Schüler und Einsteiger | extern | Einfaches, frustfreies Erlernen des Zauberwürfels durch visuelle Unterstützung |
| Hobby- und Speedcuber | extern | Nutzung von Bestzeiten-Messung, Highscores und Vergleichen |
| Affiliate-Partner (Shops) | extern | Platzierung von Empfehlungslinks für Zubehör |
| Datenschutz-Aufsicht / Nutzer | intern / extern | Sicherer und datenschutzkonformer Umgang mit gespeicherten Benutzerdaten und Login-Informationen |

## 2. Zielsetzung

### 2.1. Goals

Mindmap-Struktur der Kernfunktionen:
* **UI/UX & Layout:** Einheitliches Design, responsive Struktur
* **Lernbereich:** Beginner-Guides, Algorithmen-Übersichten (Beginner & Advanced)
* **3D-Modell & Solver:** 3x3-Ansicht, freie Drehung, Farb-Editor, automatischer Solver, animierte Züge
* **Community & Extras:** Speedcubing-Timer, Benutzer-Login, Highscores, Affiliate-Integration

| Goal | Type | For whom | How you can tell (success criterion) |
| --- | --- | --- | --- |
| Bereitstellung eines interaktiven 3D-Modells mit Farb-Editor | outcome goal | Alle Nutzer | Eine Testperson kann den 3x3-Würfel im Browser frei rotieren, alle 6 Ebenen (U, D, L, R, F, B) manuell drehen und alle 54 Felder über den Farb-Editor neu einfärben. |
| Bereitstellung eines automatischen Solvers mit 3D-Animation | outcome goal | Einsteiger & Cuber | Unterstützt werden alle gültigen 3x3-Zustände (6 verschiedene Mittelsteine, jeweils genau 9 Felder pro Farbe und gültige Stein-Orientierung); ungültige Farbeingaben werden erkannt und mit einer klaren Fehlermeldung abgelehnt. Bei mindestens 10 getesteten gemischten Würfeln führt die berechnete Zugfolge am Ende zu 6 einfarbigen Seiten, und die 3D-Animation führt exakt dieselben Züge in derselben Reihenfolge aus wie der angezeigte Lösungstext. |
| Bereitstellung eines strukturierten Lernbereichs | outcome goal | Einsteiger | Die Lernseite enthält: (1) eine bebilderte Erklärung der Singmaster-Notation ($R, R', L, L', U, U', D, D', F, F', B, B'$), (2) eine vollständige Schritt-für-Schritt-Anleitung für die 7 Phasen der Layer-by-Layer-Anfängermethode inklusive interaktiver 3D-Beispielanimation pro Schritt sowie (3) eine übersichtliche Tabelle mit mindestens 10 Advanced-Algorithmen (z. B. OLL/PLL) samt zugehöriger Zugfolge. |
| Implementierung von Timer, Login und Battle-Modus | outcome goal | Speedcuber | Eine registrierte Testperson kann sich anmelden, eine gemessene Zeit im Timer unter ihrem Account speichern, diese in der Highscore-Liste wiederfinden und ein 1-gegen-1-Battle mit identischem Scramble gegen einen zweiten Test-Account starten und beenden. |

*(Konkurrierende Ziele: Sollte die Entwicklungszeit knapp werden, hat die Stabilität der Kernfunktionen — interaktives 3D-Modell und Solver — oberste Priorität vor den Zusatzfeatures wie dem Battle-Modus.)*

### 2.2. Non-Goals
Es soll nicht einfach nur eine Anleitung sein zum lösen von einem Zauberwürfel.
Es wird keine native mobile App für iOS oder Android entwickelt.
Es wird kein automatisches Backup-System oder Cloud-Speicher für Gast-Nutzer bereitgestellt (Daten von Nicht-Registrierten werden ausschließlich lokal im Browser verwaltet).

## 3. Chancen und Risiken
* **Chancen:**
  * Das Team erwirbt fundierte Praxiserfahrung in der Implementierung von 3D-Grafiken im Browser und algorithmischer Problemlösung.
  * Klare Alleinstellung gegenüber klassischen Text-Anleitungen durch direkte visuelle Interaktion.
* **Risiken:**
  * *Technische Komplexität bei 3D-Animationen (Gimbal Lock / Drehungslogik):* Frühzeitige Erstellung eines Prototyps und Nutzung bewährter Bibliotheken.
  * *Unlösbare Konfigurationen durch manuelle Farbeingabe:* Einbau einer validierenden Logik vor Übergabe an den Solver.
* **Annahmen & Quellen:**
  * Standardisierte Algorithmen (z. B. Layer-by-Layer-Methode) lassen sich fehlerfrei in Web-Technologien portieren (Quelle: Dokumentierte Cubing-Algorithmen und Singmaster-Konventionen).

## 4. Planning

*Finanzeller Rahmen: 0 € (Open-Source-Tools und freie Hosting-Plattformen). Personalrahmen: 4 Teammitglieder im Rahmen des Unterrichts.*

| Milestone (verifiable result) | Date | Responsible | Effort (h) |
| --- | --- | --- | --- |
| M1: Projektauftrag, Repository-Struktur | 01.12.2026 | Valentin E., Fabian B., Matheo K. Richard P. | 3-4h |

## 5. Technology
* **Language:** JavaScript / TypeScript wird genutzt, da es eine performante clientseitige Logik für Browser-Anwendungen und nahtlose DOM-Interaktionen ermöglicht.
* **Framework:** React wird verwendet, um eine saubere, komponentenbasierte Struktur der Benutzeroberfläche und ein reaktives State-Management sicherzustellen.
* **Data Storage:** Firebase / SQLite dient der sicheren Speicherung von Benutzerdaten, Authentifizierungsdaten und Bestzeiten für die Highscore-Liste.
* **Target Platform:** Die moderne Webbrowser-Umgebung (Desktop und Mobile) wird als Zielplattform gewählt, um eine barrierefreie Nutzung ohne lokale Installationen zu gewährleisten.