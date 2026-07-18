# 📚 Handbuch für Fachbereiche & Editoren

Dieses Handbuch richtet sich an die Fachbereichsleiter und Editoren der Website des Freiherr-vom-Stein-Gymnasiums. Es erklärt, wie Seiten gepflegt, das Menü verwaltet und das integrierte Wiki genutzt wird.

## 📝 Seiten bearbeiten und anlegen

### 1. Anmeldung am System
1. Rufe die Adresse `https://freiherr-vom-stein-gymnasium.de/wp-admin/` auf.
2. Klicke auf den blauen Button **"Mit Microsoft 365 anmelden"**.
3. Logge dich mit deiner schulischen E-Mail-Adresse (`vornamen.nachname@steingymnasium.de`) und deinem Microsoft-Passwort ein.
4. Nach dem erfolgreichen Login wirst du direkt in das WordPress-Backend weitergeleitet.

### 2. Eine Fachbereichsseite bearbeiten
1. Gehe im linken Menü auf **Seiten -> Alle Seiten**.
2. Nutze das Suchfeld, um nach deinem Fachbereich (z.B. "Mathematik") zu suchen.
3. Fahre mit der Maus über den Eintrag und klicke auf **Bearbeiten**.
4. Nimm die Änderungen im Gutenberg-Editor vor.
5. Klicke oben rechts auf **Aktualisieren**, um die Änderungen live zu schalten.

### ⚠️ Wichtig für Fächer (Zuordnung):
Alle Fachbereiche sind hierarchisch der Seite **Lehrkräfte** (kollegium) untergeordnet. Wenn du ein neues Fach anlegst, stelle sicher, dass unter *Seiteneinstellungen -> Attribute -> Übergeordnete Seite* die Seite **Lehrkräfte** ausgewählt ist.

---

## 📖 Nutzung des integrierten Wikis

Auf der Website ist das **Steingymnasium Frontend Wiki** integriert. Dieses dient als interne Knowledgebase für Lehrkräfte.

### 1. Wiki aufrufen
Das Wiki ist im Frontend der Website auf einer geschützten Seite (z.B. `/wiki/` oder `/schulinterne-knowledgebase/`) eingebettet. Du musst eingeloggt sein und Redakteur-Rechte besitzen, um Inhalte zu sehen und zu bearbeiten.

### 2. Neuen Wiki-Eintrag erstellen
1. Klicke im Wiki-Interface auf den Button **+ Neue Seite**.
2. Gib einen aussagekräftigen **Titel** ein.
3. Wähle bei Bedarf eine **übergeordnete Wiki-Seite** (um eine Ordnerstruktur aufzubauen).
4. Füge **Tags** (kommagetrennt) hinzu, um die Auffindbarkeit zu verbessern.
5. Schreibe deinen Text im Editor-Feld.
6. Klicke auf **Speichern**.

### 3. Verweise erstellen (Cross-Referencing)
Du kannst in einem Wiki-Beitrag direkt auf einen anderen Wiki-Beitrag verweisen, indem du folgenden Shortcode im Editor verwendest:
`[wiki id="123"]` (wobei 123 die ID der Ziel-Wiki-Seite ist). Dadurch wird automatisch ein korrekter Link mit dem Titel der Zielseite erzeugt.
