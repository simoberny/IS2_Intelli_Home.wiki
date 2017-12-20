<h1>Wiki progetto di Ingegneria del software 2</h1>
<h2>Prima Release</h2>
<h4><a href="https://intelli-home.herokuapp.com/" target="_blank">Front End dimostrativo su Heroku</a></h4>
Front-end del sito funzionante senza libreria GPIO per Raspberry. Ovviamente tutta la parte di azionamento domotico è assente. Si possono in ogni caso impartire i comandi all'assistente e osservare la corretta elaborazione dell'eventuale richiesta. 
<h5>API utilizzate:</h5>
<ul>
<li>Dialogflow</li>
<li>Bing Voice Recognition</li>
<li>Socket.io</li>
<li>Weather Underground</li>
</ul>

<hr>

<h2>Presentazione progetto</h2>
<h3><a id="user-content-gruppo" class="anchor" href="https://github.com/simoberny/IS2_Intelli_Home/wiki/Progetto#gruppo"></a>Gruppo:</h3>
<ul>
<li>Simone Bernab&egrave; 181046</li>
<li>Matteo Dalponte 181390</li>
<li>Andrea Filippi 181598</li>
<li>Donato Pellegrino 180306</li>
</ul>
<h3><a id="user-content-progetto-scelto" class="anchor" href="https://github.com/simoberny/IS2_Intelli_Home/wiki/Progetto#progetto-scelto"></a>Progetto scelto:</h3>
<p>Progetto di gestione per una casa domotica</p>
<blockquote>
<p>API utilizzate: API.ai</p>
</blockquote>
<h3><a id="user-content-mockup" class="anchor" href="https://github.com/simoberny/IS2_Intelli_Home/wiki/Progetto#mockup"></a>Mockup</h3>
<p><img src="https://camo.githubusercontent.com/f3bab2c8b6248c4c8e682fcf99129b87ab4eb00a/68747470733a2f2f692e696d6775722e636f6d2f6b4a4f356c37432e6a7067" alt="Mockup" data-canonical-src="https://i.imgur.com/kJO5l7C.jpg" /></p>
<h3><a id="user-content-preview-live" class="anchor" href="https://github.com/simoberny/IS2_Intelli_Home/wiki/Progetto#preview-live"></a>Preview live</h3>
<p><img src="https://camo.githubusercontent.com/e91694f0a38a93cbf0b92a0daf74c793ecafa185/68747470733a2f2f692e696d6775722e636f6d2f4f4846684579502e676966" alt="GifMockup" data-canonical-src="https://i.imgur.com/OHFhEyP.gif" /></p>
<h3><a id="user-content-a-chi-&egrave;-destinato" class="anchor" href="https://github.com/simoberny/IS2_Intelli_Home/wiki/Progetto#a-chi-%C3%A8-destinato"></a>A chi &egrave; destinato:</h3>
<p>Il sistema &egrave; destinato a tutte le utenze che hanno bisogno di controllare virtualmente e da un unica postazione tutti gli attuatori della propria abitazione, ovunque la persona si trovi utilizzando semplicemente uno smartphone o un tablet.</p>
<p>l'obiettivo consiste nel rendere l'abitazione inteliggente in modo da farla adattare alle abitudini di chi la abita.</p>
<p>L'utente potr&agrave; impartire comandi la cui esecuzione &egrave; immediata, oppure chiedere che una determinata azione venga eseguita in momenti ed in condizioni precise.</p>
<p>esempi di comandi intelligenti nel Mockup</p>
<h3><a id="user-content-plan-presentation" class="anchor" href="https://github.com/simoberny/IS2_Intelli_Home/wiki/Progetto#plan-presentation"></a>Plan Presentation</h3>
<p>La parte software si pu&ograve; dividere concettualmente in diversi blocchi funzionali:</p>
<ul>
<li>
<h4><a id="user-content-front-end-per-gli-input-e-la-visualizzazione-degli-stati-della-casa-da-realizzare-con-html-css-e-node-js-" class="anchor" href="https://github.com/simoberny/IS2_Intelli_Home/wiki/Progetto#front-end-per-gli-input-e-la-visualizzazione-degli-stati-della-casa-da-realizzare-con-html-css-e-node-js-"></a>FRONT-END per gli input e la visualizzazione degli stati della casa (da realizzare con HTML CSS e JS) :</h4>
<ul><li>Pulsanti per azioni dirette su attuatori e visualizzazione stati</li><li>Box di messaggistica</li><li>Pulsante di input vocali (API.ai)</li></ul>   
</li>
<li>
<h4><a id="user-content-elaborazione-input-e-risposte-allutente-apiai-su-node-js" class="anchor" href="https://github.com/simoberny/IS2_Intelli_Home/wiki/Progetto#elaborazione-input-e-risposte-allutente-apiai-su-node-js"></a>ELABORAZIONE INPUT e RISPOSTE ALL&rsquo;UTENTE (api.ai su node js):</h4>
<p>tramite api di machine learning su testo (API.ai) gli input di messaggistica e gli input vocali vengono rielaborati per ottenere comandi interpretabili da codice backend come azioni fisiche su attuatori. API.ai dovr&agrave; inoltre rispondere agli input per poter dialogare con l&rsquo;utente.</p>
</li>
<li>
<h4><a id="user-content-output-node-js--libreria-database-e-libreria-controllo-gpio-raspberry" class="anchor" href="https://github.com/simoberny/IS2_Intelli_Home/wiki/Progetto#output-node-js--libreria-database-e-libreria-controllo-gpio-raspberry"></a>OUTPUT (node js, libreria database e libreria controllo GPIO raspberry):</h4>
<p>il software di backend dovr&agrave; gestire il database contenente i dispositivi da controllare presenti nella casa e gli stati degli stessi. Inoltre dovr&agrave; controllare gli output fisici della scheda raspberry.</p>
</li>
</ul>
<p>Il codice generato, il server node js e tutti i programmi di corredo (es database) verranno eseguiti sulla board raspberry che funzioner&agrave; come server e controller&agrave; I/O su GPIO.</p>
<p><span style="font-weight: 400;">&nbsp;</span></p>
<h3>User stories</h3>

<p><span style="font-weight: 400;">Il lavoro &egrave; stato per ora suddiviso in due release per permettere un feedback immediato, per la seconda release sono solo state raccolte alcune informazioni su quali potrebbero essere le feature desiderate dal cliente ma non necessarie per la prima demo.</span></p>
<p>&nbsp;</p>
<p><strong>Prima release</strong></p>
<table style="width: 1042px;">
<tbody>
<tr style="height: 57px;">
<td style="height: 57px; width: 42.5057px;">
<p><span style="font-weight: 400;">Chi</span></p>
</td>
<td style="height: 57px; width: 165.494px;">
<p><span style="font-weight: 400;">Funzionalit&agrave;</span></p>
</td>
<td style="height: 57px; width: 754px;">
<p><span style="font-weight: 400;">Descrizione</span></p>
</td>
<td style="height: 57px; width: 61px;">
<p><span style="font-weight: 400;">Importanza</span></p>
<p><span style="font-weight: 400;">(1/10)</span></p>
</td>
</tr>
<tr style="height: 121px;">
<td style="height: 121px; width: 42.5057px;">
<p><span style="font-weight: 400;">Utente</span></p>
</td>
<td style="height: 121px; width: 165.494px;">
<p><span style="font-weight: 400;">Comando attuatori casa tramite gui</span></p>
</td>
<td style="height: 121px; width: 754px;">
<p><span style="font-weight: 400;">Possibilit&agrave; di comandare e visualizzare lo stato attuale degli attuatori presenti nella casa intelligente, senza aiuti ma attraverso dei semplici comandi</span></p>
<p><span style="font-weight: 400;">Esempio:</span></p>
<ul>
<li style="font-weight: 400;"><span style="font-weight: 400;">on/off</span></li>
<li style="font-weight: 400;"><span style="font-weight: 400;">slider</span></li>
<li style="font-weight: 400;"><span style="font-weight: 400;">campiTestuali</span></li>
</ul>
</td>
<td style="height: 121px; width: 61px;">
<p><span style="font-weight: 400;">8</span></p>
</td>
</tr>
<tr style="height: 94px;">
<td style="height: 94px; width: 42.5057px;">
<p><span style="font-weight: 400;">Utente</span></p>
</td>
<td style="height: 94px; width: 165.494px;">
<p><span style="font-weight: 400;">Impostazione eventi temporizzati</span></p>
</td>
<td style="height: 94px; width: 754px;">
<p><span style="font-weight: 400;">Impostare azioni future. </span></p>
<p><span style="font-weight: 400;">Esempio:</span></p>
<ul>
<li style="font-weight: 400;"><span style="font-weight: 400;">eventi in programma (accensione &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;riscaldamento, forno ecc.) </span></li>
<li style="font-weight: 400;"><span style="font-weight: 400;">Avvio scenari (accensione luci, apertura tapparelle, e radio per sveglia )</span></li>
</ul>
</td>
<td style="height: 94px; width: 61px;">
<p><span style="font-weight: 400;">3 </span></p>
</td>
</tr>
<tr style="height: 94px;">
<td style="height: 94px; width: 42.5057px;">
<p><span style="font-weight: 400;">Utente</span></p>
</td>
<td style="height: 94px; width: 165.494px;">
<p><span style="font-weight: 400;">Comandi testuali</span></p>
</td>
<td style="height: 94px; width: 754px;">
<p><span style="font-weight: 400;">Possibilità da parte dell'utente di impartire comandi testuali alla casa per comandare gli attuatori della casa</span></p>
</td>
<td style="height: 94px; width: 61px;">
<p><span style="font-weight: 400;">4</span></p>
</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<p><strong>Seconda release</strong></p>
<table style="width: 1040px;">
<tbody>

<tr style="height: 57px;">
<td style="width: 41.5114px;">
<p><span style="font-weight: 400;">Chi</span></p>
</td>
<td style="width: 161.489px;">
<p><span style="font-weight: 400;">Funzionalit&agrave;</span></p>
</td>
<td style="width: 755px;">
<p><span style="font-weight: 400;">Descrizione</span></p>
</td>
<td style="width: 63px;">
<p><span style="font-weight: 400;">Importanza</span></p>
<p><span style="font-weight: 400;">(1/10)</span></p>
</td>
</tr>
<tr>
<td style="width: 41.5114px;">
<p><span style="font-weight: 400;">Utente</span></p>
</td>
<td style="width: 161.489px;">
<p><span style="font-weight: 400;">Meteo</span></p>
</td>
<td style="width: 755px;">
<p><span style="font-weight: 400;">Info automatiche / su richiesta sul meteo locale</span></p>
<p><span style="font-weight: 400;">Esempio:</span></p>
<ul>
<li style="font-weight: 400;"><span style="font-weight: 400;">U: &ldquo;oggi piove?&rdquo;</span></li>
<li style="font-weight: 400;"><span style="font-weight: 400;">S: &ldquo;buongiorno, oggi &egrave; previsto sole a trento&rdquo;</span></li>
</ul>
</td>
<td style="width: 63px;">
<p><span style="font-weight: 400;">5</span></p>
</td>
</tr>
<tr>
<td style="width: 41.5114px;">
<p><span style="font-weight: 400;">Utente</span></p>
</td>
<td style="width: 161.489px;">
<p><span style="font-weight: 400;">Ordinare oggetti online</span></p>
</td>
<td style="width: 755px;">
<p><span style="font-weight: 400;">Possibilit&agrave; di utilizzare e-commerce dall&rsquo; applicazione</span></p>
<p><span style="font-weight: 400;">Esempio:</span></p>
<ul>
<li style="font-weight: 400;"><span style="font-weight: 400;">Ordinare su Amazon oggetti</span></li>
<li style="font-weight: 400;"><span style="font-weight: 400;">Ordinare la cena</span></li>
</ul>
</td>
<td style="width: 63px;">
<p><span style="font-weight: 400;">2</span></p>
</td>
</tr>
<tr style="height: 121.42px;">
<td style="height: 121.42px; width: 42.5057px;">
<p><span style="font-weight: 400;">Utente</span></p>
</td>
<td style="height: 121.42px; width: 165.494px;">
<p><span style="font-weight: 400;">Riconoscimento vocale</span></p>
</td>
<td style="height: 121.42px; width: 754px;">
<p><span style="font-weight: 400;">Possibilit&agrave; di avere una conversazione intelligente capace di interagire con l&rsquo; utente per confermare o eventualmente chiedere ulteriori informazioni utili</span></p>
<p><span style="font-weight: 400;">Esempio:</span></p>
<ul>
<li style="font-weight: 400;"><span style="font-weight: 400;">Accensione luce</span></li>
<li style="font-weight: 400;"><span style="font-weight: 400;">Impostazione sveglia</span></li>
<li style="font-weight: 400;"><span style="font-weight: 400;">Avvio radio</span></li>
</ul>
</td>
<td style="height: 121.42px; width: 61px;">
<p><span style="font-weight: 400;">3</span></p>
</td>
</tr>

</tbody>
</table>

<h1>Organizzazione</h1>
<h4>Strategie di branch</h4>
Ogni feature/ issue viene gestita su un branch separato. 

<h4>Comunicazione</h4>
Per una maggiore flessibilità e comodità utilizzeremo un gruppo telegram fra noi utilizzando eventuali hashtag per differenziare argomenti trattati in parallelo. Inoltre per la ripartizione del lavoro e delle feature da creare useremo Waffle 
<a href="https://waffle.io/simoberny/IS2_Intelli_Home">https://waffle.io/simoberny/IS2_Intelli_Home</a>

<h4>Chi fa cosa:</h4>
Inizialmente tutto il gruppo sarà impegnato nel far funzionare le api, poi organizzeremo un meeting per organizzare la divisione del lavoro

<h1>Contributi</h1>

Il lavoro svolto finora per la creazione del materiale  è stato svolto da tutti i membri in egual modo.
