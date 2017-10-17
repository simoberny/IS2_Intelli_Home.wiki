
***
# Wiki progetto di Ingegneria del software 2

### Gruppo:
* Simone Bernabè 181046
* Matteo Dalponte 181390
* Andrea Filippi 181598
* Donato Pellegrino 180306


### Progetto scelto: 
Progetto di gestione per una casa domotica

>API utilizzate: API.ai

### Mockup

![Mockup](https://i.imgur.com/1Pdy7Yc.jpg)

### Preview live

![GifMockup](https://i.imgur.com/OHFhEyP.gif)

### A chi è destinato:

Il sistema è destinato a tutte le utenze che hanno bisogno di controllare virtualmente e da un unica postazione tutti gli attuatori della propria abitazione, ovunque la persona si trovi utilizzando semplicemente uno smartphone o un tablet.

l'obiettivo consiste nel rendere l'abitazione inteliggente in modo da farla adattare alle abitudini di chi la abita.

L'utente potrà impartire comandi la cui esecuzione è immediata, oppure chiedere che una determinata azione venga eseguita in momenti ed in condizioni precise.

esempi di comandi intelligenti nel Mockup


### Plan Presentation

La parte software si può dividere concettualmente in diversi blocchi funzionali:

* #### FRONT-END per gli input e la visualizzazione degli stati della casa (da realizzare con html css e node js) :
    pulsanti per azioni dirette su attuatori e visulizzazione stati
    box di messaggistica
    pulsante di input vocali (API.ai)

* #### ELABORAZIONE INPUT e RISPOSTE ALL’UTENTE (api.ai su node js):
    tramite api di machine learning su testo (API.ai) gli input di messaggistica e gli input vocali vengono rielaborati    per ottenere comandi interpretabili da codice backend come azioni 	fisiche su attuatori.
     API.ai dovrà inoltre rispondere agli input per poter dialogare con l’utente.

* #### OUTPUT (node js,  libreria database e libreria controllo GPIO raspberry):
     il software di backend dovrà gestire il database contenente i dispositivi da controllare 	presenti nella casa e     gli stati degli stessi.
     Inoltre dovrà controllare gli output fisici della scheda raspberry.

Il codice generato, il server node js e tutti i programmi di corredo (es database) verranno eseguiti sulla board raspberry che funzionerà come server e controllerà I/O su GPIO.


### Users Stories

Informazioni raccolte dall’ incontro con il signor Rossi Luca in data 15/08/17 e successivamente modificate a sua richiesta la settimana successiva.
Il lavoro è stato per ora suddiviso in due release per permettere un feedback immediato, per la seconda release sono solo state raccolte alcune informazioni su quali potrebbero essere le feature desiderate dal cliente ma non necessarie per la prima demo.

![Mockup](https://i.imgur.com/GGJWAwp.jpg)

![Mockup](https://i.imgur.com/CY3J5NF.jpg)





***
