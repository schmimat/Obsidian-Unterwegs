# /regelcheck - Verhaltensregeln gegen den Sockel prüfen

Prüft gründlich, ob alle Verhaltensregeln, die in einem Vault im Lauf der Zeit entstanden sind, im Sockel stehen, ob sie sich widersprechen und ob einzelne aufgeweicht werden müssen. Der Lauf ändert nichts; er liefert drei Tabellen, über die der User je Zeile entscheidet.

**Usage:**
- `/regelcheck` – ganzer Vault (Start im Vault-Root)
- `/regelcheck <Ordner>` – nur die Quellen unter diesem Ordner gegen den Sockel prüfen
- `/regelcheck umsetzen` – nach der Entscheidung des Users die freigegebenen Zeilen einarbeiten

Hintergrund: `PKM-Dirigent/Doku/Erklärung – Ladeketten-Budget (Sockel und Projektanteil) im preserve-compress-resume-Prozess.md`.

## Begriffe

- **Sockel** = Root-Kopie `Obsidian-Vaults/CLAUDE.md` + `CLAUDE.md` im Vault-Root + `memory/MEMORY.md` des Vaults. Vault-Root ist der Ordner, in dem `memory/MEMORY.md` liegt. Budget: ≤ 28 KB.
- **Verhaltensregel** = eine Vorgabe, wie Claude arbeiten, schreiben, prüfen oder mit Personen umgehen soll, und zwar eine, bei der Claude ohne sie etwas falsch macht, ohne es zu merken.
- **Nachschlagewissen** (Systeme, Tabellen, Pfade, Zuständigkeiten, Werkzeug-Fallen) ist keine Verhaltensregel und gehört nicht in diese Prüfung. Im Zweifel als Verhaltensregel führen und in der Tabelle als „Grenzfall“ kennzeichnen.

## Anweisungen für Claude

Maßstab ist „Prüfe gründlich“: Quellen öffnen, nicht aus dem Index schließen. Jede Aussage im Ergebnis trägt **geprüft** (Fundstelle gelesen) oder **vermutet**. Die Sockel-Dateien sind seit Sessionstart im Kontext und werden nicht neu gelesen.

### Schritt 1: Bestand

Sammle alle Verhaltensregeln, je Regel mit Fundstelle (Datei, Zeile), Datum und wenn vorhanden dem User-Zitat:

1. `memory/feedback-*.md` und `memory/user-*.md`, alle Dateien, nicht nur der Index. Dazu jede Unterindex-Datei des Memory (z. B. `werkzeug-fallen`, `systeme-und-fachwissen`): Sind dort Verhaltensregeln hineingerutscht?
2. Jede `CLAUDE.md` im Vault (Abschnitte Regeln, Key Decisions, Arbeitsweise, Stolpersteine) und jede `CLAUDE-Archive.md` (archivierte Regeln).
3. `Doku/` (Regeln, Konzepte) und Briefings für andere Assistenten im Vault-Root.
4. `CC-Session-Logs/` aller Startordner: nur „Decisions Made“ und „Key Learnings“, nie über „## Raw Session Log“ hinaus.
5. Die Global-Regeln in der Root-Kopie.

Massenlesen geht an Subagenten (Sonnet), je Quellgruppe einer, mit dem Begriff „Verhaltensregel“ aus diesem Befehl im Auftrag. Zurück kommt nur die Regelliste. Gleiche Regeln aus mehreren Quellen zu einer Zeile zusammenführen, alle Fundstellen behalten.

### Schritt 2: Abgleich je Regel

- Steht sie im Sockel? Wörtlich, als Zeile im Memory-Index mit erkennbarem Anlass, oder nur als Verweis, hinter dem man sie erst finden muss?
- Steht sie nur im Projektanteil, im Archiv oder nur in einem Log? Dann: Gilt sie nur für dieses Projekt, oder ist sie allgemein und fehlt im Sockel?
- Gibt es sie doppelt (Memory und `CLAUDE.md`, oder zwei Memory-Dateien)? „Eine Sache, ein Zuhause“ gilt auch für Regeln.
- Zeigt der Index-Eintrag auf eine Datei, die es gibt, und sagt die Hook-Zeile dasselbe wie die Datei?

### Schritt 3: Widersprüche

Stelle Regeln gegenüber, die sich ganz oder in Teilen widersprechen. Suchpaare als Einstieg: ohne Rückfrage handeln gegen erst Konzept vorlegen; ansagen statt fragen gegen Freigabe abwarten; kurz antworten gegen Erklärblatt und Stufenliste; im Startordner bleiben gegen Änderungen mit Folgewirkung über mehrere Ordner. Je Paar: beide Wortlaute, beide Daten, welche jünger ist, und ob der Widerspruch echt ist oder sich über den Anwendungsfall auflöst.

### Schritt 4: Aufweichen oder streichen

Nenne Regeln, die
- zu absolut formuliert sind („nie“, „immer“, „jede“), obwohl der User später Ausnahmen gemacht hat,
- überholt sind (Anlass weggefallen, Projekt beendet, Werkzeug abgelöst),
- in den letzten Sessions erkennbar nicht eingehalten wurden,
- einen Weg vorschreiben, den ein aktuelles Modell ohnehin findet (Schrittlisten, Pseudocode, „IMMER/NIE“ in Großbuchstaben, Regeln aus einem Einzelfall mit einem älteren Modell). Frage: „Braucht ein aktuelles Modell diese Regel noch, oder macht es das sowieso?“ Vorschlag: auf Ziel und Maßstab umformulieren oder streichen.

Je Regel: Beleg für die Ausnahme oder den Verstoß mit Datum und ein Formulierungsvorschlag. Ohne Beleg keine Zeile; eine bloße Vermutung kommt als „vermutet“ in eine eigene Liste unter der Tabelle. Beim letzten Punkt ist der Wortlaut selbst der Beleg; das Urteil bleibt „vermutet“, bis eine Session ohne die Regel es bestätigt.

### Schritt 5: Ergebnis

Erst nur drei Tabellen. Nichts ändern.

- **A Fehlt im Sockel:** Regel | Fundstelle | Datum | wo sie heute steht | Vorschlag (Index-Zeile, Vault-`CLAUDE.md` oder bleibt im Projekt) | Bytes | geprüft/vermutet
- **B Widersprüche:** Regel 1 | Regel 2 | echt oder scheinbar | Vorschlag | geprüft/vermutet
- **C Aufweichen oder streichen:** Regel | Beleg | Vorschlag neuer Wortlaut | geprüft/vermutet

Dazu:
- eine Zeile zum Sockel: Bytes jetzt und nach allen Vorschlägen, gegen 28 KB. Reißen die Vorschläge das Budget, nenne, was dafür in einen Unterindex kann.
- was nicht geprüft wurde (Quellen, die fehlten oder zu groß waren).

Das Ergebnis als Notiz ablegen: `Doku/<JJJJ-MM-TT> Regelcheck – Verhaltensregeln gegen den Sockel.md` im geprüften Vault, mit Frontmatter und einer Spalte „Entscheidung User“ in jeder Tabelle. Im Chat nur die Zahl der Zeilen je Tabelle, die fünf wichtigsten Funde und der Pfad.

### Modus `umsetzen`

Nur nach ausdrücklicher Entscheidung des Users je Zeile (Spalte „Entscheidung User“ oder Ansage im Chat).

1. Sicherung der Sockel-Dateien und jeder weiteren betroffenen Datei.
2. Je freigegebener Zeile: Regel an ihr Zuhause schreiben (Memory-Datei mit Index-Zeile oder `CLAUDE.md`), Doppel entfernen, bei Widersprüchen die ältere Fassung wörtlich ins Archiv.
3. Root-Kopie nie direkt ändern, nur die Quelle `PKM-Dirigent/Cross-Vault/CLAUDE-Global.md`.
4. Sockel neu messen, Steuerzeichen prüfen, eine Zeile 🟡 in die Änderungshistorie des Vaults.

## Technical Constraints

- Master dieser Datei: `PKM-Dirigent/_claude/commands/regelcheck.md`. Kopien in `_claude/commands/` der Vaults und gerätelokal in `~/.claude/commands/`; nach Änderungen per `cp` nachziehen und per MD5 prüfen.
- Der Lauf liest viele Dateien: frische Session, Start im Vault-Root, vorher kein anderes großes Thema im Kontext.
- Nach jeder neuen Modellreihe und sonst alle paar Monate laufen lassen, damit Regeln, die nur für ältere Modelle nötig waren, verschwinden (seit 2026-11-29, `PKM-Dirigent/Doku/2026-11-29 Bewertung – Video Ein Agent mit Kontext statt zehn Agenten.md`).
- Schritt 4 ist der unsicherste. „Nicht eingehalten“ lässt sich nur an Logs belegen, die den Verstoß festgehalten haben; die Tabelle C fällt deshalb eher zu kurz aus.
