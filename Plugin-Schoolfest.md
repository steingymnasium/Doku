# 🔌 Steingymnasium Schoolfest Plugin

Dieses Plugin dient der Organisation von Bedarfen und Standbesetzungen für Schulfeste. Es ermöglicht es dem Elternvorstand oder Orgateam, Bedarfe (Essen, Getränke, Hilfen) auszuschreiben und Eltern die Möglichkeit zu geben, sich direkt einzutragen.

## 📊 Tabellenstruktur in der Datenbank

Das Plugin arbeitet mit fünf Tabellen:
1. `wp_sfo_classes` – Klassenstufen, Buchstaben, Elternsprecher-E-Mails und Magic Tokens.
2. `wp_sfo_global_requirements` – Globale Bedarfs-Sollwerte (z.B. "Kartoffelsalat", "30 Portionen").
3. `wp_sfo_stands` – Feststände mit Start- und Endzeiten.
4. `wp_sfo_requirements` – Klassen-spezifische Bedarfe (Essen, Trinken, Schichten).
5. `wp_sfo_assignments` – Zuweisungen (wer bringt was mit / wer macht welche Schicht).

## 📋 Funktionsweise

* **Bedarfsermittlung:** Der Admin legt globale Bedarfe fest und ordnet sie Klassen zu.
* **Schichtplanung:** Stände und Schichtzeiten werden erfasst und den Klassen zur Besetzung zugeteilt.
* **Eltern-Eintragung:** Eltern können sich über Frontend-Seiten für bestimmte Aufgaben oder Sachspenden eintragen. Die Zuweisungen werden in `wp_sfo_assignments` als `confirmed` gespeichert.
* **Daten-Export/Import:** Das Plugin bietet Schnittstellen, um Klassenlisten und Elternkontakte in das *Stein-Gymnasium Elternschafts-Plugin* zu exportieren.
