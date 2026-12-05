# Squadre, regolamento, audio e backup

Le impostazioni si preparano prima della partita dalle schede in cima alla console. Le modifiche a
squadre e stile compaiono **subito** sul tabellone.

## Squadre

![Scheda Squadre](https://raw.githubusercontent.com/wiki/AEBWP/tabellone-hockey/images/console-squadre.png)

Per ogni squadra (casa e ospite):

- **Nome** completo (es. _Castori Valle_);
- **Sigla sul tabellone**: il nome breve mostrato in grande (es. _CASTORI_). Se è lunga si adatta
  da sola alla larghezza;
- **Colore** della squadra, usato su tabellone, pulsanti e animazione del gol;
- **Logo**: PNG, JPG, SVG o WebP, meglio con sfondo trasparente.

**Archivio squadre**: con **Salva nell'archivio** la squadra resta memorizzata, con logo e colore;
la volta dopo basta sceglierla dall'elenco.

- **Inverti casa e ospiti** scambia le due squadre.
- **Nascondi loghi** toglie i loghi dal tabellone per la partita in corso (con _Nuova partita_
  tornano visibili).

## Regolamento

![Scheda Regolamento](https://raw.githubusercontent.com/wiki/AEBWP/tabellone-hockey/images/console-regolamento.png)

Si parte da un regolamento predefinito e si può modificare ogni voce:

| Regolamento | Periodi | Intervallo | Supplementare | Rigori |
| --- | --- | --- | --- | --- |
| **Senior** | 3 × 20′ | 15′ | 5′ a 3 contro 3 | sì |
| **Senior playoff** | 3 × 20′ | 15′ | 20′ a oltranza, 5 contro 5 | no |
| **Giovanili** | 3 × 15′ | 10′ | no | no |
| **Amatori / allenamento** | 3 × 15′ | 5′ | no | no |
| **Bambini** | 3 × 12′ | 3′ | no | no |
| **Torneo Giovanile** | 1 cronometro da 21′ | no | no | no |

Nel regolamento **Bambini** suona anche la **sirena del cambio ogni minuto**, mentre il tempo
scorre, per far cambiare i giocatori in pista. L'intervallo si cambia alla voce **Sirena del cambio
ogni** (0 = mai): negli altri regolamenti è spenta, ma si può attivare in qualsiasi regolamento.

### Torneo Giovanile

Per i tornei dei più piccoli, con più partite in contemporanea sulla stessa pista divisa in campi:
**un unico cronometro vale per tutti i campi**. Non ci sono punti, periodi, penalità o timeout: la
console e il tabellone mostrano solo il tempo. Quando viene fermato si ferma per tutti, a zero
suona la sirena e con **Nuovo cronometro** (o la barra spaziatrice) si riparte.

La durata si cambia alla voce **Durata del cronometro**. Di serie sono 21 minuti con la sirena del
cambio ogni minuto, come nell'attività promozionale FISG (Comitato Veneto, Under 7 e Under 9): si
gioca senza punteggio né classifica, con cambi volanti al suono della sirena. La casella **Solo
cronometro** attiva lo stesso funzionamento in qualsiasi regolamento.

**Cambio campo a ogni periodo**: le squadre si scambiano i lati da sole a fine periodo, in
console e su tutti i tabelloni (vedi [Inverti squadre](Usare-la-console#inverti-squadre)). Di
serie è spento.

**Tiri in porta**: di serie non si contano. Con la casella **Tiri in porta (in console e sul
tabellone)** compaiono i pulsanti nella console e il conteggio su tutti i tabelloni.

Si possono cambiare: numero e durata dei periodi, intervallo, decimi nell'ultimo minuto,
**tempo in progressivo** (il tempo sale da 0:00 invece di scendere: cambia solo come si legge,
durata dei periodi, penalità e sirene restano quelle del regolamento),
supplementare (durata, quanti, giocatori in pista, pausa prima), rigori (tiratori per squadra),
durata delle penalità (minore, maggiore, cattiva condotta), quanti giocatori possono essere
penalizzati insieme, durata e numero dei timeout, sirena del cambio e tiri in porta.

**I tuoi regolamenti**: nel riquadro **Regolamenti** ci sono tutti, anche quelli già pronti, e
ogni palaghiaccio può tenere solo quelli che usa.

- **✎** apre un regolamento: cambi le voci e premi **Salva modifiche**, oppure **Salva come nuovo**
  per tenerlo anche com'era.
- **Nuovo regolamento**: dai un nome (es. _Under 13_) e premi **Salva**.
- **✕** cancella un regolamento. Se cancelli uno di quelli già pronti, **Ripristina i predefiniti
  cancellati** lo rimette.

I regolamenti si ritrovano nella scelta di ogni nuova partita. Le modifiche valgono per la partita
in corso dopo **Applica alla partita**.

## Audio

![Scheda Audio](https://raw.githubusercontent.com/wiki/AEBWP/tabellone-hockey/images/console-audio.png)

I suoni partono da soli al momento giusto:

| Suono | Quando |
| --- | --- |
| **Sirena del gol** | Quando si preme GOL (non con le correzioni ±1) |
| **Sirena di fine periodo** | Quando il tempo arriva a zero o si termina il periodo |
| **Inizio timeout** | Due segnali brevi alla chiamata del timeout |
| **Fine timeout** | Quando i secondi del timeout finiscono |
| **Fine intervallo** | Tre segnali brevi: le squadre tornano in pista |
| **Sirena del cambio** | A intervalli regolari mentre il tempo scorre, se attivata nel regolamento (Bambini e Torneo Giovanile: ogni minuto) |
| **Tromba manuale** | Solo quando la suona l'operatore: finché tiene premuto il pulsante 🎺 accanto al cronometro o il tasto `T` |

- **Volume** e **audio sì/no** (tasto `M`).
- Si può **disattivare** ogni singolo suono (es. se il palazzetto ha già la sua sirena) e
  **provarlo** con ▶ Prova.
- **Scelta del suono**: il menu di ogni suono propone il suono **incluso**, le varianti **Tromba
  ad aria**, **Sirena televisiva** e **Tromba d’ottone**, oppure un **file personale**. Le
  varianti cambiano solo il timbro: durate e pause del segnale restano sempre uguali.
- **Carica file…**, nello stesso menu: usa una propria registrazione (MP3, WAV o OGG), per
  esempio la sirena vera del palazzetto. Resta salvata nel programma; il pulsante per eliminare
  il file personale la cancella e, se era in uso, si torna al suono incluso.
- **Uscita audio**: sceglie dove mandare i suoni (casse del palazzetto, HDMI del maxischermo,
  uscita predefinita di Windows).

### Scheda Musica

![Scheda Musica](https://raw.githubusercontent.com/wiki/AEBWP/tabellone-hockey/images/console-musica.png)

Le tracce audio hanno una scheda tutta loro, tra **Squadre** e **Streaming**. Accanto al titolo
c'è un pallino: **grigio** a musica ferma, **verde** quando suona (si accende subito, anche
durante i 2 secondi di attesa).

- **Durante la partita** comandano le regole: a tempo in moto c'è silenzio. La musica parte da
  sola alla sirena di fine periodo e **2 secondi dopo ogni stop del tempo** (arbitro, timeout), e
  si ferma subito quando il tempo riparte o l'intervallo finisce.
- **Prima della partita** non parte nulla da solo: **▶ Avvia musica** la fa partire a mano
  nell'attesa e si ferma da sola al via. Con il tempo in moto il pulsante è spento e il
  tooltip dice «Partita in corso».
- **⏹ Ferma musica** la spegne subito, anche durante una pausa; **⏭ Traccia successiva** passa
  alla prossima.
- **Musica automatica** / **Musica disattivata**: se disattivata la musica non parte mai, né da
  sola né a mano. Il pulsante generale con l'altoparlante, in alto, resta il master: silenzia
  tutti i suoni, musica compresa.
- **Riprendi canzone precedente** (di serie attivo): alla pausa la traccia si ferma a metà e alla
  pausa dopo riprende da dove era; spento, ogni volta se ne sceglie una nuova.
- Le tracce sono sempre in **ordine casuale** e nessuna si ripete finché non sono state suonate
  tutte; a ogni **nuova partita** si riparte da zero, con una traccia a caso. Il **▶** accanto a
  una traccia la fa partire subito, anche se era già stata suonata.
- Le tracce si aggiungono trascinandole nella scheda o scegliendo i file. Nel programma installato
  si tiene solo il **riferimento** al file sul PC; nel browser il file viene conservato
  nell'archivio interno, così non va ricaricato a ogni riavvio.
- Se un file è stato spostato o cancellato compare un'icona ⚠ e la traccia viene saltata.
- **💿 Usa un CD** (solo nel programma per Windows): appena nel lettore c'è un disco con musica,
  le sue canzoni diventano una **playlist temporanea** al posto di quella locale. Vale per i CD
  audio e per i CD di file audio. Se il disco viene tolto o non si legge, o premendo
  **↩ Torna alla playlist locale**, si riprende la propria playlist. Un lettore USB si può
  collegare anche a programma aperto.

## Stile

Vedi [Il tabellone e gli stili](Il-tabellone-e-gli-stili).

## Backup

![Scheda Backup](https://raw.githubusercontent.com/wiki/AEBWP/tabellone-hockey/images/console-backup.png)

- **Esporta**: salva in un file l'archivio delle squadre (con i loghi), i regolamenti salvati,
  la **lingua della console** e i **nomi dello [streaming](Streaming)** con le loro chiavi.
- **Importa**: carica un file di backup. Squadre e regolamenti vengono **aggiunti** a quelli
  presenti; quelli già esistenti vengono aggiornati. Non viene cancellato niente. La console passa
  alla lingua del file e i nomi dello streaming si aggiungono a quelli del PC: se qui non c'era
  ancora un nome in uso, si usa quello del backup, con lo stesso link e QR code.

> 🔑 Il file contiene le **chiavi segrete dello streaming**: chi lo ha può trasmettere sui tuoi
> link. Tienilo al sicuro e non condividerlo.

È il modo più comodo per preparare tutto a casa e **portarlo sul PC del palaghiaccio** con una
chiavetta.
