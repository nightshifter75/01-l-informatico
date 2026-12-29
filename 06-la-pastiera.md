# La Pastiera

![](img/la-pastiera/01.jpg)

No, non è diventato un blog di pasticceria, è che mentre stavo scrivendo ho fatto un errore di battitura e l’ho lasciato così, mi sembrava divertente.

In realtà questo post parla della **TASTIERA** del Mega65.

Ho passato molto tempo a scrivere manuali e fare corsi di informatica e nel tempo mi sono reso conto che il 90% delle persone che usa un computer conosce pochissimo la tastiera, strumento primario di input, fondamentale. Questo a mio avviso è un grosso limite che va superato, soprattutto in un computer come il Mega65.

Non è una cosa facile e probabilmente ci sono molti tasti che non verranno mai usati, ma bisogna sapere tutte le funzioni e soprattutto le cosiddette combinazioni e scorciatoie per essere più efficienti e produttivi.

Secondo me è imprescindibile. Però lo dico subito: per il Mega65 ci sono QUINTALI anzi TONNELLATE di cose da sapere sulla tastiera. Questo post è molto lungo e molto pieno di dettagli, informazioni e tabelle. Quindi chi non ha tempo di leggerlo adesso lo metta nei segnalibri.

Si parlava della tastiera. Eccola qui:

![](img/la-pastiera/02.jpg)

Perché alcuni tasti sono più scuri di altri? Questa modalità di differenziare i colori dei tasti risale agli anni dei terminali mainframe, per diverse ragioni:

- **Gerarchia delle funzioni**: I tasti con le lettere e i numeri erano solitamente di un grigio molto chiaro o beige (spesso chiamati “pebble”). I tasti di controllo e funzione (come **Shift, Ctrl, Alt, Enter** e i tasti funzione **F1-F12**) venivano realizzati in un grigio più scuro per aiutare l’utente a separarli visivamente dal blocco alfanumerico principale.

- **Riduzione dell’affaticamento visivo**: Il contrasto tra i due toni di grigio aiutava l’occhio a trovare rapidamente i comandi speciali senza dover fissare intensamente la tastiera, migliorando l’efficienza della digitazione “alla cieca”.

- **Standard industriali**: Molte di queste scelte derivavano dai terminali mainframe e dalle macchine da scrivere elettriche degli anni ’70, dove i tasti di comando erano spesso neri o grigi per differenziarsi dai tasti di scrittura bianchi o crema.

Tuttavia l’uso odierno di questa tastiera, soprattutto per chi viene dall’esperienza PC e non come il sottoscritto che è nato “*informaticamente*” parlando con il Commodore 64, avrà qualche grattacapo, specie con i tasti ESC, ALT, SHIFT e i simboli come +, -, =, £ e * che sono piazzati su altre posizioni. Inoltre non esiste una mappa della tastiera italiana, esiste solo quella non localizzata a base US, tipica di tutti i prodotti Commodore.

Il secondo problema è che la modalità di scrittura con i computer Commodore (dal PET, al VIC-20, al C64 ma anche Plus4 e C128) è predefinita con caratteri maiuscoli, simboli grafici e sovrascrittura. Quindi si scrive solo in maiuscolo, se si preme SHIFT viene visualizzato un simbolo grafico e se si riposiziona il cursore su un carattere verrà sostituito ovvero sovrascritto.

Inoltre le tastiere moderne visualizzano tutti i simboli ottenibili sulla sommità del tasto, mentre quelle Commodore mostrano i simboli aggiuntivi sul fronte del tasto. Di seguito una foto della tastiera che mostra anche il fronte dei tasti:

![](img/la-pastiera/03.jpg)

Ci vuole un po’ ad abituarsi ma ne vale la pena. 

A me questa tastiera piace tantissimo. Intendo come lavora sotto le dita. Adoro la Magic Keyboard di Apple e odio la mia tastiera da gaming Cooler Master, questa invece secondo me si piazza nel mezzo. Mi piacciono le tastiere meccaniche che fanno CLACCHETE (come quella del Commodore 64x PC, che inoltre, ogni tanto, manda un tasto doppio, soprattutto la R) ma dopo un po’ rompono le balle, questa è meccanica ma è solida, morbida e accurata.

Cominciamo con la prima fila di tasti **GRIGI**, a partire dal secondo tasto in alto a sinistra.

**ESC**: abbreviazione di ESCape, serve a eseguire le cosiddette sequenze escape.

**ALT**: abbreviazione di ALTernate, è un tasto modificatore usato dagli sviluppatori per aggiungere funzioni. Fa parte delle combinazioni di tasti.

**CAPS LOCK**: questo tasto funziona come un interruttore acceso e spento (infatti ha un led che indica se la funzione è attiva e a differenza degli altri tasti fa CLACCHETE) e quando è attivo e ci si trova in modalità minuscole/maiuscole rende maiuscole tutti caratteri alfabetici, se ci si trova nella modalità predefinita maiuscole/grafici scrive tutti i caratteri grafici alla destra del fronte del tasto. Funziona solo con le lettere A-Z, per tutti gli altri tasti non funziona. Se si preme e si tiene premuto porta il Mega65 a 40Mhz di clock, come fosse un tasto “turbo”.

**NO SCROLL**: serve a mettere in pausa (e a riprendere) lo scorrimento di un listato richiesto con il comando LIST.

Di seguito a destra ci sono due gruppetti di quattro pulsanti da F1 (F2 con SHIFT premuto come mostra il fronte del tasto), F3 (F$ stesso discorso), ecc… fino a F14 e poi c’è un tasto HELP che però si può considerare come F15 (F16 con SHIFT premuto). Questi tasti F1-HELP sono personalizzabili dagli sviluppatori nei programmi, ma hanno anche delle funzioni generali:

| F1 | Passa dalla visualizzazione a 40 colonne per 25 righe a quella 80 colonne per 25 righe e viceversa |
| --- | --- | --- |
| F2 | Nessuna funzione |
| F3 | Equivalente al comando DIR |
| F4 | Equivalente al comando DIR "*=PRG" |
| F5 | Muove il cursore una parola indietro |
| F6 | Visualizza KEY6 sullo schermo |
| F7 | Muove il cursore una parola avanti |
| F8 | Entra nel machine language monitor. Digitare X e RETURN per uscire. |
| F9 | Scorre un listato BASIC una linea in basso |
| F10 | Visualizza KEY10 sullo schermo |
| F11 | Scorre un listato BASIC una linea in alto |
| F12 | Visualizza KEY 12 sullo schermo |
| F13 | Equivalente al tasto INST DEL |
| F14 | Equivalente al tasto SHIFT+INST DEL |
| HELP/F15 | Equivalente al comando HELP |
| HELP/F16 | Equivalente al comando HELP |

|Tasto|Funzione|
|:--|:--|
|F1|Passa dalla visualizzazione a 40 colonne per 25 righe a quella 80 colonne per 25 righe e viceversa|
|F2|Nessuna funzione|
|F3|Equivalente al comando DIR|
|F4|Equivalente al comando DIR "*=PRG"|
|F5|Muove il cursore una parola indietro|
|F6|Visualizza KEY6 sullo schermo|
|F7|Muove il cursore una parola avanti|
|F8|Entra nel machine language monitor. Digitare X e RETURN per uscire.|
|F9|Scorre un listato BASIC una linea in basso|
|F10|Visualizza KEY10 sullo schermo|
|F11|Scorre un listato BASIC una linea in alto|
|F12|Visualizza KEY 12 sullo schermo|
|F13|Equivalente al tasto INST DEL|
|F14|Equivalente al tasto SHIFT+INST DEL|
|HELP/F15|Equivalente al comando HELP|
|HELP/F16|Equivalente al comando HELP|

**TAB**: esegue una tabulazione in avanti. Inutile premere SHIFT o CTRL o ALT insieme a TAB per ottenere una tabulazione indietro. Ci sono altri modi che si vedranno in questa pagina.

**TASTI CURSORE**: da non confondere con i tasti freccia (che sono bianchi), sono i quattro tasti grigi con una feccia su (↑), giù (↓), sinistra (←) e destra (→) e servono a muovere il cursore liberamente sullo schermo, esattamente come ci sono sul Plus4 e sul C128. Il C64 e il VIC-20 invece hanno due solo tasti cursore giù e destra, per cui per andare su si preme SHIFT+↓ e per andare a sinistra si preme SHIFT+→. Il Mega65 mantiene queste scorciatoie.

Adesso proseguiamo con tutti i tasti **BIANCHI**.

**RUN STOP**: è uno di quelli che mostra la particolarità di avere due nomi: RUN e STOP. Se il tasto viene premuto da solo la funzione eseguita è quella sotto, ovvero STOP. La funzione STOP ferma l’esecuzione di un programma BASIC, ma può essere disabilitata dal programma stesso (per diversi motivi). La funzione RUN (ovvero con SHIFT premuto) cancella il programma corrente dalla memoria, carica in memoria il primo programma presente nel disco.

**TASTI FRECCIA**: da non confondere con i tasti cursore (che sono grigi), i due tasti freccia sono bianchi e sono solo due: sinistra (←) e su (↑) e non muovono il cursore. Il tasto ← è l’equivalente del comando SAVE e il tasto ↑ è l’equivalente dei comandi LOAD”*” e RUN, oltre che l’operatore algebrico elevamento a potenza.

**CLR HOME**: è uno di quelli che mostra la particolarità di avere due nomi: CLR e HOME. Se il tasto viene premuto da solo la funzione eseguita è quella sotto, ovvero HOME. La funzione HOME porta il cursore sull’angolo in alto a sinistra dello schermo. La funzione CLR (ovvero con SHIFT premuto) pulisce lo schermo e porta il cursore sull’angolo in alto a sinistra.

**INST DEL**: è uno di quelli che mostra la particolarità di avere due nomi: INST e DEL. Se il tasto viene premuto da solo la funzione eseguita è quella sotto, ovvero DEL. La funzione DEL cancella il carattere corrente e porta tutti i caratteri successivi indietro. La funzione INST (ovvero con SHIFT premuto) inserisce uno spazio sulla posizione corrente e porta tutti i caratteri successivi avanti.

**RESTORE**: da solo non fa niente. Se tenuto premuto per un po’ quando viene rilasciato fa accedere al Freezer Menu. Se premuto in combinazione con il tasto RUN STOP pulisce lo schermo, riporta i colori di bordo, sfondo e carattere a blu, blu e bianco (ovvero quelli predefiniti) senza cancellare il listato in memoria o il valore nelle variabili, ma questa funzione può essere disabilitata dal programma stesso (per diversi motivi).

**RETURN**: niente altro che il tasto invio. 

**CTRL**: abbreviazione di ConTRoL, è un tasto modificatore. Fa parte delle combinazioni di tasti.

**SHIFT LOCK**: questo tasto funziona come un interruttore acceso e spento (infatti ha un led che indica se la funzione è attiva e a differenza degli altri tasti fa CLACCHETE) e quando è attivo è come tenere premuto il tasto SHIFT.

**MEGA**: è un tasto modificatore. Fa parte delle combinazioni di tasti.

**SHIFT** (tutti e due i tasti): è un tasto modificatore. Fa parte delle combinazioni di tasti.

**BARRA SPAZIO**:** **niente altro che la barra spazio. 

**TASTI CARATTERE**: (prima fila dalla ← alla £, seconda fila dalla Q alla ↑, terza fila dalla A all’=, quarta fila dalla Z alla 7): questi tasti hanno dei simboli in nero stampigliati sulla sommità del tasto e dei simboli in grigio stampigliati sul fronte del tasto. Ed esempio il tasto A ha stampigliato in nero A sulla sommità del tasto e ⎾ ♠︎ stampigliati in grigio sul fronte del tasto. 

Non ho trovato una infografica decente della tastiera del Mega65, ma ripropongo una immagine dalla documentazione di VICE che contiene esattamente i simboli grafici della tastiera del Mega65. Questi simboli infatti sono invariati dal Commodore PET fino a quello che era il prototipo del Commodore 65, abbandonati poi con i compute Commodore a 16 bit (ovvero gli Amiga):

![](img/la-pastiera/04.jpg)

Di seguito i codici [PETSCII](https://style64.org/petscii/) dei caratteri ottenibili in ordine dalla prima fila, con i modificatori **MEGA** e **SHIFT**:

| ← | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 0 | + | – | £ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 96 | | | | | | | | | 41 | 48 | 166 | 124 | 168 |
| 95 | 33 | 34 | 35 | 36 | 37 | 38 | 39 | 40 | 41 | 48 | 219 | 221 | 169 |
| Q | W | E | R | T | Y | U | I | O | P | @ | * | ↑ | |
| 171 | 179 | 177 | 178 | 163 | 183 | 184 | 162 | 185 | 175 | 164 | 223 | 126 | |
| 113 | 119 | 197 | 114 | 116 | 121 | 117 | 105 | 111 | 112 | 186 | 192 | 126 | |
| A | S | D | F | G | H | J | K | L | : | , | = | | |
| 176 | 174 | 172 | 187 | 165 | 180 | 181 | 161 | 182 | 219 | 221 | 95 | | |
| 193 | 211 | 196 | 198 | 199 | 200 | 202 | 203 | 204 | 91 | 92 | 61 | | |
| Z | X | C | V | B | N | M | , | . | / | | | | |
| 173 | 189 | 188 | 190 | 191 | 170 | 167 | 126 | 124 | 92 | | | | |
| 218 | 216 | 195 | 214 | 194 | 206 | 205 | 60 | 62 | 63 | | | | |

Una volta esplorati tutti i tasti, come visto nella tabella sopra, ci sono delle sequenze escape e dei tasti modificatori che hanno delle funzioni speciali e che non visualizzano nessun carattere grafico. Queste non sono incluse nella tabella sopra, che mostra solo i simboli grafici.

Le sequenze escape sono delle funzioni che vengono richiamate premendo il tasto ESC e rilasciandolo e poi premendo un tasto immediatamente dopo (indicato come ESC,A). Le combinazioni di tasti invece si richiamano premendo e tenendo premuto un tasto modificatore (ALT, CTRL, MEGA o SHIFT) e un altro tasto.

In alcuni articoli e documentazione questi elenchi sono ordinati per tasti escape o modificatori, in altre per funzione. Io preferisco includere un elenco in base alla funzione svolta.

**COMBINAZIONI DI TASTI**

Come già spiegato quindi esistono cinque tipi di combinazioni di tasti:

**ESCAPE SEQUENCES**: indicate con ESC,<TASTO> dove prima si preme ESC e poi si preme un secondo tasto.

**CONTROL CODES**: indicate con CTRL+<TASTO> dove prima si preme e tiene premuto CTRL e poi si preme un secondo tasto.

**SHIFT CODES**: indicate con SHIFT+<TASTO> dove prima si preme e tiene premuto SHIFT e poi si preme un secondo tasto.

**ALT CODES**: indicate con ALT+<TASTO> dove prima si preme e tiene premuto ALT e poi si preme un secondo tasto.

**MEGA CODES**: indicate con MEGA+<TASTO> dove prima si preme e tiene premuto MEGA e poi si preme un secondo tasto.

In aggiunta di cono dei tasti che se tenuti premuti **prima di accendere il Mega65** permettono di accedere alle funzioni base della macchina (che sono e verranno spiegate in altri post).

**SCHERMO**

 
 
 

ESC,4 -----------> passa a 40 colonne e 25 righe e ripulisce lo schermoESC,8 -----------> passa a 80 colonne e 25 righe e ripulisce lo schermoESC,5 -----------> passa a 80 colonne e 50 righe e ripulisce lo schermoESC,X -----------> passa da 40x25 a 80x25 e viceversa come F1ESC,@ -----------> pulisce lo schermo dalla posizione correnteSHIFT+CLR HOME --> pulisce lo schermoRUN STOP+RESTORE > pulisce lo schermo e reimposta i colori predefiniti
 
 

**SUONI**
* CTRL+G ---> suona una campanella
* ESC,G ----> abilita la campanella
* ESC,H ----> disabilita la campanella

**COLORI**

Come ormai è noto, Mega65 ha una palette di 32 colori, 16 sono quelli del Commodore 64 (palette Color A, quella predefinita) e gli altri una seconda palette Color B. I primi 8 si ottengono con CTRL (colonna C) e i secondi con MEGA (colonna M). 

La colonna RGB indica la composizione del colore con i tre parametri rosso (R), verde (G) e blu (B) ma è qui indicato solo solo come riferimento cromatico.

Per poter scrivere con il carattere nero si digita semplicemente CTRL+1. Se si vuole il colore “Guru Meditation” prima di premere CTRL+1 si preme CTRL+A oppure la sequenza escape ESC e S.

Infine la colonna ## contiene i numeri di riferimento che si usano con le istruzioni e i comandi BASIC. Ad esempio il comando BACKGROUND 0 imposta lo sfondo nero, mentre quello BORDER 25 imposta il bordo con un colore azzurro cielo.

Nelle colonne Color A e B e nelle colonne PET ci sono i codici corrispondenti da usare con la funzione CHR$ insieme al comando PRINT (che verrà vista in seguito).

 
 
 

CTRL+D ---> passa alla palette Color AESC,U ----> passa alla palette Color ACTRL+A ---> passa alla palette Color BESC,S ----> passa alla palette Color BCTRL+x ---> cambia il colore del carattere (vedi il numero a colonna C)MEGA+x ---> cambia il colore del carattere (vedi il numero a colonna M)+-----+----+-----+---+---------------------+----+-----+-----------------+| PET | ## | RGB | C | Color A CHR$(4) | ## | RGB | Color B CHR$(1) |+-----+----+-----+---+---------------------+----+-----+-----------------+| 144 | 0 | 000 | 1 | Nero (Blk) | 16 | E00 | Guru Meditation || 5 | 1 | FFF | 2 | Bianco (Wht) | 17 | F50 | Rambutan || 28 | 2 | F00 | 3 | Red (Red) | 18 | FB0 | Carrot || 159 | 3 | 0FF | 4 | Ciano (Cyn) | 19 | EE0 | Lemon Tart || 156 | 4 | F0F | 5 | Viola (Pur) | 20 | 7F0 | Pandan || 30 | 5 | 0F0 | 6 | Verde (Grn) | 21 | 6E6 | Seasick Green || 31 | 6 | 00F | 7 | Blu (Blu) | 22 | 0E3 | Soylent Green || 158 | 7 | FF0 | 8 | Giallo (Yel) | 23 | 0F9 | Slimer Green |+-----+----+-----+---+---------------------+----+-----+-----------------+| PET | ## | RGB | M | Color A CHR$(4) | ## | RGB | Color B CHR$(1) |+-----+----+-----+---+---------------------+----+-----+-----------------+| 129 | 8 | F60 | 1 | Arancione (Orng) | 24 | 0DD | The Other Cyan || 149 | 9 | A40 | 2 | Marrone (Brn) | 25 | 09F | Sea Sky || 150 | 10 | F77 | 3 | Rosa (L Red) | 26 | 03F | Smurf Blue || 151 | 11 | 555 | 4 | Carbone (D Gry) | 27 | 00E | Screen of Death || 152 | 12 | 888 | 5 | Acciaio (M Gry) | 28 | 70F | Plum Sauce || 153 | 13 | 9F9 | 6 | Acquamarina (L Grn) | 29 | C0F | Sour Grape || 154 | 14 | 99F | 7 | Azzurro (L Blu) | 30 | F0B | Bubblegum || 155 | 15 | BBB | 8 | Argento (L Gry) | 31 | F36 | Hot Tamales |+-----+----+-----+---+---------------------+----+-----+-----------------+
 
 

Riepilogo: come si legge questa tabella? Faccio qualche esempio…

Se voglio impostare lo sfondo nero digiterò BACKGROUND 0, se voglio impostare lo sfondo color gomma da masticare digiterò BACKGROUND 30 (ovvero utilizzerò i codici nelle colonne ##). La stessa cosa farò con il bordo (BORDER) o il colore dei caratteri (COLOR o FOREGROUND).

Il colore nero per i caratteri posso anche impostarlo con il comando/istruzione PRINTCHR$(4);CHR$(147); (ovvero palette A codice PETSCII che corrisponde al nero). Se volessi impostare il colore Rambutan per i caratteri utilizzerò PRINTCHR$(1);CHR$(5); (ovvero palette B e codice PETSCII del bianco).

Infine se voglio usare le combinazioni di tasti devo prima assicurarmi di essere nella palette A o B con le combinazioni CTRL+D oppure ESC,U per la palette A e CTRL+A oppure ESC,S per la palette B e poi la combinazione CTRL+<da 1 a 8> e MEGA+<da 1 a 8> per selezionare uno dei colori dell colonne Color A o Color B.

**CARATTERI**

 
 
 

INST DEL ---------> cancella (DEL) il carattere a sinistra come F13SHIFT+INST DEL ---> inserisce (INST) un carattere a destrta come F14CTRL+9 -----------> accende il Reverse Mode per i caratteriCTRL+R -----------> accende il Reverse Mode per i caratteriCTRL+0 -----------> spegne il Reverse Mode per i caratteriCTRL+E -----------> imposta il colore di default per i caratteriSHIFT+GRAFICI ----> scrive il simbolo grafico sulla destra del tastoMEGA+GRAFICI -----> scrive il simbolo grafico sulla sinistra del tastoSHIFT+MEGA -------> da maiuscolo/grafici a minuscolo/maiuscoloCTRL+N -----------> da maiuscolo/grafici a minuscolo/maiuscoloCTRL+K -----------> blocca da maiuscolo/grafici a minuscolo/maiuscoloCTRL+L -----------> sbloccada maiuscolo/grafici a minuscolo/maiuscoloCTRL+B -----------> accende l'Underline ModeCTRL+O -----------> accende il Flashing Mode"... -------------> entra nel Quote Mode..." -------------> esce del Quote ModeESC,O ------------> esce dal Quote, Flashing, Reverse e Underline ModeESC,I ------------> inserisce una linea e sposta le rimanenti sottoESC,D ------------> cancella la linea e sposta in alto il restoESC,P ------------> cancella i caratteri fino all'inizio della lineaESC,Q ------------> cancella i caratteri fino alla fine della lineaESC,A ------------> modalità inserimentoESC,C ------------> modalità sovrascritturaESC,E ------------> cursore fissoESC,F ------------> cursore lampeggiante
 
 

**CARATTERI ASCII ADDIZIONALI**

Questi caratteri che fanno parte della tabella [ASCII](https://www.google.com/url?sa=t&source=web&rct=j&opi=89978449&url=https://it.wikipedia.org/wiki/ASCII&ved=2ahUKEwictYK3sPKSAxXGh_0HHdMPC-IQFnoECB8QAQ&usg=AOvVaw3MvXlAYsXVGD1A3RZJOsQj) stampigliati in grigio sul fronte di alcuni testi sono ottenibili cambiando FONT e utilizzando le combinazioni di tasti che seguono in modalità minuscolo/maiuscolo.

Quindi, innanzitutto bisogna scegliere una font A o B digitando uno dei comandi diretti seguenti (la font C è quella predefinita):

 
 
 

FONT A ---> ASCII sans serifFONT B ---> ASCII serifFONT C ---> PETSCII
 
 

Subito dopo si preme la combinazione di tasti MEGA+SHIFT per passare al minuscolo/maiuscolo e poi si possono ottenere i caratteri che seguono:

 
 
 

MEGA+← ---> ` (backtick)MEGA+, ---> ~ (tilde)MEGA+. ---> | (pipe)MEGA+/ ---> \ (backslash)MEGA+: ---> { (left curly bracket)MEGA+; ---> } (right curly bracket)MEGA+= ---> _ (underscore) come ←
 
 

**SCORRIMENTO**

 
 
 

ESC,W ----------> scorre lo schermo di una riga verso l'altoESC,V ----------> scorre lo schermo di una riga verso il bassoESC,L ----------> abilita lo scorrimento dello schermoESC,M ----------> disabilita lo soccrimento dello schermo, se scorre in basso dopo l'ultima linea ricomincia dalla prima, se scorre in alto si blocca alla prima linea.ESC,N ----------> abilita il Line PushingESC,R ----------> diabilita il Line PushingCTRL+V ---------> scorre il listato verso l'alto come F11CTRL+P ---------> scorre il listato verso il basso come F9CTRL+S ---------> come a NO SCROLL, per riprendere qualsiasi tastoCTRL+Z ---------> tabulazione a sinistraCTRL+I ---------> tabulazione a destraCTRL+X ---------> imposta la tabulazioneESC,Y ----------> imposta la tabulazione a 8 spaziESC,Z ----------> disabilita la tabulazione, porta il TAB a fine lineaCTRL+Q ---------> equivalente a cursore giùCTRL+J ---------> equivalente a cursore giù alla fine di linea doppiaCTRL+: ---------> equivalente a ESCCTRL+; ---------> equivalente a cursore destraCTRL+T ---------> equivalente a DELCTRL+M ---------> equivalente a RETURNCTRL+U ---------> muove indietro il cursore di una parola come F5CTRL+W ---------> muove avanti il cursore di una parola come F7ESC,J ----------> sposta il cursore a inizio lineaESC,K ----------> sposta il cursore all'ultimo carattere della lineaESC,↑ ----------> salva la posizione del cursoreESC,← ----------> torna all'ultima posizione del cursore salvataCLR HOME -------> posiziona ilo cursore in alto a sinistraESC,CLR HOME ---> torna alla posizione precedente dopo premuto HOME
 
 

**ALTRE COMBINAZIONI**

 
 
 

RESTORE --------------> tenerlo premuto per un po' equivale al comando FREEZERSHIFT+RUN STOP -------> carica il primo programma su disco e lo esegueCAPS LOCK ------------> tenere il tasto premuto per il turbo a 40MHzRUN STOP+POWER ON ----> avvia il Machine Code MonitorMEGA+POWER ON --------> avvia il C64 ModeALT+POWER ON ---------> avvia l’Utility ModeNO SCROLL+POWER ON ---> avvia la lista dei coreMEGA+TAB -------------> entra e esce dal Matrix Mode DebuggerCTRL+* ---------------> entra e esce dal Matrix Mode Debugger
 
 

Una chicca finale: come è venuto fuori il simbolo del tasto Mega (che ricordo essere l’acronimo di Museum of Electronic Games & Art)? Ecco qui:

![](img/la-pastiera/05.jpg)
