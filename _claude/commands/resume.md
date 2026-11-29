---
description: Start session by loading context from CLAUDE.md + recent session logs
model: opus
allowed-tools: Read, Glob, Bash
---

# /resume - Mit vollem Kontext weiterarbeiten

**Ziel:** Nach dem Lauf weiß Claude, wo das Projekt steht, was zuletzt passiert ist und was als Nächstes ansteht. Dafür gehen möglichst wenige Tokens drauf.

**Aufruf:** `/resume [N] [Thema]`. N ist die Zahl der letzten Sessions (Standard 3, höchstens 50). Ein Thema sucht zusätzlich nach älteren Sessions zu diesem Begriff.

## Maßstäbe

- **CLAUDE.md nicht neu lesen.** Die Ladekette bis zum Startordner ist seit Sessionstart im Kontext. Nur wenn dort keine `CLAUDE.md` ist, eine suchen.
- **Logs** liegen in `CC-Session-Logs/` im Projekt-Root (unterster Ordner mit `CLAUDE.md` oberhalb von pwd, sonst pwd). Bei einer Cross-Vault-Session liegen sie unter `PKM-Dirigent/Cross-Vault/`.
- **Chronologisch sortieren**, und zwar nach dem Datum aus dem Dateinamen `DD-MM-YYYY-HH_MM-thema.md`. Nach Dateinamen sortiert kommen Monats- und Jahreswechsel durcheinander.
- **Nur Zusammenfassungen lesen**, also alles vor `## Raw Session Log`, nie den Rohlog.
- **Verweis-Stubs** (eine Zeile „Siehe …“) zählen als Eintrag. Das Original nur dann öffnen, wenn es die neueste Session ist.
- **Unterprojekte** nur nennen: die 5 neuesten Log-Dateinamen aus `CC-Session-Logs/` in Unterordnern, als `Unterprojekt: Datum – Thema`, ungelesen.
- **Ab N > 5 oder mit Thema** das Lesen an `log-zusammenfasser` (Sonnet) geben und nur sein Ergebnis übernehmen. Darunter selbst lesen.
- Je Session herausziehen: Datum, Thema, Keywords, Projekte, Ergebnis, Entscheidungen, Offenes. **Widersprüche** zwischen Logs und CLAUDE.md benennen. Im Zweifel gilt der jüngere Stand, CLAUDE.md geht vor einem Log.

## Ausgabe

Ein Block im Chat mit den Abschnitten:

- **RESUMING:** Projekt, Phase, Kontext, wichtige Dateien, Blocker
- **NEUESTE SESSION:** Keywords, Projekte, Ergebnis, Key Points
- **FRÜHERE SESSIONS:** je eine Zeile
- **VERWANDTE SESSIONS:** nur bei Themensuche, mit Grund für den Treffer
- **READY TO:** offene Schritte aus CLAUDE.md und den Logs, nach Projekt getrennt

Gibt es keine Logs, nur den CLAUDE.md-Teil zeigen und auf `/preserve` und `/compress` hinweisen. Gibt es keine CLAUDE.md, fragen, ob eine angelegt werden soll.

## Technical Constraints

- Master dieser Datei: `PKM-Dirigent/_claude/commands/resume.md`. Identische Kopien liegen in den **5 aktiven Vaults** (`_claude/commands/`), in `PKM-Dirigent/Cross-Vault/_claude/commands/` und gerätelokal in `~/.claude/commands/`. Nach jeder Änderung alle Kopien per `cp` nachziehen und per MD5 prüfen.
- **Keine Dollar-Platzhalter im Text** (Dollarzeichen plus Ziffer oder plus ARGUMENTS): Claude Code setzt dort beim Aufruf die Argumente ein. Bis 2026-11-29 hat das die awk-Sortierzeile bei `/resume 10` zerstört.
- `/resume` sieht nur die Logs des Startordners und die Dateinamen aus Unterprojekten. Wer an einem Projekt mit eigener CLAUDE.md arbeitet, startet dort. Konzept: `PKM-Dirigent/Doku/CLAUDE.md-Konzept – Aufbau und Pflege.md`.
- Fassung 2026-11-29: Ziel und Maßstab statt Schritt-für-Schritt-Pseudocode, nach `PKM-Dirigent/Doku/2026-11-29 Bewertung – Video Ein Agent mit Kontext statt zehn Agenten.md`.
