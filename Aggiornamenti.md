# Aggiornamenti

Dalla versione **0.9.11** il programma installato **si aggiorna da solo**: niente più installer
da scaricare a mano.

![La finestra di aggiornamento nella console](https://raw.githubusercontent.com/wiki/AEBWP/tabellone-hockey/images/aggiornamento.png)

## Come funziona

1. Una ventina di secondi dopo l'avvio, e poi ogni 6 ore, il programma controlla su GitHub se
   c'è una versione più recente. Serve internet; senza, non succede niente e il programma
   funziona come sempre.
2. Se c'è una versione nuova, in alto a sinistra nella console, accanto al numero di versione,
   compare il pulsante verde **⬆ Aggiorna alla 0.9.x**.
3. Cliccandolo si apre la finestra **Aggiornamento del programma**, con il link **Cosa c'è di
   nuovo**. Premi **Aggiorna ora**, oppure **Più tardi** per farlo in un altro momento (il
   pulsante resta lì).
4. Il programma scarica l'aggiornamento (si vede l'avanzamento), poi **si chiude, si installa da
   solo e si riapre** con la versione nuova. In tutto ci vuole circa un minuto.

Non serve fare altro: niente domande, niente avviso di Windows, niente permessi da
amministratore.

**Partita, squadre, loghi, regolamenti, audio e impostazioni restano come sono**: sono in una
cartella separata (`%APPDATA%\Tabellone Hockey`) che l'aggiornamento non tocca.

> ⚠️ Durante l'aggiornamento **il tabellone si spegne** per circa un minuto: meglio aggiornare
> **prima o dopo la partita**. Se una partita è in corso, la finestra lo ricorda.

## Controllare a mano

Clicca il **numero di versione** accanto al titolo della console (es. **v0.9.11**): si apre la
stessa finestra, con il pulsante **Controlla adesso**.

## Se qualcosa non va

- **"Nessuna connessione a internet"**: il PC non raggiunge GitHub. Riprova quando c'è rete.
- **"Lo scaricamento non è riuscito"**: premi **Riprova**. Se l'errore si ripete, scarica
  l'installer dalla pagina [Download](Download) ed eseguilo: anche così i dati restano.
- Si può sempre aggiornare **a mano** scaricando l'installer dalla pagina [Download](Download).

## Da una versione precedente alla 0.9.11

Le versioni fino alla **0.9.10** non hanno ancora l'aggiornamento automatico: per passare alla
0.9.11 (o successive) scarica l'installer dalla pagina [Download](Download) ed eseguilo **una
volta**. Da lì in poi gli aggiornamenti arrivano da soli.

## Da sapere

- L'aggiornamento c'è solo nel **programma installato**: la versione da browser è sempre già
  aggiornata.
- Il file scaricato viene controllato con la sua impronta (SHA-512) prima di installarlo: se non
  è integro, non viene installato.
- Quando possibile si scaricano **solo le parti cambiate** del programma, non tutto l'installer.
- Il programma non scarica nulla finché non premi **Aggiorna ora**: durante la partita (o lo
  streaming) la connessione resta libera.
