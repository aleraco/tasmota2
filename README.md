Personal Home Cinema

Interfaccia web per il controllo remoto dell’alimentazione del Raspberry Pi che ospita Jellyfin.

L’obiettivo è poter accendere o spegnere il sistema multimediale da una semplice pagina web, senza dover lasciare il Raspberry Pi sempre acceso.

Il dispositivo Tasmota rimane invece alimentato e raggiungibile in rete, consentendo di comandare l’alimentazione del Raspberry anche quando quest’ultimo è spento.

Funzionalità implementate

* Autenticazione: schermata di accesso con verifica della chiave tramite hash SHA-256.
* Connessione MQTT: comunicazione con HiveMQ Cloud attraverso WebSocket sicuro (WSS).
* Monitoraggio: rilevamento dello stato del dispositivo Tasmota attraverso i messaggi MQTT.
* Accensione: comando Power ON per alimentare il Raspberry Pi.
* Spegnimento forzato: comando Power OFF protetto da doppia pressione.
* Spegnimento ordinato: invio del comando SHUTDOWN al Raspberry Pi attraverso MQTT.
* Countdown: conto alla rovescia di 15 secondi durante la procedura di spegnimento.

Architettura

Il sistema separa il controllo dell’alimentazione dal server multimediale.

1. Il pannello web comunica con il broker MQTT.
2. Tasmota riceve i comandi e gestisce l’alimentazione.
3. Il Raspberry Pi esegue Jellyfin.
4. Un componente MQTT sul Raspberry Pi gestisce la richiesta di spegnimento ordinato.

In questo modo il Raspberry Pi non deve rimanere sempre acceso per rendere disponibile il sistema di controllo.

Tecnologie utilizzate

* Raspberry Pi 4
* Jellyfin
* Tasmota
* MQTT
* HiveMQ Cloud
* HTML5
* JavaScript
* Bootstrap 5
* CryptoJS

Sicurezza

Il progetto utilizza una schermata di autenticazione e una connessione MQTT protetta tramite TLS.

Stato del progetto

Il pannello web è implementato. Il funzionamento completo dello spegnimento ordinato richiede anche il componente MQTT lato Raspberry Pi.

Il countdown visualizzato dall’interfaccia non costituisce una verifica indipendente dell’avvenuto spegnimento.
