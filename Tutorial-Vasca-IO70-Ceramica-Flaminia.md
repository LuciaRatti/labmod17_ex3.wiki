**1. Preparazione area di lavoro**
![](https://github.com/LuciaRatti/labmod17_ex3/blob/master/img/tutorial/Tutorial%20vasca/Schermata%202018-02-17%20alle%2013.58.png)

**2. Modellazione Vasca**
Creo un cilindro di 16 lati delle dimensioni del foro per il tappo
![](https://github.com/LuciaRatti/labmod17_ex3/blob/master/img/tutorial/Tutorial%20vasca/Schermata%202018-02-17%20alle%2014.26.44.png)

Usano scale estrudo i lati del cilindro per creare la scanalatura intorno al tappo
![](https://github.com/LuciaRatti/labmod17_ex3/blob/master/img/tutorial/Tutorial%20vasca/Schermata%202018-02-17%20alle%2014.27.53.png)

Seleziono gli edge superiori (corrispondeti al livello di inizio della vasca) e li estrudo usando scale. 
Dopodichè usando scale e move faccio in modo che il profilo della forma più esterna segua il profilo della vasca e lo verifico usando il turbosmooth
![](https://github.com/LuciaRatti/labmod17_ex3/blob/master/img/tutorial/Tutorial%20vasca/Schermata%202018-02-17%20alle%2014.28.53.png)
![](https://github.com/LuciaRatti/labmod17_ex3/blob/master/img/tutorial/Tutorial%20vasca/Schermata%202018-02-17%20alle%2014.53.16.png)

Usando move nella front view, porto il border più esterno in corrispondenza del bordo superiore della vasca 
![](https://github.com/LuciaRatti/labmod17_ex3/blob/master/img/tutorial/Tutorial%20vasca/Schermata%202018-02-17%20alle%2014.54.09.png)

Aggiungo loop necessari e usando scale faccio combaciare il profilo della mia forma con l'immagine di riferimento
![](https://github.com/LuciaRatti/labmod17_ex3/blob/master/img/tutorial/Tutorial%20vasca/Schermata%202018-02-17%20alle%2015.00.24.png)
![](https://github.com/LuciaRatti/labmod17_ex3/blob/master/img/tutorial/Tutorial%20vasca/Schermata%202018-02-17%20alle%2015.05.29.png)

Usando move e scale creo la parte inferiore del foro dello scolo
![](https://github.com/LuciaRatti/labmod17_ex3/blob/master/img/tutorial/Tutorial%20vasca/Schermata%202018-02-17%20alle%2015.11.58.png)
![](https://github.com/LuciaRatti/labmod17_ex3/blob/master/img/tutorial/Tutorial%20vasca/Schermata%202018-02-17%20alle%2015.14.51.png)

**3. Modellazione basamento** 
Attivando la trasparenza (alt+x), estrudo verso l'esterno il loop più inferiore e usando move e scale faccio coincidere la forma con la forma quadrangolare dell'immagine di riferimento
![](https://github.com/LuciaRatti/labmod17_ex3/blob/master/img/tutorial/Tutorial%20vasca/Schermata%202018-02-17%20alle%2015.19.16.png)
![](https://github.com/LuciaRatti/labmod17_ex3/blob/master/img/tutorial/Tutorial%20vasca/Schermata%202018-02-17%20alle%2015.23.46.png)

Usando ancora move+shift e scale estrudo verso l'esterno il loop inferiore, creando il volume del basamento
![](https://github.com/LuciaRatti/labmod17_ex3/blob/master/img/tutorial/Tutorial%20vasca/Schermata%202018-02-17%20alle%2015.36.29.png)

**4. Spessore esterno vasca**
Come per l'interno, estrudo dei loop scalandoli per farli combaciare con la forma
![](https://github.com/LuciaRatti/labmod17_ex3/blob/master/img/tutorial/Tutorial%20vasca/Schermata%202018-02-17%20alle%2015.39.50.png)

Continuando ad usare move/shift e scale, "aggiusto" la forma anche nella left view
![](https://github.com/LuciaRatti/labmod17_ex3/blob/master/img/tutorial/Tutorial%20vasca/Schermata%202018-02-17%20alle%2017.01.46.png)
![](https://github.com/LuciaRatti/labmod17_ex3/blob/master/img/tutorial/Tutorial%20vasca/Schermata%202018-02-17%20alle%2017.05.10.png)

Usando move, sposto i vertici per creare la curvatura del bordo superiore
![](https://github.com/LuciaRatti/labmod17_ex3/blob/master/img/tutorial/Tutorial%20vasca/Schermata%202018-02-17%20alle%2017.23.36.png)

Uso cut per delineare il contorno dell'attacco della mensola
![](https://github.com/LuciaRatti/labmod17_ex3/blob/master/img/tutorial/Tutorial%20vasca/Schermata%202018-02-17%20alle%2017.54.57.png)

Usando ancora cut faccio proseguire gli edge ottenuti su tutto il profilo della vasca 
![](https://github.com/LuciaRatti/labmod17_ex3/blob/master/img/tutorial/Tutorial%20vasca/Schermata%202018-02-17%20alle%2018.00.11.png)

Cancello i polygons corrispondenti alla mensola
![](https://github.com/LuciaRatti/labmod17_ex3/blob/master/img/tutorial/Tutorial%20vasca/Schermata%202018-02-17%20alle%2018.07.47.png)

Estrudo il border ottenuto per creare il volume della mensola
![](https://github.com/LuciaRatti/labmod17_ex3/blob/master/img/tutorial/Tutorial%20vasca/Schermata%202018-02-17%20alle%2018.09.59.png)

Nella top view uso scale per allineare i vertici e creare la forma "dritta"
![](https://github.com/LuciaRatti/labmod17_ex3/blob/master/img/tutorial/Tutorial%20vasca/Schermata%202018-02-17%20alle%2018.18.35.png)
![](https://github.com/LuciaRatti/labmod17_ex3/blob/master/img/tutorial/Tutorial%20vasca/Schermata%202018-02-17%20alle%2018.19.21.png)

Uso cap e connect vertex per "chiudere" la mensola, dopodchè con l'utilizzo del crease sistemo il raccordo tra la curva della vasca e la mensola stessa
![](https://github.com/LuciaRatti/labmod17_ex3/blob/master/img/tutorial/Tutorial%20vasca/Schermata%202018-02-18%20alle%2016.40.17.png)

Applicando turbosmooth, questo è il risultato ottenuto
![](https://github.com/LuciaRatti/labmod17_ex3/blob/master/img/tutorial/Tutorial%20vasca/Schermata%202018-02-20%20alle%2001.03.57.png)
