# Caruselul Literelor - Echipa "Independent Girls"

### Roluri:

* Raluca Buțacu - Team Leader
* Nicolae Cudlenco - Tester
* Cristian Mocanu - Dezvoltator
* Luiza Pătru - Dezvoltator
* Andreea Popescu - Business Analyst
* Andreea Zorilă - Project Manager

### Prezentare generală proiect

Cerință: http://elf.cs.pub.ro/mps/wiki/proiect/proiect-1

Proiectul constă în realizarea unui joc în care avem la dispoziție 9 zaruri, cu câte 6 fete, fiecare față având o literă din alfabet. Zarurile sunt amestecate, iar din cele 9 litere rezultate vom putea să formăm cuvinte din limba română, într-un anumit interval de timp. 
Cuvintele au cel puțin 4 litere, iar restricțiile privind formarea lor se găsesc în cerință.

### Desfășurarea jocului

Funcționalitatea jocului va fi testată de către un utilizator fizic, care folosind interfața grafică, va trebui sa formeze cât mai multe cuvinte valide cu cele 9 litere apărute random la fiecare rundă. El va obține punctajul in funcție de numărul de cuvinte valide si de lungimea acestora.

### Detalii implementare

Am creat practic două fişiere, unul de tip .js şi un altul de tip .html, pe care le-am corelat incluzand în cel html anumite biblioteci pentru bootstrap, anjular.js sau ajax şi de asemenea am folosit si stiluri de formatare css care sa se ocupe de  stilurile componentelor din pagină.

Ideea de bază constă în folosirea a 9 vectori avînd ca elemente anumite litere, (mentionate si pe site-ul de cursuri) care să simbolizeze cele 9 zaruri, având deci fiecare câte 6 feţe.  

Realizarea proiectului constă în implementarea câtorva funcţii, spre exemplu: 
     o funcţie de generare de litere random cu care să se formeze cuvinte, 
     o funcţtie de verificare a cuvintelor (care practic parsează inputul primit de la jucatorul real şi verifică daca anumite variabile sunt sau nu setate, şi în funcţie de modificarea acestora decide dacă un cuvant este sau nu în conformitate cu cerinţele),
     o functie prin care verificam valliditatea cuvintelor parsate, folosindu-ne de metoda GET, interogând astfel dicţionarul explicativ al limbiii române. Pe parcursul acestei etape, trebuie avut în vedere si transformarea cuvintelor, şi anume, atunci când un jucător introduce un cuvant care conţine diacritice, pe feţele zarurilor vor apărea litere fără diactice, şi deci este nevoie de corelarea acestor informaţii şi de sincronizarea cuvintelor.


_Limbaje de programare_: JavaScript și HTML.

_IDE_: Microsoft Visual Studio 2015 

(am ales Microsoft Visual Studio 2015 pentru ca oferă tool-uri mai interesante decât celelalte versiuni ale IDE-ului de la Microsoft. Cu toate acestea trebuie menţionat şi o posibilă problemă în ceea ce priveste compatibilitatea sistemului de operare cu ultima versiune, întrucât aceasta funţionează în cazul instalării pe Windows 10.)


### Document SDD

https://drive.google.com/open?id=0B6Ga9yoddcm2YXVpQ3Z0eEVIWjA

### Minute

https://drive.google.com/drive/folders/0B6Ga9yoddcm2YXVpQ3Z0eEVIWjA

### Grafic Gantt

![](https://github.com/AndreeaZ/Caruselul-Literelor/blob/master/GraficGantt.png)


![](https://github.com/AndreeaZ/Caruselul-Literelor/blob/master/gantt.jpg)
