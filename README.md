# MusicLab PRO

Un’app del Laboratorio di Informatica della Scuola Sacra Famiglia · Animatore digitale Andrea Cerioli

[Apri il gioco](https://sacrafamigliaandrea.github.io/musiclab/)

Crea colonne sonore per sei scene animate. Ogni missione propone tre obiettivi musicali. Quando sono tutti verdi, avvia la prova finale e ascolta il brano fino alla fine.

## Scuola

Scegli **Scuola** dalla copertina oppure dalla galleria e seleziona Primaria o Secondaria di I grado. Le 16 scene propongono 32 attività di matematica, scienze, geografia, tecnologia, italiano e arte e immagine. Le attività usano 12 riprese della galleria e 4 nuove animazioni didattiche.

1. Filtra per materia e avvia la clip senza audio. Chiedi alla classe di rispondere a voce o sul quaderno.
2. Apri **Confronta la risposta** per leggere una possibile spiegazione. Le domande aperte si discutono in classe.
3. Premi **+** e **Aggiungi alla timeline**. Nella scheda della scena trovi la consegna musicale. La scheda è una guida per il lavoro e resta fuori dal filmato esportato.
4. Scegli i suoni, guarda il video con la base e spiega quale cambiamento musicale coincide con un evento visivo.

**Esempio per scienze.** Seleziona solo *Il viaggio dell’acqua* e mantieni i 16 secondi originali. Imposta 60 BPM con il pulsante della scheda. Dedica una battuta a ogni fase. Prova il piano per l’evaporazione e la batteria per la precipitazione. Un compagno può individuare a occhi chiusi quando comincia a piovere?

**Esempio per matematica.** Seleziona *Le parti di un intero* e imposta 80 BPM. Nella clip di 12 secondi ogni battuta corrisponde a un quarto. Fai spiegare alla classe perché due quarti coprono metà del cerchio. Per il confronto tra frazioni, lascia attivo un suono per le prime due battute e un altro per le due successive.

## Inizia a giocare

Dalla copertina scegli **Inizia a giocare**. Tocca le caselle della griglia per far entrare o uscire uno strumento. Ogni colonna corrisponde a una battuta. Premi ▶ per ascoltare. **La chiusura o la ricarica della pagina azzera tracce, montaggio e progressi.** Prima di uscire usa Progetto → Salva progetto per scaricare una copia. Le missioni ripartono dalle basi didattiche e lo studio libero si apre con le tracce vuote.

## Crea videoclip

1. Scegli **Crea videoclip** nella copertina o **Studio libero** nella barra superiore. La galleria contiene 12 filmati reali e 12 animazioni originali. Seleziona Filmati reali per esplorare Animali, Paesaggi, Acqua e In movimento. Seleziona Animazioni per Azione, Natura o Spazio. Puoi unire i due tipi di clip nella stessa sequenza. Premi ▶ per vedere una scena senza musica, poi + per sceglierla. Seleziona le clip nell’ordine desiderato e premi **Aggiungi alla timeline**. Puoi combinare le animazioni con foto e video del dispositivo. Per tornare alla selezione premi **Galleria clip**.
2. Trascina le miniature per riordinarle oppure usa le frecce. Ogni foto parte da 4 secondi. Imposta i secondi di ogni scena. Le animazioni della galleria si adattano alla durata scelta. Per i video caricati si conserva la parte iniziale fino alla durata indicata.
3. Seleziona un passaggio tra scene. Scegli taglio netto, dissolvenza, scorrimento, tendina o passaggio al nero. I passaggi usano l’ultimo fotogramma della scena precedente senza accorciare la durata complessiva.
4. Scegli una base nella libreria o costruiscila nella griglia. Il pulsante ▶ sotto il video avvia l’anteprima. La musica si ripete fino alla fine del montaggio e sostituisce le tracce audio originali.
5. Con **Progetto** salva e riapri il file .musiclab. Contiene anche i file originali completi e l’audio delle clip. La sequenza non viene salvata automaticamente. La sola base musicale senza montaggio si salva in JSON.
6. Con **Esporta** scarica il risultato in MP4 o la sola musica in MP3. Per tornare alla copertina premi il logo.

Per lavorare offline scarica il repository in formato ZIP ed estrailo. Apri index.html mantenendo la sottocartella clips nella stessa posizione. È disponibile anche una versione autonoma distribuita separatamente. Per MP4 usa preferibilmente Chrome su computer con codifica H.264 disponibile. Il rendering avviene nel browser e richiede memoria proporzionale alla dimensione del risultato. Scegli clip brevi di cui hai i diritti di utilizzo.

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


## Fonti dei filmati reali

Estratti da Wikimedia Commons, senza audio, ritagliati e ricodificati in H.264 a 768 × 432, 24 fps. Le miniature provengono dai rispettivi estratti. Le indicazioni di licenza sono quelle delle schede originali, raggiungibili dai link qui sotto e dalle schede dell’app.

| Scena | Categoria | Durata | Autore o ente | Licenza |
|---|---|---|---|---|
| [Il fuoco del Kīlauea](https://commons.wikimedia.org/wiki/File:April_22,_2025_%E2%80%94_K%C4%ABlauea_Episode_18_Lava_Fountaining_Video.webm) | Paesaggi | 8 s | USGS · H. Winslow e M. Patrick | Pubblico dominio |
| [Luce negli abissi](https://commons.wikimedia.org/wiki/File:Jellyfish-_2016_Deepwater_Exploration_of_the_Marianas.webm) | Acqua | 8 s | NOAA Ocean Exploration | Pubblico dominio |
| [Orsi nella prateria](https://commons.wikimedia.org/wiki/File:Brown_Bear_%28Ursus_arctos%29.webm) | Animali | 8 s | US Fish and Wildlife Service | Pubblico dominio |
| [Il treno in arrivo](https://commons.wikimedia.org/wiki/File:Arriv%C3%A9e_en_gare_du_L%C3%A9man_Express_pour_Coppet_%282019-12-16%29.webm) | In movimento | 8 s | Thibaut120094 | [CC0](https://creativecommons.org/publicdomain/zero/1.0/) |
| [Sopra il Monte Hood](https://commons.wikimedia.org/wiki/File:Mt_Hood_Aerial_View.webm) | Paesaggi | 6 s | Pastelitodepapa | [CC0](https://creativecommons.org/publicdomain/zero/1.0/) |
| [Nuoto nel lago](https://commons.wikimedia.org/wiki/File:Turtle_swimming_Lake_Eola_%28Orlando%29_May_2023.webm) | Acqua | 8 s | Benoît Prieur | [CC0](https://creativecommons.org/publicdomain/zero/1.0/) |
| [Volpi nella notte](https://commons.wikimedia.org/wiki/File:Fox_Squad_on_the_National_Elk_Refuge.webm) | Animali | 8 s | USFWS · Kari Cieszkiewicz | Pubblico dominio |
| [Decollo di Antares](https://commons.wikimedia.org/wiki/File:Cygnus_capsule_lifted_off_atop_an_Antares_rocket.webm) | In movimento | 10 s | NASA | Pubblico dominio |
| [Cielo in tempesta](https://commons.wikimedia.org/wiki/File:Arcus_passing_overhead_28_July_2021_Galley_Common.webm) | Paesaggi | 8 s | Rubbish computer | Pubblico dominio |
| [Danza subacquea](https://commons.wikimedia.org/wiki/File:Okeanos_Explorer_PR_and_USVI_Dive_8-_Psychedelic_Medusa-NOAA-1280x720.webm) | Acqua | 8 s | NOAA | Pubblico dominio |
| [Un riposo tra i ghiacci](https://commons.wikimedia.org/wiki/File:Polar_bear_at_Asahiyama_Zoo.webm) | Animali | 6 s | Syced | [CC0](https://creativecommons.org/publicdomain/zero/1.0/) |
| [Lancio nella notte](https://commons.wikimedia.org/wiki/File:New_Glenn_launches_from_Space_Launch_Complex_36_%28949823%29.webm) | In movimento | 10 s | US Space Force · Robert Mason | Pubblico dominio |
