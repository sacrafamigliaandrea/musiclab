# MusicLab PRO

Un’app del Laboratorio di Informatica della Scuola Sacra Famiglia · Animatore digitale Andrea Cerioli

[Apri MusicLab PRO](https://sacrafamigliaandrea.github.io/musiclab/)

## Crea il tuo videoclip

1. Guarda le anteprime delle 55 clip. Premi **Usa clip** oppure carica una foto o un video dal dispositivo.
2. Scegli un genere e tocca **Prova base** per sostituire le tracce musicali. Per comporre da zero tocca **+** nelle caselle sotto il video. Usa **Scegli i suoni** per cambiare strumenti.
3. Apri **Effetti e testo** per aggiungere titolo e sottotitolo, filtri ed effetti. Scegli le proporzioni, poi premi **Applica alla scena**.
4. Guarda il risultato e premi **Esporta** per scaricare il videoclip in MP4 o la sola musica in MP3. La musica sostituisce l’audio delle clip.

**Prima di chiudere o ricaricare la pagina**, salva da Progetto → Salva progetto per continuare in un altro momento. La sessione si azzera alla chiusura. Il file .musiclab include gli originali, anche le parti tagliate e l’audio. Per condividere soltanto il risultato usa l’MP4.

Per aggiungere altre scene, premi **Aggiungi clip**. Puoi mescolare foto, filmati e animazioni. Trascina le miniature per riordinarle. Imposta il passaggio da una scena alla successiva e la durata in battiti.

Per lavorare offline usa la versione HTML autonoma, che contiene tutti i suoni, i video e gli strumenti di esportazione. Per eseguire il sito da uno ZIP, estrai il progetto mantenendo le cartelle `assets` e `clips` accanto a `index.html` e servilo tramite HTTP locale.

La home carica solo la pagina e la copertina. Aprendo la galleria si caricano i campioni audio e le miniature vicine alla parte visibile. Il browser richiede i video al momento dell’anteprima o della selezione e gli strumenti di esportazione quando scegli MP3 o MP4. Per la versione web mantieni la connessione durante il lavoro. [Licenze delle librerie](assets/licenses.txt).
Per MP4 usa preferibilmente Chrome su computer con codifica H.264 disponibile.

## Storia e geografia

Seleziona **Storia** o **Geografia** nella galleria. Le 13 nuove schede propongono una domanda di osservazione. Guarda la scena, rispondi con una breve didascalia e scegli un ritmo che segua il movimento. Per esempio, confronta il treno a vapore del 1896 con la ferrovia di New York del 1899, oppure accompagna le onde della Sardegna e il torrente in Arizona.

La sequenza satellitare del Sahara è stata rallentata per facilitare l’osservazione. I filmati storici conservano le proporzioni originali con eventuali bande laterali.

## Montaggio a schermata fissa

Usa il tablet in orizzontale. In alto trovi il piccolo monitor, i comandi della scena e quelli della musica. La timeline contiene il video, la forma d’onda e sei tracce musicali. Il cursore attraversa tutte le tracce. Per le sequenze lunghe puoi scorrere in orizzontale nella timeline.

Tocca **Scegli i suoni** per aprire il popup. Le frecce cambiano gruppo. Tocca ▶ per ascoltare, poi **+** per inserire il suono. La finestra si chiude e il cursore mantiene la posizione. Per cambiare un solo strumento tocca direttamente il suo nome a sinistra della traccia. **Usa base completa** sostituisce le sei tracce e imposta il tempo.

## Su iPad e tablet

Tocca **Prova base** per ascoltare la musica con il video. **Annulla base** ripristina subito la musica precedente. Tocca una casella per attivare o disattivare lo strumento in quella battuta. La sequenza musicale di 4, 8 o 16 battute si ripete fino alla fine del video. Una linea tratteggiata indica l’inizio di una ripetizione. Le modifiche valgono per ogni ripetizione. Se la musica supera il video, l’MP4 termina alla fine dell’ultima scena.

Tocca una scena nella timeline. Con **−** e **+** accorci o allunghi la scena di mezzo secondo, fino alla durata del video originale. Usa le frecce per cambiare l’ordine delle scene. Se vuoi modificare il passaggio fra due scene, seleziona la prima.

In **Effetti e testo** scegli **Effetti** per cambiare filtro, **Testo** per scrivere il titolo o **Formato** per le proporzioni e la risoluzione. Tocca **Applica alla scena** per confermare.

## Timeline e ritmo

Con **Prova base** puoi cominciare subito ad ascoltare la musica. Sotto le miniature appare la forma d’onda. Tocca l’onda per spostare il cursore. Le tacche indicano i battiti, le linee più lunghe segnano l’inizio delle battute.

Trascina il bordo destro di una scena per cambiare la durata. Scegli l’aggancio a mezzo battito, un battito, una battuta oppure libero. **Allinea al ritmo** regola le durate di tutta la sequenza secondo la griglia, rispettando la lunghezza disponibile dei video. Se cambi i BPM puoi ripetere l’allineamento. Usa **Annulla** per tornare alla versione precedente.

Le bande viola indicano i passaggi tra scene. Scegli una durata da mezzo battito a quattro battiti. Una transizione può durare al massimo quanto la scena in entrata.

## Effetti e testo

Apri **Effetti e testo** accanto al video. Nel montaggio, testi e filtri si applicano alla scena selezionata. Proporzioni e risoluzione riguardano il video intero. Il formato originale segue la prima scena.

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

39 filmati, inclusi i time-lapse da immagini satellitari e spaziali. Una stessa clip può comparire in più categorie.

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
| [La corsa del ghepardo](https://commons.wikimedia.org/wiki/File:Rozi_the_cheetah_running_at_the_Cincinnati_Zoo.webm) | Animali | 7 s | HAV0Xunderscore | [CC0](https://creativecommons.org/publicdomain/zero/1.0/) |
| [Dall’oceano alle luci delle città](https://commons.wikimedia.org/wiki/File:Ocean_Moon_Glint_and_City_Night_Lights_in_4K.webm) | Scienze | 10 s | NASA · Jack Fischer | Pubblico dominio |
| [Il panda gigante](https://commons.wikimedia.org/wiki/File:Berlin_zoologisk_hage_2026-04-07_mov11.webm) | Animali | 5 s | LarsMueller | [CC0](https://creativecommons.org/publicdomain/zero/1.0/) |
| [La farfalla monarca](https://commons.wikimedia.org/wiki/File:Monarch_butterfly_2.webm) | Animali | 10 s | Truem | [CC0](https://creativecommons.org/publicdomain/zero/1.0/) |
| [La Luna passa davanti alla Terra](https://commons.wikimedia.org/wiki/File:Video-MoonPassingEarth-20150716.webm) | Scienze | 12 s | NASA · EPIC | Pubblico dominio |
| [La tigre di Sumatra](https://commons.wikimedia.org/wiki/File:Berlin_zoologisk_hage_2026-04-07_mov16.webm) | Animali | 5 s | LarsMueller | [CC0](https://creativecommons.org/publicdomain/zero/1.0/) |
| [La cascata nel bosco](https://commons.wikimedia.org/wiki/File:Kullaojan_putous_7.webm) | Scienze | 5 s | MKFI | Pubblico dominio |
| [L’aquila di mare testabianca](https://commons.wikimedia.org/wiki/File:Bald_Eagle_(Haliaeetus_leucocephalus)_in_USA.webm) | Animali | 10 s | USFWS · NCTC | Pubblico dominio |
| [Le fratture del Kīlauea](https://commons.wikimedia.org/wiki/File:Aerial_view_(from_a_helicopter)_of_spattering_between_fissures_16_and_20,_K%C4%ABl....webm) | Scienze | 10 s | USGS Volcanoes | Pubblico dominio |
| [La rotazione della Terra](https://commons.wikimedia.org/wiki/File:Earth_rotation_during_Galileo_flyby_(PIA00114)_(color-adjusted).webm) | Scienze | 12 s | NASA · JPL | Pubblico dominio |
| [La Terra tramonta dietro la Luna](https://commons.wikimedia.org/wiki/File:Only_one_chance_in_this_lifetime_(edited).webm) | Scienze | 12 s | NASA · Reid Wiseman | Pubblico dominio |
| [Le giraffe da vicino](https://commons.wikimedia.org/wiki/File:Rothschild%27s_giraffes_at_Olomouc_Zoo,_30_August_2026.webm) | Animali | 4 s | Dmitry Novoklimov | [CC0](https://creativecommons.org/publicdomain/zero/1.0/) |
| [Dal bruco alla crisalide](https://commons.wikimedia.org/wiki/File:Monarch_Caterpillar_Changing_to_Chrysalis.webm) | Scienze | 16 s | USFWS · R. Hagerty e B. Billings | Pubblico dominio |
| [Le uova della rana dell’Oregon](https://commons.wikimedia.org/wiki/File:Up_Close_With_the_Oregon_Spotted_Frog.webm) | Scienze | 10 s | US Fish and Wildlife Service | Pubblico dominio |
| [Milano nel 1896](https://commons.wikimedia.org/wiki/File:Visual_tour_of_Italy-_Milan,_Venice_and_visit_with_Pope_Leo_XIII,_Summer_1896.webm) | Storia | 10 s | C. Moisson, I. Pacchioni e W. K. Dickson | Pubblico dominio |
| [Grand Canyon, Stati Uniti](https://commons.wikimedia.org/wiki/File:Grand_Canyon_Aerial_over_Rim_and_Canyon2010_08_19_(4908273030).webm) | Geografia | 12 s | Grand Canyon NPS | Pubblico dominio |
| [Uno scavo in Giordania](https://commons.wikimedia.org/wiki/File:Archeologists_Uncover_Clues_on_Beginnings_of_Agriculture.webm) | Storia | 8 s | VOA · George Putic | Pubblico dominio |
| [Parigi e la Torre Eiffel](https://commons.wikimedia.org/wiki/File:Sunset_on_Eiffel_Tower_in_Paris_-_Vimeo.webm) | Geografia | 12 s | Mythomen | [CC0](https://creativecommons.org/publicdomain/zero/1.0/) |
| [New York in treno nel 1899](https://commons.wikimedia.org/wiki/File:104th_Street_curve,_New_York,_elevated_railway_(1899).webm) | Storia | 12 s | J. H. White · Thomas A. Edison, Inc. | Pubblico dominio |
| [Le onde a Badesi, Sardegna](https://commons.wikimedia.org/wiki/File:Vagues_%C3%A0_Badesi_-_Gallura_-_2016.webm) | Geografia | 10 s | Benoît Prieur | [CC0](https://creativecommons.org/publicdomain/zero/1.0/) |
| [Lucy, un australopiteco al museo](https://commons.wikimedia.org/wiki/File:Looking_Back_at_Lucy%EF%BC%9A_Ancient_Bones_Still_Carry_Powerful_Message.webm) | Storia | 3 s | Voice of America | Pubblico dominio |
| [Dal Sahara all’Atlantico](https://commons.wikimedia.org/wiki/File:Dust_plume_ejects_off_Sahara_Desert_into_Atlantic_(CIRA_2020-06-17).webm) | Geografia | 8 s | CSU/CIRA e NOAA · GOES | Pubblico dominio |
| [Rovine romane ad Amman](https://commons.wikimedia.org/wiki/File:Roman_ruins_of_Amman,_1914-1918.webm) | Storia | 10 s | Bundesarchiv | Pubblico dominio |
| [La locomotiva a vapore del 1896](https://commons.wikimedia.org/wiki/File:Empire_State_Express_(1896).webm) | Storia | 9 s | William K. L. Dickson | Pubblico dominio |
| [Il vulcano Kanlaon, Filippine](https://commons.wikimedia.org/wiki/File:An_explosive_eruption_occurred_at_Kanlaon_Volcano_on_April_8,_2025_(full_view).webm) | Geografia | 12 s | PHIVOLCS-DOST | Pubblico dominio |
| [Un torrente in Arizona](https://commons.wikimedia.org/wiki/File:Grand_Canyon-_Bright_Angel_Creek_-_Cottonwood_Campground_-_Plunge_Pool_(5965814592).webm) | Geografia | 7 s | Grand Canyon NPS | Pubblico dominio |
| [I cactus del Grand Canyon](https://commons.wikimedia.org/wiki/File:Grand_Canyon_National_Park-_B-roll_Video_-_Large_Cacti_(8678742660).webm) | Geografia | 9 s | Grand Canyon NPS | Pubblico dominio |
