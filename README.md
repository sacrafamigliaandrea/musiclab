# Music Lab Quest

[Apri il gioco](https://sacrafamigliaandrea.github.io/musiclab/)

Crea colonne sonore per sei scene animate. Ogni missione propone tre obiettivi musicali. Quando sono tutti verdi, avvia la prova finale e ascolta il brano fino alla fine.

## Uso in classe

- Premi ▶ per ascoltare la scena. Tocca una casella per far entrare o uscire uno strumento in quella battuta.
- Scegli un loop nella libreria per cambiare il suono di una traccia.
- Usa **Esporta** per scaricare la musica in MP3 o il filmato con la colonna sonora in MP4.
- In **Studio libero** puoi caricare una clip dal dispositivo. Durante l’esportazione la base si ripete per tutta la durata del video e sostituisce l’audio originale.
- Usa **Progetto** per salvare la musica in JSON. Le clip non sono incluse nel progetto. I progressi delle missioni rimangono nel profilo del browser se lo spazio locale è disponibile.

Per l’uso offline scarica il file index.html e aprilo in un browser. Per MP4 usa preferibilmente Chrome su computer con codifica H.264 disponibile. Il rendering avviene nel browser e richiede memoria proporzionale alla dimensione del risultato. Per lo studio libero scegli clip brevi di cui hai i diritti di utilizzo.

## Componenti e crediti

Le scene, il sequencer e la sintesi degli strumenti sono inclusi in index.html. Non occorre un server per elaborare audio e video.

- Campioni di percussioni da [Free Drum Samples](https://github.com/Boochi44/free-drum-samples), CC0.
- Icone [Lucide](https://lucide.dev/), licenze ISC e MIT.
- MP3 con [lamejs 1.2.1](https://registry.npmjs.org/lamejs/-/lamejs-1.2.1.tgz), LGPL 3.0.
- MP4 con [Mediabunny 1.47.0](https://registry.npmjs.org/mediabunny/-/mediabunny-1.47.0.tgz) e [@mediabunny/aac-encoder 1.47.0](https://registry.npmjs.org/@mediabunny/aac-encoder/-/aac-encoder-1.47.0.tgz), MPL 2.0. Il modulo AAC opzionale usa FFmpeg. [Sorgenti e istruzioni di compilazione](https://github.com/Vanilagy/mediabunny/tree/v1.47.0/packages/aac-encoder).

Le librerie sono sostituibili nei blocchi lame, muxer e aac di index.html. Gli ultimi due contengono i moduli JavaScript in Base64. I testi di licenza sono nel blocco licenses.
