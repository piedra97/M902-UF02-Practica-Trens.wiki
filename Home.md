Welcome to the M902-UF02-Practica-Trens wiki!
Part 1

El següent exercici servirà per sincronitzar dos trens que viatgen en direcció contrària. Els trens circulen per una via doble, excepte un tram en que la via és  única i, per tant, només un tren hi pot passar.

Per simular el recorregut del tren suposarem que cada tren és un fil:

•	El primer fil sortirà del km 0 i avançarà fins al 100. Cada quilòmetre el farà amb un quart de segon.
•	El segon fil sortirà del km 100 i avançarà cap al 0. Cada quilòmetre el farà amb 0,2 segons.

El tram de via única aquesta situat entre el km 20 i el km 60, per això no hi podrà haver dos trens circulant al mateix temps per aquest punt.

Per fer el seguiment dels trens, cada vegada que un tren avanci mostrarem per pantalla següent missatge:

Tren 1: xx quilòmetre
						Tren 2: quilòmetre zz


Part 2

Crearem un sistema de seguretat de tal manera que si es detecta que dos trens es troben en el tram de via única, apareixerà en pantalla el missatge "perill de col·lisió" i s'aturaran els trens.

Pensa quina és la millor manera de fer-ho i intenta implementar-ho utilitzant alguna de les tècniques vistes a classe.


Part 3

El programa de partida que se us ha proporcionat s’ha plantejat amb dos mètodes: Tren1 i Tren2, que permeten programar els dos trens per separat. 

En aquesta part del programa intentarem crear un sol mètode Tren, que ens serveixi per a poder programar els dos trens de l’exercici. 


