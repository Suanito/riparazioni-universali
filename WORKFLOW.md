# Come si pubblica il sito

## Struttura

| Percorso | A cosa serve |
|---|---|
| `sito/` | Il sito pubblicato: `index.html` e `assets/`. È l'unica cartella che finisce online. |
| `.github/workflows/deploy.yml` | Il workflow di GitHub Actions che pubblica il sito. |
| `.gitignore` | Esclude dal repository pubblico i documenti interni e i file di lavoro. |
| `README.md`, `WORKFLOW.md` | Presentazione e istruzioni del repository. |

## Pubblicazione automatica

1. Si modifica il sito dentro `sito/` e si salva con un **commit** sul ramo `main`.
2. Il **push** su GitHub avvia GitHub Actions (`Deploy sito`), se cambia qualcosa in `sito/` o nel workflow.
3. Il workflow prepara l'artefatto con il contenuto di `sito/` e lo pubblica su GitHub Pages.
4. Su GitHub: **Settings → Pages → Source: GitHub Actions** (già impostato).

Si può avviare a mano da **Actions → Deploy sito → Run workflow**.

## Regole

- Il sito online è solo ciò che sta in `sito/`: niente documenti interni.
- Le immagini del marchio in `sito/assets/` sono copie dei file originali.
- Dopo ogni pubblicazione, controllare l'esito del workflow e la pagina online.

## Problemi comuni

- **Push rifiutato con errore HTTP 400** (con Git 2.39 e file grandi): impostare una volta nella cartella del progetto `git config http.postBuffer 20971520`, poi riprovare.
