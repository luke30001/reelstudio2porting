# ReelStudio2Porting — porting Codex sigillato

Porting completo e completamente isolato di **ReelStudio2** (`1.9.32`) dedicato a **Codex**, pensato per convivere sullo stesso Mac con `reelstudio2` (che resta su Claude) senza conflitti.

Tutto il contenuto (motore, plugin Codex, server MCP zero-sandbox, stili custom, istruzioni estratte, chiavi, script Instagram/presenter, documentazione) sta in `payload/`, cifrato con AES-256 e una chiave che **non** è nel repository.

## Separazione ambienti

| Istanza | Provider AI | Comando | Program home | Data dir | Workspace |
|---|---|---|---|---|---|
| `reelstudio2` | Claude | `reelstudio2` | `~/Library/Application Support/ReelStudio2 Program` | `~/Library/Application Support/ReelStudio2` | `~/ReelStudio2` |
| `reelstudio2porting` | **Codex** | `reelstudio2porting` | `~/Library/Application Support/ReelStudio2Porting Program` | `~/Library/Application Support/ReelStudio2Porting` | `~/ReelStudio2Porting` |

## Sbloccare e installare

Serve la chiave (stessa di `reelstudio2` in `~/.reelstudio2.key`, oppure `~/.reelstudio2porting.key` / `REELSTUDIO2PORTING_KEY`). Poi:

```sh
git clone https://github.com/luke30001/reelstudio2porting.git
cd reelstudio2porting
sh decrypt.sh
sh scripts/install-codex.sh
reelstudio2porting status
```

`scripts/install-codex.sh` installa:
- il programma autonomo in `~/Library/Application Support/ReelStudio2Porting Program`
- il comando `~/.local/bin/reelstudio2porting`
- il plugin nativo Codex `reelstudio2porting@reelstudio2porting` + server MCP zero-sandbox (`11` tool `reelstudio2porting_*`)
- la skill Codex in `~/.codex/skills/reelstudio2porting` e `~/.agents/skills/reelstudio2porting`
- le regole fuori sandbox `~/.codex/rules/reelstudio2porting.rules`
- la conferma account e lo switch provider su **Codex** solo in `ReelStudio2Porting`

## Aggiornare e richiudere

```sh
git pull
sh decrypt.sh
sh scripts/install-codex.sh
```

## Aggiornamenti automatici (mai più il feed del fornitore)

Il feed del fornitore, dalla 1.9.34, distribuisce le build ReelFactory, che
pretendono l'abbonamento attivo. Qui non si usa più: `install.json` punta a un
feed nostro, sul repo pubblico, che resta sul motore `1.9.32` standalone
(nessun account).

Pubblicare una versione è un comando:

```sh
sh scripts/publish-porting-release.sh 1.9.33
```

Crea la release `porting-v<versione>` con il pacchetto cifrato del motore (circa 230 MB)
e riscrive `program-feed.txt` nella release fissa `porting-feed`, che il motore
legge. Il confronto guarda solo i primi tre numeri: ogni pubblicazione deve
alzare il terzo (lo script lo impone). Lo SHA-256 e la dimensione finiscono nel
feed e vengono verificati a ogni installazione; l'ancora Node resta
`nodejs.org`.

Il feed è
`https://github.com/luke30001/reelstudio2/releases/download/porting-feed/program-feed.txt`
e la release `porting-feed` non va cancellata.

Repo e release sono pubblici ma il **codice viaggia cifrato**: il `.tar.gz.enc`
si apre solo con la chiave condivisa (`~/.reelstudio2.key`), che il motore usa
da solo dopo il download. Lo SHA-256 nel feed è quello del file cifrato.

Dopo modifiche locali:

```sh
sh encrypt.sh
git add README.md decrypt.sh encrypt.sh .gitignore payload.index payload/
git commit -m "Aggiorna payload"
git push
```

Dettagli completi in `docs/CODEX.md` e `docs/README.md` (dopo `decrypt.sh`).
