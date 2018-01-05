Development

Dopo il setup il progetto è pronto per lo sviluppo. Sempre dalla cartella di setup eseguire il comando

ciffi dev

o

npm run dev

Il comando dev esegue parallelamente più operazioni:

•	avvia il sever livereloadjs
•	concatena i file .scss e rimane in ascolto delle modifiche
•	genera il file di configurazione javascript relativo all’ambiente dev
•	tramite webpack concatena i file javascript, e controlla la sintassi con eslint
•	crea i relativi file .map per css e js così da facilitare il debug
•	copia gli assets statici nella cartella di destinazione
•	apre il browser sulla index del progetto recuperata tramite il nome del progetto in fase di setup
•	riporta nel terminale e nella console del browser eventuali errori di sintassi o compilazione
