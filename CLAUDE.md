# Il mistero del tavolo 19

Gioco di deduzione in italiano per 2-5 persone, da telefono. Una sola pagina statica: nessun server, nessuna build, nessuna dipendenza (solo un font di Google).

## Pubblicazione

Il sito è servito da GitHub Pages dal ramo `main`, cartella principale. Ogni modifica su `main` aggiorna il gioco online. La pagina ha `noindex`, che chiede ai motori di ricerca di non mostrarla, ma non la rende privata.

## File

- `index.html`: tutto il gioco (stile, testi e logica)
- `p0-p4.jpg` personaggi, `p5-p10.jpg` oggetti, `p11-p16.jpg` luoghi (stesso ordine delle carte 0-16)
- `f0-f4.jpg`: volti ritagliati, per i cerchi

## Come funziona

- `S` è lo stato della partita, salvato in `localStorage` con la chiave `tavolo19-v2`. Se ne cambi la forma, converti i salvataggi vecchi.
- `V` contiene una funzione per ogni schermata; `go(fase)` cambia schermata.
- Un solo telefono: `deal()` usa numeri casuali.
- Un telefono a testa: `join(codice)` usa il codice come seme, quindi ogni telefono calcola le stesse carte senza rete. La prima lettera dice chi gioca, le altre quattro sono il seme.
- Attenzione: cambiare `deal()`, `reveals()`, `shuf()` o `seeded()` cambia le carte generate da un codice. Tutti devono avere la stessa versione.
- I telefoni non si parlano: turni, ipotesi e fine del giro si dicono a voce.
- `window.claude` esiste solo su claude.ai; altrove viene ignorato.

## Testi

`SECRET`, `ALIBI`, `CH` (capitoli), `PEGNO`, `LUOGO`, `END`, più `story`, `choice` ed `end` dentro `V`. Ogni alibi deve restare vero con qualunque soluzione.
