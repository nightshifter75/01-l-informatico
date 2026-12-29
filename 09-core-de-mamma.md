# Core de mamma

![](img/core-de-mamma/01.jpeg)

Nel precedente post ho elencato le risorse e le istruzioni per aggiornare il core Mega65 e installare quello che secondo me è il più utile: il Commodore 64.

Una **FPGA** (*Field-Programmable Gate Array*) è un **chip che può essere “configurato” per diventare quasi qualsiasi circuito digitale**. In parole semplici: un processore normale (tipo Intel o ARM) è **già progettato in fabbrica** e fa sempre quello. Una FPGA invece è come una **scatola di LEGO elettronici**: si possono collegare i “mattoncini logici” dentro al chip per costruire una CPU, un chip audio, un chip video, ecc…

Quando si accende un dispositivo come il [MiSTer](https://mister-devel.github.io/MkDocs_MiSTer/) o il Mega65, la FPGA viene “caricata” con una configurazione che la trasforma nell’hardware del C64 o del Mega65 o dello ZX Spectrum, o Coin-Op Arcade e altri. Non è emulazione software. È ricostruzione hardware a livello logico.

Il core del C64 non è la stessa cosa della modalità Commodore 64 del Mega65, quella che si avvia digitando **GO 64**. Con il core C64, il Mega65 viene completamente trasformato in un vero Commodore 64, senza alcuna funzione del C65 o del MEGA65. L’obiettivo è garantire la massima compatibilità possibile con il software del C64. La versione attuale supporta display e timing PAL, un’unità simulata **C1541** compatibile con file D64 e i joystick.

Il core C64 utilizza una configurazione video indipendente da quella del MEGA65. Supporta solo la modalità PAL e, di default, utilizza HDMI con audio. Se il monitor DVI non supporta l’audio, può essere necessario collegare temporaneamente un monitor VGA per modificare le impostazioni. In alternativa, le impostazioni possono essere regolate anche senza vedere lo schermo. Durante l’esecuzione del core C64, il tasto HELP apre il menu; scorrendo fino alle opzioni video e premendo RETURN, queste vengono abilitate secondo necessità.

Ed è qui che viene il bello!

![](img/core-de-mamma/02.jpeg)

![](img/core-de-mamma/03.jpeg)

![](img/core-de-mamma/04.jpeg)

![](img/core-de-mamma/05.jpeg)
