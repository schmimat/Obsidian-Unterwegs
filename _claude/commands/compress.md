---
context: conversation
description: Smart Conversation Compression with Session Logging
model: opus
allowed-tools: Read, Write, Bash, AskUserQuestion
---

# /compress - Session als durchsuchbares Log sichern

**Ziel:** Vor `/compact` liegt die Session als Log im richtigen `CC-Session-Logs/`: eine knappe Zusammenfassung, die `/resume` schnell lesen kann, und darunter der wörtliche Rohlog. Ablauf: `/preserve` (optional) → `/compress` → `/compact` (immer zuletzt).

## Maßstäbe

- **Eine Rückfrage, ein Aufruf.** AskUserQuestion mit drei Fragen auf einmal:
  1. „Was soll ins Log?“ (multiSelect): „Erkenntnisse & Lösungen“, „Entscheidungen“, „Dateien, Config & Setup“, „Offenes, Fehler & Workarounds“.
  2. Themenname: Claude schlägt 3–5 Wörter vor (klein, mit Bindestrichen, z. B. `api-auth-refactor`); Optionen „Übernehmen: ‹Vorschlag›“ und „Anderer Name“. Freitext wird auf klein + Bindestriche normalisiert.
  3. Eigene Notiz: Optionen „Keine“ und „Notiz hinzufügen“. Freitext wird wörtlich übernommen.
- **Ziel wie bei /preserve, nicht der Startordner.** Von den geänderten Dateien nach oben bis zur ersten `CLAUDE.md` = Projekt-Root (Projekte ohne eigene `CLAUDE.md` gehören zum Ordner der übergeordneten). Ohne geänderte Dateien von pwd aus. Lief `/preserve` in dieser Session, dieselben Ziele. Mehrere fremde Themen → ein Log im Projekt mit den meisten Änderungen, in jedem anderen `CC-Session-Logs/` ein Verweis-Stub gleichen Namens mit nur einer Zeile `Siehe <Pfad zum Log> — <was dieses Projekt betraf>`. Ordner bei Bedarf anlegen. Pfade in der Bestätigung nennen.
- **Dateiname** `DD-MM-YYYY-HH_MM-thema.md` (`/resume` sortiert nach diesem Datum).
- **Zusammenfassung ≤ 3 KB.** Nur sie liest `/resume`. Gewählte Abschnitte aufnehmen, immer dabei sind Quick Reference, Quick Resume Context und Raw Session Log. Exakte Werte (Pfade, IDs, Konfiguration) nicht umschreiben. Keywords höchstens ~25 auf einer Zeile: Projekte, Fachbegriffe, Werkzeuge, Ticket-/Issue-Nummern, Personen nur bei Entscheidungsbezug.
- **Log = Verlauf, CLAUDE.md = aktueller Stand.** Nichts aus dem Log in die `CLAUDE.md` wiederholen; das ist Sache von `/preserve`.
- **Geheimnisse maskieren, Pflicht.** Logs werden gesynct (Obsidian Sync, Git). Passwörter, API-Keys, Tokens, private Schlüssel, PINs, PSKs in allen Abschnitten durch `‹geheim: was es war›` ersetzen; Hostnamen, IPs, IDs, Ticketnummern bleiben. Tauchte ein Geheimnis im Chat auf, unter Offenes „Geheimnis X im Chat offengelegt — rotieren“.
- **Rohlog nur per Skript, nie selbst abtippen** (teurer Output, nicht wörtlich). Erst das Log mit dem Platzhalter `{RAWLOG}` unter `## Raw Session Log` schreiben, dann:

  ```bash
  python -I "{Obsidian-Vaults}/PKM-Dirigent/Werkzeuge/session-rawlog/rawlog.py" "{project_root}/CC-Session-Logs/{dateiname}"
  ```

  `{Obsidian-Vaults}` = der Ordner über dem Vault-Root. Das Skript liest die JSONL dieser Session (`CLAUDE_CODE_SESSION_ID`) ab dem letzten `/compress`, übernimmt User-Nachrichten und Antworttexte wörtlich (Tool-Aufrufe als eine Zeile, ohne Ergebnisse und Thinking), maskiert bekannte Muster und ersetzt alles unter der Überschrift. Jede `PRÜFEN`-Zeile der Ausgabe ansehen und echte Geheimnisse von Hand maskieren. Fehlt das Skript oder scheitert es: `{RAWLOG}` durch `_Raw Log fehlt: <Grund>_` ersetzen. Verweis-Stubs bekommen keinen Rohlog.

## Log-Vorlage

Die Überschriften bleiben englisch, `/resume` und `log-zusammenfasser` erwarten sie.

```markdown
# Session Log: DD-MM-YYYY HH:MM - {Topic Name}

## Quick Reference (for AI scanning)
**Confidence keywords:** {keywords}
**Projects:** {Projekte}
**Outcome:** {Ergebnis in einem Satz}

## Key Learnings & Solutions
## Decisions Made
## Files Modified & Config
## Pending Tasks & Errors
## Key Exchanges
## Custom Notes

---

## Quick Resume Context
{2–3 Sätze zum Weiterarbeiten}

---

## Raw Session Log

{RAWLOG}
```

## Ausgabe

Kurze Bestätigung: Pfad(e) des Logs und der Stubs, Projekt, Thema, gewählte Abschnitte, Keywords, Ergebnis von `rawlog.py` (inkl. bearbeiteter `PRÜFEN`-Zeilen). Schluss: „Nächster Schritt: `/compact` (immer zuletzt).“

## Technical Constraints

- `AskUserQuestion`: max. **4 Optionen** pro Frage, max. **4 Fragen** pro Aufruf; mehr führt zu einem stillen Fehler. Die Option „Other“ für Freitext fügt das Tool selbst hinzu.
- **Keine Dollar-Platzhalter im Text** (Dollarzeichen plus Ziffer oder plus ARGUMENTS): Claude Code setzt dort beim Aufruf die Argumente ein.
- Master dieser Datei: `PKM-Dirigent/_claude/commands/compress.md`. Identische Kopien in den **5 aktiven Vaults** (`_claude/commands/`), in `PKM-Dirigent/Cross-Vault/_claude/commands/` und gerätelokal in `~/.claude/commands/`. Nach Änderungen alle Kopien per `cp` nachziehen und per MD5 prüfen.
- Themenwechsel in einer Session: Thema A mit `/preserve` → `/compress` → `/compact` abschließen, dann Thema B. Für ein Projekt mit eigener `CLAUDE.md` besser eine neue Session in dessen Ordner starten. Konzept: `PKM-Dirigent/Doku/CLAUDE.md-Konzept – Aufbau und Pflege.md`.
- `/compact` ist ein eingebautes Kommando; `compact.md` existiert bewusst nicht.
- Fassung 2026-11-29: Ziel und Maßstab statt Schrittfolge, nach `PKM-Dirigent/Doku/2026-11-29 Bewertung – Video Ein Agent mit Kontext statt zehn Agenten.md`.
