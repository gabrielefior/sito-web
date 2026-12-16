# Istruzioni per agenti AI — sito-web (gabrielefiorani.it)

Questo repository è lavorato da più AI e dispositivi (Grok Build / Grok Bot, Cursor, ChatGPT, Claude, Codex, iPhone).
Il Mac di Gabriele lo sincronizza con GitHub (`gabrielefior`) ogni 2 ore **in entrambe le direzioni**.
Lo stato condiviso del progetto è in **`STATUS.md`**: è la memoria comune tra le AI.

## All'inizio di ogni sessione
1. Se lavori su una copia locale: `git pull --rebase` per avere l'ultima versione.
2. Leggi `STATUS.md` (stato attuale, prossimi passi, decisioni, registro) prima di toccare qualsiasi file.

## Alla fine di ogni sessione di lavoro
1. Aggiorna `STATUS.md`, in italiano:
   - **In breve** (una riga, usata nell'indice dei progetti) e **Ultimo aggiornamento** (data);
   - **Stato attuale**, **Prossimi passi**, **Decisioni e note importanti**: sostituisci il testo superato, non accodare all'infinito;
   - aggiungi in cima al **Registro** una riga `- AAAA-MM-GG — <quale AI / chi>: <cosa è stato fatto>`.
2. Fai commit con un messaggio chiaro e `git push`.

## Regole
- Niente force-push e niente riscrittura della storia (rebase di commit già pubblicati, reset --hard sul remoto).
- Non committare segreti (`.env`, password, token, chiavi) né file oltre 100 MB: mettili in `.gitignore` e annotalo in `STATUS.md`.
- Registro: tieni al massimo ~30 righe; condensa le più vecchie in una riga riassuntiva.
- Indice di tutti i progetti: repo `gabrielefior/progetti-indice`.
