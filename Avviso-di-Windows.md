# L'avviso "PC protetto da Windows"

La **prima volta** che apri il file di installazione, Windows può mostrare questa schermata blu:

![Avviso di Windows SmartScreen](https://raw.githubusercontent.com/wiki/AEBWP/tabellone-hockey/images/avviso-windows.png)

**È normale e non significa che il programma sia pericoloso.** Per proseguire:

1. clicca **Ulteriori informazioni** (sotto il testo, se non vedi subito il pulsante);
2. clicca **Esegui comunque**.

Da quel momento quel file non mostra più l'avviso.

## Perché compare?

Windows (con il filtro **Microsoft Defender SmartScreen**) controlla due cose:

- **chi ha firmato il programma.** I programmi commerciali hanno una "firma digitale" acquistata da
  un'autorità di certificazione. Il certificato costa da qualche centinaio di euro all'anno in su
  e richiede la verifica dell'identità di un'azienda. Il Tabellone Hockey è un progetto
  **gratuito e senza scopo di lucro** e **non ha un certificato a pagamento**: per questo Windows
  scrive _"Autore: Editore sconosciuto"_;
- **quante persone hanno già scaricato quel file.** Un programma nuovo o poco diffuso non ha
  ancora "reputazione" presso Microsoft, quindi Windows avvisa per prudenza.

Entrambe le cose riguardano l'assenza di un certificato e la diffusione del file, non il suo
contenuto. Lo stesso avviso compare per moltissimi programmi gratuiti e open source.

## Come posso fidarmi?

- **Il codice è pubblico**: chiunque può leggerlo su
  [github.com/AEBWP/tabellone-hockey](https://github.com/AEBWP/tabellone-hockey).
- **Scarica solo da qui**: dalla pagina [Download](Download) o dalla sezione
  [Releases](https://github.com/AEBWP/tabellone-hockey/releases) del progetto, mai da altri siti.
- **Puoi verificare il file**: ogni versione pubblica l'impronta SHA-256 dell'installer
  (`SHA256SUMS.txt`). Come si controlla è spiegato in [Download](Download#verificare-il-file-facoltativo).
- **Non chiede permessi da amministratore**: si installa solo per l'utente Windows corrente e non
  modifica il sistema.
- **Funziona offline**: non invia dati da nessuna parte.

## Altri modi per evitare l'avviso

- **Copia il file con una chiavetta USB** sul PC del palaghiaccio invece di scaricarlo lì:
  spesso l'avviso non compare.
- Oppure, prima di aprirlo: tasto destro sul file → **Proprietà** → spunta **Annulla blocco** in
  basso → **OK**.

## Il primo avvio è più lento?

Sì, può esserlo: alla prima apertura **Windows Defender** analizza il programma appena installato.
Dalle volte successive l'avvio richiede pochi secondi, e nel frattempo compare la finestrella
**"Avvio in corso…"**.
