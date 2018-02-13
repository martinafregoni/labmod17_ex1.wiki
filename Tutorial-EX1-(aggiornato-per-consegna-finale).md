# TUTORIAL MODELLAZIONE DI UNA CAFFETTIERA 

L'oggetto che ho deciso di modellare è una piccola caffettiera mai utilizzata che è diventata un soprammobile nella mia libreria.

## 1.BASE
Come prima cosa ho inserito all'interno del programma la foto della caffettiera in modo da poterla modellare con le giuste proporzioni. Sono partita dalla forma di un cilindro, ho selezionato la faccia superiore e l'ho eliminata. A questo punto utilizzando EDIT POLY ho selezionato il bordo superiore e con il comando SCALA ho dato l'inclinazione giusta al mio cilindro facendolo diventare un tronco di cono. Per arrotondare il bordo l'ho selezionato ed ho poi utilizzato il comando CHAMFER. Infine ho ricreato la faccia superiore prolungando gli edge del bordo fino al punto in cui poi sarebbe partito l'altro cilindro che avrebbe collegato la base con la restante parte del modello. Successivamente alle varie revisoni e alle correzioni del professore ho ridotto il numero degli edge del cilindro a 8 ed ho applicato il turbosmooth.
![](https://github.com/martinafregoni/labmod17_ex1/blob/master/img/tutorial/Base.png)

## 2.PARTE CENTRALE
Successivamente ho eseguito gli stessi passaggi per creare la parte centrale del mio modello. Con lo stesso procedimento ho modellato un cilindro in modo che si trasformasse in un tronco di cono che rispecchiasse le dimensioni del mio modello. Come ho fatto nel primo step ho smussato i bordi. Successivamente alle varie revisoni e alle correzioni del professore ho ridotto il numero degli edge del cilindro a 8 ed ho applicato il turbosmooth.
![](https://github.com/martinafregoni/labmod17_ex1/blob/master/img/tutorial/Parte%20centrale.png)

## 3.BECCUCCIO
A questo punto ho creato il beccuccio della caffettiera prolungando gli EDGE del cilindro in corrispondenza dello stesso. Ho poi creato nuovi EDGE per creare la giusta forma e ho smussato gli spigoli con il comando CHAMFER. Per creare il foro, con il comando CUT ho creato la forma desiderata e ho aggiunto VERTICI che poi ho spostato per creare la forma del buco. Con il comando BEVEL ho creato la cavità dello stesso. 
![](https://github.com/martinafregoni/labmod17_ex1/blob/master/img/tutorial/Beccuccio.png)

## 4.CORREZIONE BECCUCCIO
Successivamente alle correzioni e alle revisioni del professore mi sono accorta che la topologia del beccuccio non era corretta e ho quindi rimodellato tutta la parte superiore. Ho creato un cilindro con spessore minimo e ho poi lavorato sugli edge per creare il beccuccio della caffettiera.
![](https://github.com/martinafregoni/labmod17_ex1/blob/master/img/tutorial/Parte%20superiore.PNG)

Una volta ottenuta la forma desiderata ho applicato un SYMMETRY per specchiare alla perfezione il beccuccio.
![](https://github.com/martinafregoni/labmod17_ex1/blob/master/img/tutorial/Beccuccio%20parte%20superiore.PNG)

A questo punto con SHIFT AND DRUG ho creato la cavità, muovendo e scalando gli edge.
![](https://github.com/martinafregoni/labmod17_ex1/blob/master/img/tutorial/Creo%20foro%20parte%20superiore.PNG)

Ora ho collegato la parte appena creata al resto della caffettiera WELDANDO (comando WELD o TARGET WELD) i vertici della parte superiore con i vertici di quella inferiore.
![](https://github.com/martinafregoni/labmod17_ex1/blob/master/img/tutorial/Creo%20sporgenza%20beccuccio.PNG)

A questo punto ho dovuto collegare il beccuccio alla caffettiera, ho creato le pareti del beccuccio con SHIFT AND DRUG muovendo e scalando gli edge creati. Ho poi WELDATO i vertici del beccuccio con quelli della caffettiera per unire le due parti. Successivamente alle varie revisoni e alle correzioni del professore ho ridotto il numero degli edge del cilindro a 8 ed ho applicato il turbosmooth.
![](https://github.com/martinafregoni/labmod17_ex1/blob/master/img/tutorial/Creo%20sporgenza%20beccuccio%20parte%20superiore%20(parte%202).PNG)

## 5.COPERCHIO
Per creare la base del coperchio sono partita anche questa volta da un cilindro che ho modellato come detto precedentemente. Ho poi aggiunto e spostato/scalato gli EDGE per creare la giusta forma. Ho smussato gli spigoli con il comando CHAMFER. Successivamente alle varie revisoni e alle correzioni del professore ho ridotto il numero degli edge del cilindro a 8 ed ho applicato il turbosmooth.
![](https://github.com/martinafregoni/labmod17_ex1/blob/master/img/tutorial/Base%20coperchio.png)

## 6.POMELLO COPERCHIO
Per creare il pomello sono partita da una sfera, ho eliminato alcuni degli edge inferiori per poterla collegare in modo uniforme alla base del coperchio. Con il comando SCALA l'ho poi scalata solo sull'asse delle Z per poterla schiacciare fino a raggiungere la forma reale. Successivamente alle varie revisoni e alle correzioni del professore ho ridotto il numero degli edge del pomello a 8 ed ho applicato il turbosmooth.
![](https://github.com/martinafregoni/labmod17_ex1/blob/master/img/tutorial/Pomello.png)

## 7.MANICO 
Infine ho modellato il manico della caffettiera sempre partendo da un cilindro. Seguendo la foto che avevo sullo sfondo ho inclinato e scalato il mio cilindro in modo che fosse il più possibile simile a quello reale. A questo punto ho prolungato gli edge del bordo del cilindro in varie direzioni per creare la curvatura del manico. A quel punto avevo due cilindri (uno obliquo e uno orizzontale) e la curvatura composta da più cilindri direzionati e scalati in modi diversi. Con il comando CHAMFER ho arrotondato e smussato i vari EDGE, dei cilindri, dando al manico una forma più arrotondata. Successivamente alle varie revisoni e alle correzioni del professore ho collegato il manico al resto della caffettiera (precedentemente non collegato).
![](https://github.com/martinafregoni/labmod17_ex1/blob/master/img/tutorial/Manico.png)

## 8.CORREZIONE MANICO
Ho creato dei loop con gli SWIFT LOOP sulla parte centrale della caffettiera per creare dei vertici che avrei poi potuto WELDARE poi con il manico.
![](https://github.com/martinafregoni/labmod17_ex1/blob/master/img/tutorial/Attacco%20il%20manico%20al%20resto%20della%20caffettiera.png)

A questo punto ho eliminato le facce che non mi servivano ed ho poi WELDATO i vertici delle estremità del manico con quelli della caffettiera.
![](https://github.com/martinafregoni/labmod17_ex1/blob/master/img/tutorial/Attacco%20il%20manico%20al%20resto%20della%20caffettiera%20(parte%202).png)

## CONCLUSIONE DEL LAVORO
Ho aggiunto poi la valvola della caffettiera sempre partendo da un cilindro e riducendo il numero dei lati a 6.
Successivamente alle varie revisoni e alle correzioni del professore ho ridotto il numero degli edge della caffettiera a 8 ed ho applicato il turbosmooth creando dove servivano LOOP di rinforzo.

Infine ecco l'oggetto completo.
![](https://github.com/martinafregoni/labmod17_ex1/blob/master/img/tutorial/Oggetto%20completo.png)