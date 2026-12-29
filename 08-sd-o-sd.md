# SD o sd?

![](img/sd-o-sd/01.jpg)

Tutti sanno che cos’è una SD card. Tutti nella vita tecnologica hanno infilato schede SD o micro SD in qualche cosa. Fra tutti i tipi di memoria di massa sono il “mezzo di trasporto” di dati che hanno stabilito un standard de facto e hanno saputo stare al passo con la tecnologia.

Ma questo post non vuole essere esaustivo di tutte le caratteristiche tecniche delle schede SD. Ha un altro scopo: informare sul fatto che il Mega65 è equipaggiato con una scheda SD di dimensioni regolari e della capacità di 16GB installata nello slot interno, e che lì è bene che rimanga. Questa scheda, come già detto nel post precedente (se non ricordo male) verrà chiamata affettuosamente SD (scritto in maiuscolo).

C’è una frase celebre, attribuita all’ingegnere Edward A. Murphy durante un esperimento su rotaia nel 1949, quando un assistente collegò male dei sensori,: “Se qualcosa può andare storto, lo farà”. Questa frase, fra le altre cose, suggerisce che sarebbe bene creare una copia di sicurezza di SD e allorché la succitata catastrofe si verifichi è altrettanto bene utilizzare questa copia per pasticciare per bene. Si prenda quindi, senza indugio ulteriore una micro SD della dimensione compresa fra 4GB e 32GB (come consigliato dal signor Dan Sanderson nella sua [Welcome Guide](https://dansanderson.com/mega65/welcome/)), la si inserisca nella feritoia nel retro del case a faccia su con la freccia rivolta verso l’interno facendo fare delicatamente uno scattino.

Quindi, a computer spento, si tiene premuto ALT e si accende. Compare quanto segue:

![](img/sd-o-sd/02.jpg)

Si preme il tasto 2: SDCARD FDISK+FORMAT UTILITY. Compare quanto segue:

![](img/sd-o-sd/03.jpg)

Il messaggio “Please select SD card to modify: 0/1” indica quale volete preparare (formattare) per l’uso.

OVVIAMENTE la scelta è 1 (External microSD slot). Va digitato a mano precisamente DELETE EVERYTHING tutto maiuscolo (usando SHIFT LOCK o CAPS LOCK) e RETURN.

Successivamente verrà chiesto se si vuole fare una copia dei dati dalla SD alla sd con il messaggio “Popolate SD card with embedded file from slot # or s to skip (#/s)?

Se si preme 0 vengono copiati i file da SD a sd. Alla fine si può spegnere, estrarre la sd e riaccendere.

Se si preme s si ha bisogno dei file dal servizio [Filehost](https://files.mega65.org/html/main.php) dove però bisogna essere registrati e accreditati (nel senso che questo codice viene fornito a tutti quelli che hanno acquistato il Mega65) con il numero che si trova su un foglio all’interno del manuale.

Nel momento in cui scrivo il file da cercare è il seguente: **MEGA65 Core Release Package (mega65r6) with ROM**. È un archivio compresso che si chiama **mega65r6-release-0.97.2-03b24c6.7z**.

Visto che c’è l’occasione scaricare anche il file **C64MEGA65-V5.2.zip** (mò perché uno è 7z e uno zip non lo so manco io) dove all’interno si trova il file **C64MEGA65-V5.2-R6.cor** che potrà essere installato come core alternativo per avviare il Mega65 come un Commodore 64 ad altissima compatibilità.

Decomprimere i succitati file nel proprio computer, inserire la sd nello stesso computer e dagli archivio decompressi copiare i file **mega65r6-20250919.07-r-0.97.2-03b24c6.cor**, **C64MEGA65-V5.2-R6.cor** e il contenuto della cartella **sdcard-files** nella sd senza fare sottocartelle.

Se si è in possesso di file immagine .D64 o .crt allora sì bisogna creare una sottocartella nella sd con il nome **c64** e copiare dentro qualche file di tipo .crt.

Se si è inoltre in possesso di file .D81 da usare con il Mega64, consiglio di copiare anche questi nella sd senza creare sottocartelle.

Spegnere il Mega65, tenere premuto il tasto NO SCROLL e accenderlo. Appare la seguente schermata:

![](img/sd-o-sd/04.jpg)

Premere CTRL+1 per modificare lo slot 1:

![](img/sd-o-sd/05.jpeg)

Premere il tasto F3 per caricare il file dalla sd:

![](img/sd-o-sd/06.jpeg)

Se il file è corretto premere RETURN:

![](img/sd-o-sd/07.jpeg)

Premere il tasto 1 per rendere il core di default e F8 (che sarebbe SHIFT+F7) per avvisare il processo di caricamento del core:

![](img/sd-o-sd/08.jpeg)

A processo terminato, premere RETURN. Ripetere la stessa procedura per il core del Commodore 64, scegliendo lo slot 2 con CTRL+2:

![](img/sd-o-sd/09.jpeg)

![](img/sd-o-sd/10.jpeg)

![](img/sd-o-sd/11.jpeg)

Alla fine ci saranno due core installati, il primo quello di Mega65 aggiornato e impostato come predefinito e il secondo core avverabile con la combinazione NO SCROLL+POWER ON e il tasto 2:

![](img/sd-o-sd/12.jpeg)

A quel punto ci si trova di fronte a un Commodore64:

![](img/sd-o-sd/13.jpeg)

Per tornare al core del Mega65 basta spegnere e riaccendere il computer.

![](img/sd-o-sd/14.jpeg)
