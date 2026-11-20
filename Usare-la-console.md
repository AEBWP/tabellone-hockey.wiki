# Usare la console

La console è la finestra dell'operatore, sul monitor del PC. Tutto quello che si fa qui compare
subito sul tabellone del maxischermo.

![La console durante la partita](https://raw.githubusercontent.com/wiki/AEBWP/tabellone-hockey/images/console-partita.png)

La schermata **Partita** ha tre colonne:

- a **sinistra** la squadra di **casa**, a **destra** quella **ospite** (si scambiano con
  **⇄ Inverti squadre**): punteggio, pulsante **GOL**, timeout e penalità (e i tiri in porta, se
  attivati nel regolamento);
- al **centro** il **tempo di gioco** e, sotto, la **cronaca** della partita.

In alto ci sono le schede (**Partita, Squadre, Stile, Regolamento, Audio, Streaming, Backup**),
**Nuova partita**, la **lingua della console** e la **Guida** (`F1`). A destra c'è lo stato del
tabellone e, sotto, il **tabellone in piccolo**: mostra quello che vede il pubblico, così si capisce
subito che è partito. Se il tabellone è chiuso compare uno schermo barrato con la scritta
**Tabellone non aperto**.
Accanto alle funzioni meno ovvie c'è un pulsante **?** che spiega a cosa servono.

### Lingua

La console può essere in **italiano, inglese, tedesco, spagnolo o francese**: si sceglie dal menu
in alto (c'è anche nella finestra di scelta degli schermi) e resta salvata. La lingua del
**tabellone** è separata e si sceglie nella scheda **Stile**: così, per esempio, l'operatore può
usare la console in italiano mentre il pubblico legge il tabellone in inglese.

![Console in inglese](https://raw.githubusercontent.com/wiki/AEBWP/tabellone-hockey/images/console-inglese.png)

## Prima della partita

![Console prima del via](https://raw.githubusercontent.com/wiki/AEBWP/tabellone-hockey/images/console-prepartita.png)

Finché la partita non è iniziata il tabellone mostra la **presentazione "squadra A VS squadra
B"** e nella console è attivo solo il pulsante verde **▶ Avvia partita**. Gol, tiri, penalità,
timeout e correzioni del tempo sono **bloccati** (anche dalla tastiera), così non si può segnare
niente per errore prima dell'ingaggio.

Prima del via si possono preparare [squadre, regolamento e stile](Squadre-regolamento-audio-e-backup).

## Il tempo

- **▶ Avvia partita / ▶ Avvia tempo** e **■ Ferma tempo**: pulsante grande al centro oppure
  **barra spaziatrice**. La barra spaziatrice fa sempre quello che fa il pulsante grande: anche
  **Termina intervallo** e, a fine partita, **Nuova partita**.
- Il tempo è sempre preciso: è calcolato dall'orologio del PC, non "a scatti". Nell'ultimo minuto
  mostra i **decimi di secondo**. Con il regolamento **Tempo in progressivo** il tempo sale da 0:00
  invece di scendere.
- **Tempo totale di gioco**: la riga sotto il pulsante grande. Parte da zero a inizio partita e
  avanza solo a tempo in moto, senza azzerarsi al cambio di periodo (l'intervallo non conta).
  **Correggi tempo…** e **Fine periodo** lo correggono di conseguenza. Col solo cronometro non compare.
- A zero il periodo finisce da solo: suona la sirena, parte l'**intervallo** con il suo conto
  alla rovescia e poi il periodo successivo è pronto. **Termina intervallo** lo chiude prima.
- **Correggi tempo…**: imposta il tempo esatto se il cronometro ufficiale è diverso. Il tempo non si
  ferma mentre correggi: il valore nuovo vale da quando premi **Imposta tempo**. Se premi senza aver
  cambiato nulla, il tempo resta quello che è.
- **Fine periodo**: porta il tempo a zero e passa all'intervallo (se il cronometro non era
  sincronizzato).
- **Fine partita**: chiude la partita con il punteggio attuale e mostra "FINALE".

Supplementari e rigori partono da soli quando servono, secondo il [regolamento](Squadre-regolamento-audio-e-backup#regolamento).

## Inverti squadre

Il pulsante **⇄ Inverti squadre** sopra il tempo scambia i lati delle squadre: in console, nel
tabellone in piccolo e su **tutti i tabelloni**. Punti, penalità e timeout restano a ogni squadra.
Serve quando le squadre cambiano campo, così chi guarda vede ogni squadra dal lato in cui gioca.
Le frecce **←** e **→** seguono i lati: **←** segna sempre per la squadra che vedi a sinistra.

Con la voce **Cambio campo a ogni periodo** del [regolamento](Squadre-regolamento-audio-e-backup#regolamento)
lo scambio avviene da solo **a fine periodo**, all'inizio dell'intervallo (non a fine partita).

I tabelloni girati verso la console, cioè alle tue spalle o sopra di te e rivolti verso il
pubblico di fronte, si possono impostare come **Specchiati** nella
[scelta degli schermi](Installazione#primo-avvio-scegliere-gli-schermi): lì destra e sinistra sono
sempre rovesciate rispetto alla console.

## Gol e punteggio

- **GOL** (o freccia `←` per la squadra a sinistra, `→` per quella a destra): registra il gol nella cronaca, fa
  partire l'**animazione sul tabellone** e la **sirena**. Se la squadra era in superiorità
  numerica, chiude da sola la penalità minore dell'avversario. Si può premere solo a gioco in
  corso (anche a tempo fermo): nell'intervallo, prima del via di un periodo e a fine partita è
  disattivato.
- **−1 / +1**: **correzioni** del punteggio, **senza animazione** e senza effetti sulle penalità,
  sempre disponibili. Utili quando l'arbitro annulla o convalida un gol dopo una verifica, o per un
  gol premuto per sbaglio: **−1** lo toglie anche dalla cronaca. Se il gol tolto era in superiorità
  numerica, la penalità che aveva chiuso riprende con il tempo che mancava; se cambia chi ha vinto
  (gol del supplementare annullato, gol sulla sirena convalidato), la partita segue il regolamento.

## Tiri in porta

**−** e **+** sotto ogni squadra (scorciatoia `Maiusc` + `←` / `→`). Ci sono solo se i tiri in
porta sono attivati nel **Regolamento**: di serie sono nascosti, nella console e sul tabellone.

## Penalità

1. Scrivi il **numero di maglia** nel riquadro **N°**.
2. Premi la durata: **2′** (minore, anche con `Invio`), **2′+2′** (doppia minore), **5′**
   (maggiore), **10′** (cattiva condotta).

La penalità compare sul tabellone e scorre **solo quando il tempo è in moto**. Al massimo **due
giocatori per squadra** scontano la penalità insieme: gli altri restano **"in attesa"** e partono
da soli. Il tabellone mostra la **superiorità numerica** (es. 5 contro 4).

- **Termina**: chiude in anticipo una penalità.
- **✕**: la cancella se è stata inserita per errore.

## Timeout

**Chiama timeout** ferma il tempo e mostra sul tabellone il conto alla rovescia (30 secondi di
norma). Si chiude da solo oppure con **Termina**. Il numero tra parentesi indica quanti timeout
restano alla squadra. **↺** accanto restituisce un timeout chiamato per sbaglio (e, se è ancora in
corso, lo chiude; il tempo resta fermo).

## Cronaca e correzioni

La **cronaca** al centro elenca gol e penalità con periodo e minuto. Non c'è un "annulla": ogni
azione ha la sua correzione, sempre disponibile:

- gol: **−1** (toglie il gol anche dalla cronaca);
- tiri in porta: **−**;
- penalità: **✕**;
- timeout: **↺**;
- rigori: **↺** accanto a **Rigore: gol** / **Sbagliato** toglie l'ultimo tiro di quella squadra.

## Scorciatoie da tastiera

| Tasto | Azione |
| --- | --- |
| `Spazio` | Avvia / ferma il tempo (sempre il pulsante grande al centro) |
| `←` | Gol della squadra a sinistra |
| `→` | Gol della squadra a destra |
| `Maiusc` + `←` | Tiro in porta squadra a sinistra |
| `Maiusc` + `→` | Tiro in porta squadra a destra |
| `T` | Tromba: suona finché si tiene premuto |
| `M` | Audio sì / no |
| `F1` | Apri / chiudi la guida |

![Guida rapida (F1)](https://raw.githubusercontent.com/wiki/AEBWP/tabellone-hockey/images/console-guida.png)

## Nuova partita

**Nuova partita** in alto a sinistra: azzera punteggio, tempo e penalità e permette di scegliere
il regolamento. Squadre e stile restano quelli impostati.

## Chiudere il programma

Chiudendo la console compare una conferma con il punteggio e la situazione della partita (e un
avviso se il tempo sta ancora scorrendo). Il pulsante predefinito è **Annulla**, per evitare
chiusure accidentali. Il tabellone sul maxischermo si chiude insieme alla console.

![Conferma di chiusura](https://raw.githubusercontent.com/wiki/AEBWP/tabellone-hockey/images/console-chiusura.png)

La partita resta **salvata**: riaprendo il programma riparte esattamente da dov'era, anche dopo
uno spegnimento improvviso del PC.
