## OpenPose
Per riconoscere i movimenti del corpo, abbiamo utilizzato la tecnologia di **OpenPose**.

![](https://github.com/achiapale/7soft_GameAbility/blob/main/wikiMedia/52-525937_sing-drawing-poses-transparent-png-clipart-free-download.png?raw=true)

Il corpo del giocatore viene scannerizzato interamente dalla webcam e viene analizzato con uno script per essere successivamente suddiviso in punti, fino a formare una sorta di **scheletro digitale**.


![](https://github.com/achiapale/7soft_GameAbility/blob/main/wikiMedia/data2.png?raw=true)

## Posizione dei polsi
Dato che il nostro gioco sfrutta principalmente la posizione delle **braccia**, abbiamo salvato la posizione dei punti agganciati ai polsi del giocatore. Tali punti si aggiornano ad ogni fotogramma, e i dati vengono successivamente inviati ad UNITY 2D. Il nostro script di C# fa muovere il giocatore in base ai dati forniti da OpenPose.