Installation

Installare globalmente tramite npm con il comando

npm install –g ciffi

Dopo l’installazione sarà disponibile nel terminale il comando ciffi che verrà utilizzato per eseguire le operazioni sul progetto

Consiglio di attivare l’autocomplete aggiungendo questo snippet al file .bash_profile

# ciffi completion
if [ -f /usr/local/lib/node_modules/ciffi/ciffi.bash ]; then
  . /usr/local/lib/node_modules/ciffi/ciffi.bash
fi 
