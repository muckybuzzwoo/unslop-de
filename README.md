# unslop-de

Ein Skill für Claude, der deutsche Texte von typischen KI-Mustern befreit. Er passt den Text an die Textart an: Sachtext, Kundenkommunikation, Werbetext, Meinungstext oder Bewerbung. Ist der Text nicht deutsch, überarbeitet er ihn in dessen eigener Sprache und übersetzt nur auf Wunsch.

*A Claude skill that removes typical AI writing patterns from German texts. A text in another language is revised in that language, never translated unasked.*

## Was er macht

- Er streicht Floskeln wie „ganzheitlich“, „echter Mehrwert“ oder „nicht nur …, sondern auch“.
- Er löst Nominalstil und Passiv auf und nennt den Handelnden: „wir prüfen“ statt „die Prüfung erfolgt“.
- Er hält Du oder Sie aus dem Ausgangstext konsequent durch und ändert die Genderform nicht.
- Er schreibt schlechte Nachrichten klar: eine Entschuldigung, dann was passiert ist, was wir tun, bis wann.
- Er liefert die neue Fassung und eine Liste: was er geändert hat und was bewusst nicht.

Was er nie anfasst: Fakten, Zahlen, Namen, Zitate, Code, Pfade und URLs. Er erfindet keine Belege. Fehlt ein Beleg, steht das in der Liste, nicht im Text.

## Installation

### Claude Code

Den Ordner `skill/unslop-de` nach `~/.claude/skills/unslop-de` kopieren.

```bash
git clone https://github.com/muckybuzzwoo/unslop-de.git
cp -r unslop-de/skill/unslop-de ~/.claude/skills/
```

Unter Windows (PowerShell 7):

```powershell
git clone https://github.com/muckybuzzwoo/unslop-de.git
Copy-Item .\unslop-de\skill\unslop-de "$env:USERPROFILE\.claude\skills\" -Recurse -Force
```

Optional: Soll der Skill nur per `/unslop-de` starten und nie von selbst, in `~/.claude/settings.json` ergänzen:

```json
"skillOverrides": { "unslop-de": "user-invocable-only" }
```

### claude.ai

Die fertige `.skill`-Datei aus dem [neuesten Release](https://github.com/muckybuzzwoo/unslop-de/releases/latest) herunterladen und in claude.ai unter Einstellungen → Plugins hochladen.

Eine `.skill`-Datei ist ein ZIP mit genau einem Ordner `unslop-de/` darin, `SKILL.md` direkt in diesem Ordner, kein Plugin-Manifest. Selbst bauen unter Windows (PowerShell 7):

```powershell
Add-Type -AssemblyName System.IO.Compression.FileSystem
[System.IO.Compression.ZipFile]::CreateFromDirectory("$PWD\skill\unslop-de", "$PWD\unslop-de.skill", 'Optimal', $true)
```

`CreateFromDirectory` statt `Compress-Archive`: PowerShell schreibt sonst Pfade mit Rückwärts-Schrägstrich, die der Upload ablehnt.

## Aufruf

```text
/unslop-de Sehr geehrte Frau ...          Text direkt mitgeben
/unslop-de docs/angebot.md                Datei überarbeiten (schreibt erst nach OK)
/unslop-de nur prüfen: docs/angebot.md    nur Fundstellen, keine Neufassung
/unslop-de                                letzte Antwort von Claude überarbeiten
```

Im Chat auf claude.ai reicht ein Satz wie „Mach den Text mit unslop-de sauber“.

## Aufbau

| Pfad | Inhalt |
|---|---|
| `skill/unslop-de/SKILL.md` | Regeln, Register, Schutzregeln, Selbstcheck |
| `skill/unslop-de/references/muster.md` | vollständiger Musterkatalog |
| `skill/unslop-de/references/register-bewerbung.md` | Zusatzregeln für Bewerbungen |
| `tests/input/` | vier Slop-Texte zum Testen |
| `tests/expected.md` | was der Skill bei jedem Text leisten muss |
| `tests/results-*.md` | Ergebnisse der Blind-Testläufe, neuester zuletzt |
| `docs/unslop-de-praesentation.html` | kurze interaktive Präsentation zum Skill |

## Grundlage

- [Wikipedia: Anzeichen für KI-generierte Inhalte](https://de.wikipedia.org/wiki/Wikipedia:Anzeichen_f%C3%BCr_KI-generierte_Inhalte)
- [Wikipedia: Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)
- Ideen zu Register, Austauschbarkeitstest und Selbstaudit aus [cursor/plugins](https://github.com/cursor/plugins), `pstack/skills/unslop` (MIT). Die Formulierungen sind eigenständig auf Deutsch geschrieben.

Kein einzelnes Merkmal beweist, dass ein Text von einer KI stammt. Erst die Häufung fällt auf.

## Lizenz

MIT, siehe [LICENSE](LICENSE).
