`scripts/doc-lint.sh` segnala le espressioni vietate nei file Markdown e verifica la struttura di `CHANGELOG.md`.

## Sintassi

```bash
scripts/doc-lint.sh [percorso ...]
```

`percorso`: file o directory da analizzare; default `.`. Esclusi `.git/` e `node_modules/`.

## Configurazione

| Parametro | Tipo | Default | Valori ammessi | Effetto |
|---|---|---|---|---|
| `DOC_LINT_PATTERNS` | variabile d'ambiente, percorso | `doc-lint-patterns.txt` nella directory dello script | file leggibile | File delle espressioni vietate |

Formato del file pattern: espressioni regolari estese (GNU `grep -E`), una per riga, confronto senza distinzione di maiuscole; righe vuote e righe che iniziano con `#` ignorate. Lo script imposta `LC_ALL=C.UTF-8`.

## Controlli

| File | Controllo |
|---|---|
| `*.md` diversi da `CHANGELOG.md` | Righe che contengono un'espressione del file pattern. Esclusi blocchi di codice delimitati da tre backtick o tre tilde, codice inline, righe con `<!-- doc-lint: ignore -->` |
| `CHANGELOG.md` | Presenza di `## [Unreleased]`; intestazioni `## [<versione>] - AAAA-MM-GG`, con eventuale ` [YANKED]`; categorie `###` limitate a `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`, `Security` |

Formato delle segnalazioni: `<file>:<riga>:<testo della riga>` per i Markdown, `<file>:<riga>: <descrizione>` per `CHANGELOG.md`.

## Codici di uscita

| Codice | Significato |
|---|---|
| `0` | Nessuna segnalazione |
| `1` | Segnalazioni presenti |
| `2` | File pattern non leggibile |

## Esempi

```bash
scripts/doc-lint.sh
scripts/doc-lint.sh ../tuatara-fedlex-ch.wiki
DOC_LINT_PATTERNS=/percorso/pattern.txt scripts/doc-lint.sh docs/
```

## Limiti

- Il contenuto tra parentesi quadre nelle intestazioni di versione non è validato: `## [1.0] - 2026-01-01` è accettato.
- Il wiki non è coperto da controlli automatici sulla repository: il controllo si esegue sul clone locale del wiki.
