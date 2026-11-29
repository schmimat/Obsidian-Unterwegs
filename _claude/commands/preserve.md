---
context: conversation
description: Preserve session learnings to CLAUDE.md (any project)
model: opus
allowed-tools: Read, Edit, Write, Glob, Bash, AskUserQuestion
---

# /preserve - Session-Wissen in die richtige CLAUDE.md

**Ziel:** Die zuständige `CLAUDE.md` zeigt nach dem Lauf den **aktuellen Stand** des Projekts: Regeln, Einzeiler-Entscheidungen, offene Punkte, Verweise. Sie ist kein Tagebuch, denn jedes Byte lädt in jede künftige Session und jeden Subagenten darunter. Konzept: `PKM-Dirigent/Doku/CLAUDE.md-Konzept – Aufbau und Pflege.md`.

## Maßstäbe

- **Richtiges Ziel statt Startordner.** Von den Dateien, die diese Session angelegt oder geändert hat, nach oben bis zur ersten `CLAUDE.md` gehen; das ist das Ziel. Projekte ohne eigene `CLAUDE.md` (reine Doku-Ordner mit `README.md`) bekommen in der übergeordneten nur einen Statusblock von höchstens 5 Zeilen, Details gehen ins `README.md` oder eine Notiz. Mehrere fremde Themen → jedes Ziel einzeln. Dem User vorher sagen, welche Datei(en) und warum.
- **Vorher fragen, was bewahrt werden soll:** ein AskUserQuestion-Aufruf, multiSelect, Optionen „Status & Entscheidungen“, „Dateien & Struktur“, „Muster & Erkenntnisse“, „Blocker & nächste Schritte“.
- **Nur lesen, was nicht im Kontext ist.** Das Ziel lesen (Edit braucht es). Die `CLAUDE.md`-Kette bis zum Startordner ist seit Sessionstart geladen; Eltern nur lesen, wenn das Ziel außerhalb dieser Kette liegt.
- **Ersetzen statt anhängen.** Bestehende Einträge an Ort und Stelle ändern, Falsches korrigieren statt „Korrektur“-Absätze, Erledigtes ins Archiv.
- **Eine Sache, ein Zuhause; jede Information einmal, auf der untersten Ebene.** ToDos nur im Projekt (`CLAUDE.md`/OPL), Fakten in der Fachnotiz, Regeln in `CLAUDE.md` *oder* Memory, globale Regeln nur in `CLAUDE-Global.md`. Höhere Ebenen, Übersichten, Logs und Memory verweisen nur (Tabelle: Konzept §5).
- **Ein Eintrag, eine Zeile:** `**Entscheidung** — Grund (Datum)`. Was mehr braucht, gehört in eine Notiz mit Link.
- **Nur absolute Daten** (`2026-11-29`), keine „Zuletzt aktualisiert“-Ketten. Wartungshinweise, die Claude nicht lesen muss, als HTML-Kommentar (wird vor dem Laden entfernt).
- **Aufnehmen:** Statuswechsel, Entscheidung + Grund, neue Dateien (kurz), sicherheitsrelevante Fakten, wiederverwendbare Stolpersteine (eine Zeile + Verweis), klare nächste Schritte. **Weglassen:** Erklärungen, Implementierungsdetails, Erzählung, Erledigtes, alles, was schon eine Ebene höher oder tiefer steht.

## Verknüpfte Übersichten mitziehen

Nennt das Ziel oder ein Elternteil eine Übersicht mit der Regel „bei /preserve mitziehen“ (z. B. Work `Workload – ToDo-Übersicht.md`): die Zeile(n) der Themen, deren Status, Warten-auf oder nächster Meilenstein sich geändert hat, per Grep finden und an Ort und Stelle ersetzen (Stand vom = heute, Status ≤ 1 Satz). Die Übersicht enthält **keine ToDos**. Neue Zeile nur für neue Projekte, abgeschlossene entfernen, abgelaufene Termine und beantwortete „Zu klären“ streichen. Den genannten Generator (z. B. HTML) laufen lassen und die Änderung dort protokollieren, wo der Vault autonome Änderungen protokolliert. Ohne solche Regel entfällt der Abschnitt.

## Größe und Archiv

Bytes zählen, nicht Zeilen. Maßgeblich ist das **Kettenbudget** aus `CLAUDE-Global.md`: Sockel (Root-Kopie + Vault-Root-`CLAUDE.md` + die nächstgelegene `memory/MEMORY.md`; bei `PKM-Dirigent/Cross-Vault/` ersetzt dessen `CLAUDE.md` die Vault-Root-Datei) ≤ 28 KB, Projektanteil (jede `CLAUDE.md` darunter bis zum Ziel) ≤ 17 KB; 12 KB je Datei sind Richtwert. Messen vom Zielordner aus:

```bash
d="$PWD"; b=0; pr=0; m=0; while :; do c=0; [ -f "$d/CLAUDE.md" ] && c=$(wc -c <"$d/CLAUDE.md"); [ $m = 0 ] && [ -f "$d/memory/MEMORY.md" ] && { b=$((b+$(wc -c <"$d/memory/MEMORY.md"))); m=1; }; n=$(basename "$d"); p=$(dirname "$d"); case "$n/$(basename "$p")" in Obsidian-Vaults/*|Cross-Vault/PKM-Dirigent|*/Obsidian-Vaults) b=$((b+c));; *) pr=$((pr+c));; esac; [ "$n" = Obsidian-Vaults ] && break; [ "$n/$(basename "$p")" = Cross-Vault/PKM-Dirigent ] && p=$(dirname "$p"); [ "$p" = "$d" ] && break; d="$p"; done; awk -v b=$b -v p=$pr 'BEGIN{printf "Chain: base %.1f of 28 KB · project %.1f of 17 KB (sum %.1f of 45 KB)\n", b/1024, p/1024, (b+p)/1024}'
```

- Archiviert wird in dem Teil, der sein Budget reißt, und dort in der größten Datei. Ein Sockel-Überlauf wird nie durch Kürzen der Projektdatei ausgeglichen; im Sockel Nachschlagewissen aus `MEMORY.md` in Unterindizes, offene Punkte im Vault-Root nur als Einzeiler-Verweis.
- **Ohne Rückfrage archivierbar:** erledigte nächste Schritte, `(ARCHIVABLE)`-Abschnitte, `## Session Notes` älter als 7 Tage, Aktualisierungsketten. Alles andere nur nach Rückfrage. Nie archivieren: `(PROTECTED)` und Kernabschnitte (Zweck des Projekts, Pfade/Struktur, Verweise, die Key-Decision-Einzeiler selbst, Konventionen/Stolpersteine, Sicherheitsregeln).
- **Archivieren heißt wörtlich verschieben** nach `CLAUDE-Archive.md` im selben Ordner wie das Ziel: neuen Block `## Archived: YYYY-MM-DD (Grund)` anhängen, ältere Blöcke nie ändern; fehlt die Datei, mit Überschrift `# CLAUDE.md Archive` anlegen.

## Ausgabe

Kurzer Bericht je Ziel: Pfad, was bewahrt/geändert wurde, was ersetzt oder archiviert wurde, ggf. `Overview synced: <Datei>, Zeilen: …`, Größe der Datei in KB und die `Chain:`-Zeile.

**Keine `CLAUDE.md` in der Kette:** die gewählten Abschnitte als strukturierte Zusammenfassung im Chat ausgeben (Titel, Projekt, Datum, Abschnitte, 2–3 Sätze „Quick Resume Context“). Eine `CLAUDE.md` nur vorschlagen, wenn der Ordner einen eigenen Arbeitsrhythmus hat (Code, Infrastruktur, eigene Sicherheitsregeln); reine Doku-Ordner bekommen `README.md` + Statusblock in der übergeordneten.

## Technical Constraints

- `AskUserQuestion`: max. **4 Optionen** pro Frage, max. **4 Fragen** pro Aufruf; mehr führt zu einem stillen Fehler.
- **Keine Dollar-Platzhalter im Text** (Dollarzeichen plus Ziffer oder plus ARGUMENTS): Claude Code setzt dort beim Aufruf die Argumente ein.
- Master dieser Datei: `PKM-Dirigent/_claude/commands/preserve.md`. Identische Kopien in den **5 aktiven Vaults** (`_claude/commands/`), in `PKM-Dirigent/Cross-Vault/_claude/commands/` und gerätelokal in `~/.claude/commands/`. Nach Änderungen alle Kopien per `cp` nachziehen und per MD5 prüfen.
- `/compact` ist ein eingebautes Kommando; `compact.md` existiert bewusst nicht.
- Fassung 2026-11-29: Ziel und Maßstab statt Schrittfolge, nach `PKM-Dirigent/Doku/2026-11-29 Bewertung – Video Ein Agent mit Kontext statt zehn Agenten.md`.
