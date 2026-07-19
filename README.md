# LatexVisualizer

Visualizzatore semplice per espressioni LaTeX.


Questa piccola pagina HTML permette di inserire espressioni LaTeX in una casella di testo e visualizzarne il risultato usando KaTeX.

## Caratteristiche

- Input LaTeX in una textarea.
- Rendering con KaTeX (CDN).
- Anteprima in tempo reale (debounce 500ms).
- Shortcut: `Ctrl+Enter` per renderizzare manualmente.
- Pulsante per pulire l'input.
- Alcuni esempi cliccabili inclusi (formula quadratica, integrale, sommatoria, matrice, limite, etc.).

## File principali

- `index.html` — pagina principale dell'app (aprire nel browser).

## Come usare

Metodo semplice (apri nel browser):

1. Apri il file `index.html` nel tuo browser (doppio click o `Apri con > Browser`).
2. Inserisci o incolla una formula LaTeX nella casella.
3. Il rendering avverrà automaticamente o premi `Ctrl+Enter`.

Servire con un server locale (consigliato per evitare limitazioni dei browser):

- Con Python 3 (nella cartella del progetto):

```bash
python -m http.server 8000
```
Poi apri `http://localhost:8000/index.html`.

- Con PowerShell (equivalente):

```powershell
# windows powershell
python -m http.server 8000
```

## Dipendenze

La pagina usa KaTeX tramite CDN, quindi non sono richieste installazioni locali per l'uso base.

CDN utilizzato nella pagina:

```html
<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/katex@0.16.9/dist/katex.min.css">
<script src="https://cdn.jsdelivr.net/npm/katex@0.16.9/dist/katex.min.js"></script>
```

## Suggerimenti e note

- Se servono compatibilità o comandi LaTeX molto avanzati, considera l'uso di MathJax (più completo ma più pesante).
- Per esportare in PDF, possiamo aggiungere la funzione di stampa o integrare librerie come `html2pdf.js` o generazione lato server.

## Contribuire

Se vuoi miglioramenti (esportazione PDF, salvataggio locale, supporto MathJax, tema scuro, ecc.), apri un'issue o proponi una pull request.

## Licenza

Questo progetto è rilasciato sotto la licenza MIT. Vedi il file `LICENSE` per il testo completo.

## TODO suggeriti

Di seguito alcune idee e miglioramenti che si possono aggiungere in futuro (PR/issue benvenute):

- **Esportazione PDF**: integrare `html2pdf.js` o funzione di stampa per esportare formule in PDF.
- **Salvataggio locale**: memorizzare le espressioni preferite con `localStorage` e gestire cartelle/nomi.
- **Supporto MathJax (opzionale)**: aggiungere un'opzione per usare MathJax al posto di KaTeX per maggiore compatibilità.
- **Modalità scura**: tema scuro con toggle e preferenza salvata.
- **Esportazione immagine**: esportare la formula come SVG/PNG per condivisione.
- **Condivisione via URL**: codificare l'espressione in query string per creare link condivisibili.
- **Test e CI**: aggiungere test automatici e pipeline CI per validare il rendering e i file.

Se vuoi, posso implementare alcune di queste funzionalità: dimmi quale preferisci come prossima aggiunta.

### Conversione LaTeX → Word (.docx)

Opzioni e idee per esportare equazioni in un formato compatibile con Microsoft Word (OMML):

- **Esportazione a Word (.docx)**: aggiungere un'opzione per esportare l'espressione corrente come formula Word (OMML). Questo richiede la conversione LaTeX → MathML → OMML o l'uso di strumenti che generano direttamente `.docx`.
- **Integrazione Pandoc (via CLI)**: creare uno script/pulsante che genera un file intermedio (Markdown o .tex) e chiama `pandoc` per produrre un file `.docx` con le equazioni già convertite in OMML.
- **Endpoint server-side di conversione**: implementare un servizio che riceve LaTeX e restituisce `.docx` (pipeline possibile: LaTeXML o MathJax → MathML → convertitore MathML→OMML → inserimento in template `.docx`).
- **Script Node.js per conversione client/server**: usare `mathjax-node` per ottenere MathML dal TeX, poi un convertitore MathML→OMML e infine generare/impacchettare un `.docx` (docxtemplater / PizZip o manipolazione diretta degli XML del `.docx`).
- **Nota sulle limitazioni**: macro personalizzate e pacchetti LaTeX avanzati potrebbero non essere convertiti correttamente; testare le formule critiche.

Se vuoi, posso preparare esempi/utility per una di queste opzioni (es. script `pandoc` rapido oppure piccolo endpoint Node.js). Dimmi quale preferisci come prossimo passo.