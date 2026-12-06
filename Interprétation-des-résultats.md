### **Interprétation des résultats**

**_Cellule 1 :_**_ Vérification des données_
On remarque que notre jeu de données contient 2 400 patients répartis dans quatre
hôpitaux. Il n’y a aucun doublon, par contre on retrouve 8 valeurs manquantes pour la SpO2
et 41 pour la CRP.
On remarque aussi que la valeur minimale de la SpO2 est de 0 %, ce qui n’est pas normal sur
le plan physiologique. Il est donc nécessaire de vérifier cette valeur avant de poursuivre
l’analyse.

_**Cellule 2 ;**__Identification du fichier_
Cette étape nous permet de rechercher les fichiers CSV disponibles et de vérifier que le
fichier dont on a besoin pour notre analyse est bien présent.
Cellule 3 : Comparaison des caractéristiques initiales des patients
Sur les 2 400 patients, 755 ont reçu le traitement AVX-7 et 1 645 ont reçu le traitement
standard.
On constate que les patients sous AVX-7 sont plus âgés en moyenne (59,4 ans contre 39,6
ans). Ils ont aussi une SpO2 plus faible (92,2 % contre 96,3 %) et une CRP plus élevée (71,4
mg/L contre 25,8 mg/L).
D’après le graphique, 47,3 % des patients traités par AVX-7 présentent un risque initial élevé,
contre seulement 3,1 % pour le traitement standard.
On peut donc dire que les deux groupes ne sont pas comparables au départ, puisque les
patients sous AVX-7 présentent un état clinique plus grave. Cette différence peut influencer
les résultats de notre analyse.

* _**Cellule 4 : **__Analyse globale des hospitalisations_
On observe un taux d’hospitalisation de 30,9 % chez les patients traités par AVX-7 contre 15,7
% chez ceux ayant reçu le traitement standard.
Le test du Chi² donne une p-value inférieure à 0,05, ce qui montre que la différence entre les
deux groupes est statistiquement significative.
À première vue, les patients sous AVX-7 sont plus hospitalisés. Mais comme on a vu
précédemment que ces patients présentent un état clinique plus grave au départ, on ne peut
pas directement conclure que ce traitement est moins efficace.

_**Cellule 5 : **__Analyse selon le niveau de risque initial_
En séparant les patients selon leur niveau de risque initial, on obtient les résultats suivants :
Risque faible : 2,6 % d’hospitalisation sous AVX-7 contre 9,1 % sous traitement standard.
Risque modéré : 16,5 % contre 29,1 %.
Risque élevé : 51,3 % contre 68,6 %.
On remarque que, quel que soit le niveau de risque, le taux d’hospitalisation est plus faible
chez les patients traités par AVX-7. Les différences sont significatives car les p-values sont
toutes inférieures à 0,05.
Ces résultats sont donc inversés par rapport à ceux de l’analyse globale. C’est ce qu’on
appelle le paradoxe de Simpson, qui s’explique dans notre cas par la mauvaise répartition des
niveaux de risque entre les deux groupes.

_**Cellule 6 :**_ _Analyse selon les hôpitaux_
On constate que dans les quatre hôpitaux, le taux d’hospitalisation est toujours plus élevé
chez les patients sous AVX-7.
Les taux varient entre 27,3 % et 35,2 % pour AVX-7 et entre 15,1 % et 15,9 % pour le traitement
standard.
Cependant, même en séparant les patients par hôpital, on ne prend pas en compte leur
niveau de risque initial. Cette analyse n’est donc pas suffisante pour éliminer les facteurs de
confusion.

_**Cellule 7 :**_ _Régression logistique brute et ajustée_
Avant ajustement, on obtient un OR de 2,40 avec un intervalle de confiance à 95 % de [1,96 ;
2,94]. Cela montre que les cotes d’hospitalisation sont plus élevées chez les patients sous
AVX-7.
Après ajustement sur l’âge, le niveau de risque initial et l’hôpital, l’OR passe à 0,46 avec un
intervalle de confiance à 95 % de [0,34 ; 0,62].
On observe donc une diminution de 54 % des cotes d’hospitalisation associées au traitement
AVX-7. Le résultat est statistiquement significatif puisque l’intervalle de confiance ne contient
pas la valeur 1.
La différence entre l’OR brut et l’OR ajusté montre que les facteurs de confusion ont une
influence importante sur les résultats de notre analyse.

_**Cellule 8 :**_ _Sauvegarde des résultats_
Cette dernière étape permet d’enregistrer les résultats de l’analyse globale, de l’analyse par
niveau de risque et de l’analyse par hôpital dans trois fichiers CSV. Ces fichiers sont ensuite
regroupés dans un fichier ZIP afin de faciliter leur téléchargement.

### **Conclusion générale**

Au début de notre analyse, on a remarqué que le taux d’hospitalisation était plus élevé chez
les patients traités par AVX-7. Cependant, après avoir pris en compte le niveau de risque initial
et les autres facteurs de confusion étudiés, on obtient des résultats inverses.
Cela s’explique principalement par le fait que les patients ayant reçu AVX-7 étaient dans un
état clinique plus grave au départ que ceux ayant reçu le traitement standard.
Nos résultats suggèrent donc que le traitement AVX-7 est associé à une diminution des
hospitalisations après ajustement.

Cependant, comme il s’agit d’une étude observationnelle, on ne peut pas affirmer avec
certitude que cette diminution est directement due au traitement. Il peut également exister
d’autres facteurs de confusion qui n’ont pas été pris en compte dans notre étude.
Enfin, les résultats obtenus ne nous permettent pas de tirer des conclusions concernant la
mortalité, la tolérance ou les effets indésirables d’AVX-7.
