Repository del software Tuatara fedlex-ch.

Dati insufficienti: scopo funzionale del software, in attesa delle specifiche di progetto (issue #3).

## Componenti

| Componente | Percorso | Pagina |
|---|---|---|
| doc-lint | `scripts/doc-lint.sh`, `scripts/doc-lint-patterns.txt` | [doc-lint](doc-lint) |

## Requisiti

- `git`
- `bash`, GNU `grep`, `awk`, `find`, `mktemp`
- locale `C.UTF-8` disponibile nel sistema

## Avvio rapido

1. Clonare la repository:
   ```bash
   git clone https://github.com/iride-ch-SA/tuatara-fedlex-ch.git
   cd tuatara-fedlex-ch
   ```
2. Eseguire il controllo della documentazione:
   ```bash
   scripts/doc-lint.sh
   ```
   Risultato atteso: nessun output, codice di uscita `0`.

## Variazioni

[CHANGELOG.md](https://github.com/iride-ch-SA/tuatara-fedlex-ch/blob/main/CHANGELOG.md)
