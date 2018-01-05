Build

Si può rilasciare una versione di produzione dell’applicazione con il comando

ciffi build

o

npm run build

Il comando build prende l’ambiente di default dal file .ciffisettings, ma è possibile passarlo dinamicamente

ciffi build:env

o

npm run build env

Appena eseguito, viene cancellata e ricreata la cartella di destinazione.
Successivamente vengono eseguite le seguenti operazioni:

•	concatena i file .scss  e successivamente li processa con autoprefixer e clencss tramite postcss
•	genera il file di configurazione javascript relativo all’ambiente definito
•	controlla la sintassi, concatena  e minifica i file javascript
•	crea i relativi file .map per css e js così da facilitare il debug
•	copia gli assets statici nella cartella di destinazione
•	riporta nel terminale eventuali errori di sintassi o compilazione
