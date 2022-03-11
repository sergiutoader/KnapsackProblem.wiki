Paralelizarea unui algoritm genetic pentru problema rucsacului 
===


In cadrul acestui proiect, vom paraleliza folosind MPI si OpenMP un paralel genetic folosit pentru a rezolva problema rucsacului (Knapsack Problem). 

Vom incerca sa rezolvam varianta 0-1 a problemei rucsacului. Acesta este un exemplu clasic de problema de optimizare care se poate reprezenta facil ca un algoritm genetic. In problema rucsacului, se da o multime de obiecte definite printr-o greutate si un profit, precum si un rucsac care poate sustine o greutate maxima data. Scopul problemei este de a gasi combinat,a de obiecte care pot fi adaugate ın rucsac fara a depasi greutatea maxima a acestuia, si care aduc profit maxim. In cazul variantei 0-1 a acestei probleme, se presupune ca putem plasa maxim un singur obiect de un anumit tip in rucsac. 

Implementarea folosind algoritmi genetici: 
---

##### Reprezentarea unui individ si generatia initiala 

Un individ este format dintr-un numar de cromozomi egal cu numarul de obiecte care pot fi adaugate in rucsac, cromozomul i avand valoarea 1 daca obiectul cu indexul i se afla in rucsac, sau 0 altfel. Setul initial de indivizi poate fi generat aleator, dar o varianta mai eficienta ar putea presupune ca acesta este format din toti indivizii care contin cate un singur obiect in rucsac. Astfel, daca exista N obiecte care pot fi pusein rucsac, vor exista N indivizi in generatia initiala, fiecare din ei avand un singur cromozom cu valoarea 1, si restul 0. 

##### Selectia 

Functia de fitness se poate calcula ca suma profiturilor obiectelor din rucsac, adica a obiectelor corespunzatoare cromozomilor cu valoarea 1 ai unui individ. Daca greutatea obiectelor din sac depaseste greutatea maxima permisa, functia de fitness va avea valoarea 0. 

Vom considera primii 30% din indivizii din generatia curenta (din punct de vedere al functiei de fitness) vor fi pastrati si la generatia urmatoare. 

##### Crossover 

In cadrul rezolvarii problemei rucsacului din aceasta tema, vom folosi crossover intr-un punct pentru a genera cate doi copii din cate doi parinti. 

##### Mutatia 

In cadrul proiectului, vom utiliza doua variante de mutatie bit string. Prima varianta se va aplica pe primii 20% din indivizii generatiei curente (ordonati dupa valorile functiei de fitness) si presupune inversarea primilor 40% din cromozomii unui individ cu un pas pentru indivizii cu index par, respectiv inversarea ultimilor 80% din cromozomii unui individ pentru indivizii cu index impar, cu acelasi pas. 

A doua varianta de mutatie bit string se aplica pe urmatorii 20% din indivizii generatiei curente si presupune inversarea tuturor cromozomilor unui individ, cu acelasi pas. 

##### Terminarea 

Pentru a pastra determinismul rularii algoritmului, programul se va termina dupa un numar fix de generatii dat ca input la rulare. 

Pthreads
===

##### Numar thread-uri = 1

![call_tree](https://gitlab.cs.pub.ro/APP-2021/KnapsackProblem/uploads/a0a08baddf7f0ef0a0a5a6f9e8b603fa/call_tree.jpeg)![functions](https://gitlab.cs.pub.ro/APP-2021/KnapsackProblem/uploads/09c1fccce71329c89f557153aeb21d8d/functions.jpeg)![source1](https://gitlab.cs.pub.ro/APP-2021/KnapsackProblem/uploads/b7622d50347b0fbbfa08cbcac46b290a/source1.jpeg)![source2](https://gitlab.cs.pub.ro/APP-2021/KnapsackProblem/uploads/e793348a012822a39cd00fd78a843d8e/source2.jpeg)

##### Numar thread-uri = 8

![WhatsApp_Image_2021-12-06_at_23.27.10](https://gitlab.cs.pub.ro/APP-2021/KnapsackProblem/uploads/1ab6937aec3e05c9143885bfed1b2900/WhatsApp_Image_2021-12-06_at_23.27.10.jpeg)![WhatsApp_Image_2021-12-06_at_23.26.46](https://gitlab.cs.pub.ro/APP-2021/KnapsackProblem/uploads/40462d195dac86cdca7d132705886295/WhatsApp_Image_2021-12-06_at_23.26.46.jpeg)![WhatsApp_Image_2021-12-06_at_23.28.01](https://gitlab.cs.pub.ro/APP-2021/KnapsackProblem/uploads/a1389ac547285ae9221d9471f1ace5e9/WhatsApp_Image_2021-12-06_at_23.28.01.jpeg)![WhatsApp_Image_2021-12-06_at_23.27.32](https://gitlab.cs.pub.ro/APP-2021/KnapsackProblem/uploads/e48d2a9fc91d2d90a4dc559e02d86a75/WhatsApp_Image_2021-12-06_at_23.27.32.jpeg)

##### Numar thread-uri = 32

![WhatsApp_Image_2021-12-06_at_23.28.46](https://gitlab.cs.pub.ro/APP-2021/KnapsackProblem/uploads/fa2641c735bba41333dcd6084740240a/WhatsApp_Image_2021-12-06_at_23.28.46.jpeg)![WhatsApp_Image_2021-12-06_at_23.29.04](https://gitlab.cs.pub.ro/APP-2021/KnapsackProblem/uploads/9aa02ca9fb2b585308ec0ecd3a92cf91/WhatsApp_Image_2021-12-06_at_23.29.04.jpeg)![WhatsApp_Image_2021-12-06_at_23.29.53](https://gitlab.cs.pub.ro/APP-2021/KnapsackProblem/uploads/436f8fef69bce54cf3f5bfe325d21fc2/WhatsApp_Image_2021-12-06_at_23.29.53.jpeg)![WhatsApp_Image_2021-12-06_at_23.29.31](https://gitlab.cs.pub.ro/APP-2021/KnapsackProblem/uploads/38cc8c29781955323b53d77f6fc10014/WhatsApp_Image_2021-12-06_at_23.29.31.jpeg)

Openmp
===

##### Numar thread-uri = 8

![8threads-call_tree](https://gitlab.cs.pub.ro/APP-2021/KnapsackProblem/uploads/b81fc605827d9e19a41183660d3fb382/8threads-call_tree.jpg)

![8threads-functions](https://gitlab.cs.pub.ro/APP-2021/KnapsackProblem/uploads/148b7f234c6f7eb04a1a4562842dc534/8threads-functions.jpg)

![8threads-source1](https://gitlab.cs.pub.ro/APP-2021/KnapsackProblem/uploads/b80f3a91392482128b79494fe0d9300f/8threads-source1.jpg)

![8threads-source2](https://gitlab.cs.pub.ro/APP-2021/KnapsackProblem/uploads/dd183d0d4cab71a2a19cc784ab6a51e6/8threads-source2.jpg)


##### Timpi de rulare (Pthreads)

![WhatsApp_Image_2021-12-13_at_9.07.09_PM](https://gitlab.cs.pub.ro/APP-2021/KnapsackProblem/uploads/060f6ca836cfd496ed6cf8f46ecc8cc2/WhatsApp_Image_2021-12-13_at_9.07.09_PM.jpeg)

##### Timpi de rulare (Openmp)
![Screenshot_2021-12-13_at_21.03.04](https://gitlab.cs.pub.ro/APP-2021/KnapsackProblem/uploads/b9ca5f88337a680be2ae08d13ad8c57d/Screenshot_2021-12-13_at_21.03.04.png)

##### Timpi de rulare (Comparatie)

![Screenshot_2021-12-13_at_21.25.49](https://gitlab.cs.pub.ro/APP-2021/KnapsackProblem/uploads/0765839c1d8f86fdf127c5bbf312b31f/Screenshot_2021-12-13_at_21.25.49.png)

##### Grafic eficienta

![Screenshot_2021-12-13_at_21.39.30](https://gitlab.cs.pub.ro/APP-2021/KnapsackProblem/uploads/3d2c921ad7c1f4924e7ff621aa66706b/Screenshot_2021-12-13_at_21.39.30.png)

Progres
===

(22 Nov) Adaugare implementare seriala **(Sergiu)**

(23 Nov) Profiling versiune seriala Solaris Studio **(Roxana)**

(29 Nov) Paralelizare Qsort pentru implementare pthreads **(Sergiu)**

(2 Dec) Paralelizarea selectiei, mutatiei, crossover-ului pentru implementare pthreads **(Roxana)**

(6 Dec) Profiling Pthreads **(Sergiu + Roxana)**

(8 Dec)  Implementare Openmp **(Sergiu + Roxana)**

(10 Dec)  Masurare timpi de rulare + grafic **(Roxana)**

(13 Dec)  Calcul eficienta + grafic **(Sergiu)**

(13 Dec) Profiling openmp - **(Roxana)**

Componenta Echipa
===


Echipa este formata din: 

• *Onea Roxana-Diana, 343C4*

• *Toader Sergiu-Cristian, 344C1*

Nume asistent: *Cosmin-Gabriel Samoila*

