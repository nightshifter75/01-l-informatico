# Il disputar de’ ‘l disco interno et esterno

![](img/disco-interno-esterno/01.jpg)

Come di usano i dischi floppy sul Mega65? 

Per onor di cronaca, il Mega65 usa le immagini disco (file con estensione .D81 per quelle a doppia densità –max 800kb– e .D65 per quelle ad alta densità –1600kb e più–) che possono essere caricate dalla scheda SD interna (d’ora in poi SD in maiuscolo) o sulla micro SD esterna (d’ora in poi sd, in minuscolo), usa i dischi floppy da 3,5 usando il drive interno (immagine a sinistra) e ha la sua porta IEC seriale (immagine a destra, la porta “tonda”) per drive esterni (quelli da 5,25 e 3,5 pollici) e la stampante ad aghi.

![](img/disco-interno-esterno/02.jpeg)

*Floppy Drive da 3,5″ Interno*

![](img/disco-interno-esterno/03.jpeg)

*Porta Seriale IEC*

Ma chi ha la precedenza?

Quando si accende il Mega65 parte il caricamento di una immagine disco che si chiama MEGA65.D81 e carica un file che si chiama AUTOBOOT.C65, che in genere è un programma BASIC. Questa immagine può stare nella sd o nella SD. In un prossimo post parlerò della procedura per creare una sd di backup della SD. Se la sd è inserita questa vince sulla SD.

È anche possibile cambiare questa impostazione. Io ad esempio ho creato un’immagine .D81 sulla sd che si chiama PROGRAMS.D81 con un programma BASIC all’interno di questa immagine che si chiama AUTOBOOT.C5 che viene caricato ogni qual volta accendo il Mega65. È sufficiente spegnere il Mega65, inserire la sd o la SD con il file immagine corretto, premere e tenere premuto ALT e accendere il Mega65. Compare questa schermata:

![](img/disco-interno-esterno/04.jpg)

Premere il tasto 1. CONFIGURE MEGA65. Compare la seguente schermata INPUT:

![](img/disco-interno-esterno/05.jpg)

Premere il tasto cursore a destra per passare alla schermata CHIPSET:

![](img/disco-interno-esterno/06.jpg)

Usare il tasto cursore giù per raggiungere la dicitura DEFAULT DISK IMAGE e digitare il nome dell’immagine disco. A quel punto premere tre volte il tasto cursore a desta e arrivare alla schermata DONE:

![](img/disco-interno-esterno/07.jpg)

Usare il tasto cursore in giù per selezionare SAVE AS DEFAULT AND EXIT e premere RETURN. Successivamente si deve spegnere e riaccendere il Mega65.

Una volta riacceso, per cambiare disco, si deve accedere al Freezer menu, premendo RESTORE per un secondo e poi lasciarlo (oppure digitare il comando FREEZER):

![](img/disco-interno-esterno/08.jpg)

In basso a destra si legge: (0) INTERNAL DRIVE (8) DEVICE #8: MEGA65.D81. Questo significa che nella SD o nella sd (dipende chi ha vinto) c’è un file MEGA65.D81. Se si preme il tasto 0 (zero) si può “montare” una immagine disco diversa.

![](img/disco-interno-esterno/09.jpg)

Le opzioni sono: nessun disco (NO DISK), un floppy inserito nel drive interno (INTERNAL 3.5″), creare una nuova immagine disco nella SD/sd di tipo .D81 o .D65 oppure selezionare una immagine disco presente nella SD/sd.

Non ho un drive esterno da 3,5″ o da 5,25″, quindi se si preme il tasto 1 non saprei cosa succede.

Una volta scelta l’immagine disco o il floppy vero si preme F3 per uscire dal Freezer menu.

A questo punto si può:

- Premere SHIFT+RUN STOP per caricare e avviare il primo programma del disco (oppure digitare LOAD”*” e poi RUN per ottenere la stessa cosa),

- digitare DIR per visualizzare la lista dei programmi sul disco montato (si può anche digitare LOAD”$” e poi LIST per ottenere la stessa cosa),

- digitare LOAD”NOMEPROGRAMMA” e premere RETURN per caricare il programma in memoria (oppure salire con i tasti cursore fino alla linea del nome del programma da caricare e digitare LOAD e premere RETURN oppure digitare semplicemente / e premere RETURN per ottenere la stessa cosa) dopodiché RUN e RETURN per lanciarlo. Inoltre se invece di digitare accanto al nome del programma si digita ⬆︎ (la freccia su accanto al tasto RESTORE non il tasto cursore in su) e si preme RETURN il programma viene caricato e lanciato direttamente.

E per uscire?

Non si esce dai programmi. Si spegne e riaccende, si preme il tasto RESET oppure si rientra nel Freezer menu e si preme F5 per resettare. Il tasto RUN STOP non funziona sempre, alcuni programmi lo bloccano per evitare dabbenaggini o riverse engineering.

Tutto chiaro?
