# Apri in Claude

Pagina ponte che apre una nuova sessione di Claude Code nell'app del Mac con un testo già scritto. Serve ai link delle email (per esempio quelle del Radar AI), perché Gmail toglie i link `claude://` e lascia solo quelli https.

Indirizzo: `https://lefo-org.github.io/apri-claude/#q=<testo>&cartella=<cartella>`

- `q`: il testo da mettere nella casella, codificato con `encodeURIComponent` (in Python `urllib.parse.quote(testo, safe="")`).
- `cartella`: facoltativa, la cartella in cui aprire la sessione (percorso assoluto, codificato allo stesso modo).

Cosa fa la pagina:

- sul Mac apre `claude://code/new?q=…&folder=…` e prova a copiare il testo negli appunti;
- dal telefono non apre l'app e offre «Apri su claude.ai» (`https://claude.ai/new?q=…`);
- in tutti i casi mostra il testo, con i pulsanti «Apri in Claude Code», «Copia il testo» e «Apri su claude.ai».

I parametri stanno dopo il `#`, quindi il browser non li manda al server. La pagina non carica risorse esterne e non contiene dati. Il messaggio in Claude non parte da solo: si legge e si invia a mano.
