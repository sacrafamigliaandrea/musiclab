# MusicLab PRO

Un’app del Laboratorio di Informatica della Scuola Sacra Famiglia · Animatore digitale Andrea Cerioli

[Apri il gioco](https://sacrafamigliaandrea.github.io/musiclab/)

Crea colonne sonore per sei scene animate. Ogni missione propone tre obiettivi musicali. Quando sono tutti verdi, avvia la prova finale e ascolta il brano fino alla fine.

## Inizia a giocare

Dalla copertina scegli **Inizia a giocare**. Tocca le caselle della griglia per far entrare o uscire uno strumento. Ogni colonna corrisponde a una battuta. Premi ▶ per ascoltare. **La chiusura o la ricarica della pagina azzera tracce, montaggio e progressi.** Prima di uscire usa Progetto → Salva progetto per scaricare una copia. Le missioni ripartono dalle basi didattiche e lo studio libero si apre con le tracce vuote.

## Crea videoclip

1. Scegli **Crea videoclip** nella copertina o **Studio libero** nella barra superiore. La galleria contiene 12 clip animate originali con suggerimenti musicali, disponibili anche offline. Filtra per Azione, Natura o Spazio. Premi ▶ per vedere una scena senza musica, poi + per sceglierla. Seleziona le clip nell’ordine desiderato e premi **Aggiungi alla timeline**. Puoi combinare le animazioni con foto e video del dispositivo. Per tornare alla selezione premi **Galleria clip**.
2. Trascina le miniature per riordinarle oppure usa le frecce. Ogni foto parte da 4 secondi. Imposta i secondi di ogni scena. Le animazioni della galleria si adattano alla durata scelta. Per i video caricati si conserva la parte iniziale fino alla durata indicata.
3. Seleziona un passaggio tra scene. Scegli taglio netto, dissolvenza, scorrimento, tendina o passaggio al nero. I passaggi usano l’ultimo fotogramma della scena precedente senza accorciare la durata complessiva.
4. Scegli una base nella libreria o costruiscila nella griglia. Il pulsante ▶ sotto il video avvia l’anteprima. La musica si ripete fino alla fine del montaggio e sostituisce le tracce audio originali.
5. Con **Progetto** salva e riapri il file .musiclab. Contiene anche i file originali completi e l’audio delle clip. La sequenza non viene salvata automaticamente. La sola base musicale senza montaggio si salva in JSON.
6. Con **Esporta** scarica il risultato in MP4 o la sola musica in MP3. Per tornare alla copertina premi il logo.

Per lavorare offline scarica index.html e aprilo nel browser. Per MP4 usa preferibilmente Chrome su computer con codifica H.264 disponibile. Il rendering avviene nel browser e richiede memoria proporzionale alla dimensione del risultato. Scegli clip brevi di cui hai i diritti di utilizzo.

## Timeline e ritmo

Con **Base di esempio** puoi cominciare subito ad ascoltare la musica. Sotto le miniature appare la forma d’onda. Tocca l’onda per spostare il cursore. Le tacche indicano i battiti, le linee più lunghe segnano l’inizio delle battute.

Trascina il bordo destro di una scena per cambiare la durata. Scegli l’aggancio a mezzo battito, un battito, una battuta oppure libero. **Allinea al ritmo** regola le durate di tutta la sequenza secondo la griglia, rispettando la lunghezza disponibile dei video. Se cambi i BPM puoi ripetere l’allineamento. Usa **Annulla** per tornare alla versione precedente.

Le bande viola indicano i passaggi tra scene. Scegli una durata da mezzo battito a quattro battiti. Una transizione può durare al massimo quanto la scena in entrata.

## Effetti e testi

Apri **Effetti e testi** sotto la scena. Nel montaggio, testi e filtri si applicano alla scena selezionata. Proporzioni e risoluzione riguardano il video intero. Il formato originale segue la prima scena.

1. Scegli proporzioni, inquadratura e dimensioni. Il lato lungo può misurare 854, 1280 o 1920 pixel.
2. Prova un filtro e un effetto. Aggiungi titolo e sottotitolo, scegliendo carattere, colore, posizione e momento di comparsa.
3. Scorri l’anteprima silenziosa e usa **Salva immagine** per creare una copertina PNG, JPG o WebP.
4. Premi **Applica alla scena** e ascolta il risultato con la musica. Scegli **Esporta** per scaricare il video MP4.

## Componenti e crediti

Le scene, il sequencer e la sintesi degli strumenti sono inclusi in index.html. Non occorre un server per elaborare audio e video.

- Campioni di percussioni da [Free Drum Samples](https://github.com/Boochi44/free-drum-samples), CC0.
- Icone [Lucide](https://lucide.dev/), licenze ISC e MIT.
- MP3 con [lamejs 1.2.1](https://registry.npmjs.org/lamejs/-/lamejs-1.2.1.tgz), LGPL 3.0.
- MP4 con [Mediabunny 1.47.0](https://registry.npmjs.org/mediabunny/-/mediabunny-1.47.0.tgz) e [@mediabunny/aac-encoder 1.47.0](https://registry.npmjs.org/@mediabunny/aac-encoder/-/aac-encoder-1.47.0.tgz), MPL 2.0. Il modulo AAC opzionale usa FFmpeg. [Sorgenti e istruzioni di compilazione](https://github.com/Vanilagy/mediabunny/tree/v1.47.0/packages/aac-encoder).

Le librerie sono sostituibili nei blocchi lame, muxer e aac di index.html. Gli ultimi due contengono i moduli JavaScript in Base64. I testi di licenza sono nel blocco licenses.
