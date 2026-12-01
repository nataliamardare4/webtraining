# WebTraining

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![Dark Tech UI](https://img.shields.io/badge/UI-Dark--Tech-090d16?style=flat-square)
![Responsive](https://img.shields.io/badge/Layout-Responsive-00bbf9?style=flat-square)
![Status](https://img.shields.io/badge/Status-Active-00f5d4?style=flat-square&logoColor=090d16)

**Tag:** `html5` · `css3` · `flexbox` · `css-grid` · `responsive-design` · `dark-theme` · `web-development`

Sito web multipagina in stile **dark-tech** dedicato all'apprendimento pratico dello sviluppo web — dalle basi di struttura e stile con HTML e CSS fino ai percorsi su JavaScript, Python con Flask e React.

## Descrizione del progetto

**WebTraining** è progettato come vetrina formativa chiara e strutturata, con un'estetica scura ad alto contrasto, accenti cyan e blu, header adesivo (`sticky`) con logo personalizzato e footer completo di navigazione, collegamenti social e contatti diretti.

## Struttura e pagine

- **`index.html`** — Pagina iniziale con sezione *hero* e call-to-action verso corsi e iscrizione, griglia delle tre colonne sui punti di forza del metodo (*Pratica*, *Graduale*, *Completo*), percorso formativo consigliato, recensione in evidenza e *sidebar* con link utili e glossario tecnico.
- **`corsi.html`** — Pagina dedicata all'offerta formativa con tabella riepilogativa dei corsi, badge di livello e disponibilità, dettagli e pulsanti operativi.
- **`iscrizione.html`** — Modulo di iscrizione suddiviso in sezioni (`fieldset`), con campi accessibili, selezione tramite radio/checkbox, evidenziazione dei campi obbligatori e pulsanti di invio e reset.
- **`style.css`** — Foglio di stile unico basato su variabili CSS (`:root`), layout con CSS Grid e Flexbox, media query responsive, stile dedicato per form, tabelle e badge, footer multi-colonna e sfondo binario animato (`giphy.gif`) con velo scuro di leggibilità.

## Caratteristiche e dettagli tecnici

- **Identità del brand:** logo SVG geometrico con gradient cyan/blu affiancato dal wordmark `WebTraining_`.
- **Sfondo e leggibilità:** immagine animata locale `giphy.gif` impostata come sfondo fisso (`background-attachment: fixed`) con `linear-gradient` scuro sovrapposto per non affaticare la lettura.
- **Contatti interattivi:** link cliccabili nel footer per l'apertura della posizione su Google Maps e per la chiamata telefonica (`tel:`).
- **Asset locali:** `giphy.gif` archiviato direttamente nella cartella principale del progetto per evitare dipendenze da servizi esterni o account.

## Come visualizzare il sito

1. Clona o scarica il repository sul tuo computer.
2. Apri `index.html` nel browser oppure avvia un server locale (ad esempio tramite l'estensione *Live Server* di Visual Studio Code).
3. Dopo eventuali modifiche al CSS o alle immagini, ricarica la pagina con **`Ctrl + Shift + R`** per svuotare la cache del browser.