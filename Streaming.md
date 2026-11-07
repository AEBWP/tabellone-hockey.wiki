# Streaming su internet

> 🆕 Disponibile dalla **versione 0.9.8**.

Con lo streaming il pubblico può seguire la partita **dal telefono o dal computer**, ovunque si
trovi: basta aprire il link del palaghiaccio (o inquadrare il suo QR code). La pagina mostra lo
**stesso tabellone** del maxischermo, con lo stesso stile, gli stessi loghi e nomi, il punteggio
e il tempo in tempo reale. Chi guarda può solo scegliere la lingua.

| Sul telefono | Quando lo streaming è fermo |
| --- | --- |
| ![Lo streaming visto dal telefono](https://raw.githubusercontent.com/wiki/AEBWP/tabellone-hockey/images/streaming-telefono.png) | ![Schermata d'attesa](https://raw.githubusercontent.com/wiki/AEBWP/tabellone-hockey/images/streaming-attesa.png) |

**Cosa serve:** una connessione a internet stabile sul PC della console. Il tabellone sul
maxischermo continua a funzionare anche senza internet: lo streaming è solo un'aggiunta.

**Non è un video:** la console invia solo i dati della partita (pochi kilobyte), e la pagina
ridisegna il tabellone. Basta quindi una connessione normale, e non si consuma traffico.

## La scheda Streaming

Nella console apri la scheda **Streaming**.

![Scheda Streaming della console](https://raw.githubusercontent.com/wiki/AEBWP/tabellone-hockey/images/console-streaming.png)

1. **Scegli il nome dello streaming**, di solito il nome del palaghiaccio. Diventa la parte
   finale del link: ad esempio _Palaghiaccio Città_ diventa
   `https://live.tabellone-hockey.workers.dev/palaghiaccio-citta`. Lettere accentate e spazi
   vengono sistemati da soli.
2. Premi **Genera link e QR code**. Il nome viene registrato a tuo nome: se un altro palaghiaccio
   lo usa già, ti verrà chiesto di sceglierne un altro.
3. **Copia link** o **Salva QR code (PNG)** per condividerli: sul sito della società, sui social,
   stampati all'ingresso del palazzetto…
4. Il giorno della partita premi **Avvia streaming**. Lo puoi fare anche prima dell'inizio: chi
   apre il link vede la schermata d'attesa finché la partita non comincia.

Lo stato dello streaming si vede sempre sul pulsante della scheda, nella barra in alto: un
pallino grigio quando è spento, il pulsante **verde con scritto "Streaming in corso"** quando è
attivo.

### L'anteprima

In basso a destra nella scheda c'è l'**anteprima**: è la stessa pagina che vede il pubblico, in
piccolo. Così puoi controllare che tutto arrivi davvero. Se il PC non è collegato a internet,
l'anteprima lo segnala e riprova da sola; quando la connessione torna, si ricarica. Con il
pulsante ▾ la riduci.

### Logo del QR code

Al centro del QR code c'è il logo del programma. Con **Logo personalizzato…** puoi mettere quello
della tua società; con **Usa il logo del programma** torni a quello predefinito.

## Da sapere

- Mentre la partita è in corso, il telefono o il computer di chi guarda **non va in standby** e lo
  schermo resta acceso (con i browser recenti: Chrome, Edge, Safari 16.4 o successivo).

- **Link e QR code non cambiano**: sono legati al nome, e il nome a una chiave segreta salvata
  solo sul PC della console. Finché non cambi nome, puoi stamparli una volta e riusarli per tutte
  le partite.
- **Streaming fermo**: chi apre il link vede il messaggio _"Al momento non c'è nessuna partita in
  corso"_; la pagina si aggiorna da sola quando avvii lo streaming.
- **Lo streaming non parte mai da solo**: va avviato ogni volta con il pulsante. Chiudendo il
  programma si ferma, e gli spettatori vedono la schermata d'attesa.
- **Se cambi nome**, chi ha il link o il QR code vecchio non vede più lo streaming. Il QR code
  si rigenera con il nuovo link: ricordati di condividere quello nuovo.
- **Se la connessione cade** durante la partita, la console riprova da sola. Gli spettatori
  vedono un avviso e, al ritorno della rete, il tabellone si riallinea subito con punteggio e
  tempo giusti.
- **Cambiare PC**: la chiave resta sul PC dove hai registrato il nome. Su un PC nuovo dovrai
  registrare un nome diverso (oppure, dal vecchio PC, liberare il nome e registrarlo di nuovo).

### Impostazioni avanzate

- **Indirizzo del servizio online**: da cambiare solo se si usa un proprio servizio. Cambiandolo,
  il nome va registrato di nuovo.
- **Libera il nome**: se non usi più lo streaming, il link e il QR code smettono di funzionare e
  il nome torna disponibile per altri.
