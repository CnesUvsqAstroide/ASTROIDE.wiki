# Requêtage de données scientifiques: “FITSOIDE”

## Groupe DataScale:

- ABID Soukaina
- ATTOUT Mohamed El Amine
- CHERKAOUI Malak
- EL IDRISSI Imane
- HAYANI Youssef
- LAKRAFLI Chaymae

## I. Etat d’avancement:

 ### Tâche                                                                

1. Remplacement de la librairie de la NASA par une autre équivalente par la libraire HEALPix en Java qui vient d’être publié par le CDS. (**CHERKAOUI Malak & LAKRAFLI Chaymae)**

2. La comparaison entre Spark-FITS et ASTROIDE (Cross match, organisation des données,performances). **(ABID Soukaina &  ATTOUT Mohamed El Amine)**                           

3. Intégration de Spark-FITS avec les fonctionnalités d’ASTROIDE pour permettre de choisir entre deux fonctions de requêtes distribuées (PARQUET ou FITS) et remplacer le chargement de données csv par une lecture de données FITS directement. **(HAYANI Youssef & EL IDRISSI Imane)**                             

4. Optimisation des requêtes : analyse syntaxique du langage.        

5. Optimisation des requêtes : analyse sémantique du langage.         

6. Optimisation logique.                                              

7. Optimisation physique avec les heuristiques.                       
  
  ### II. To do list:
  
To Do!!
- Lire le sujet et les références.

- Effectuer une comparaison entre Spark-FITS et ASTROIDE.

- Mettre en place le connecteur FITS pour le lire au lieu du CSV.

- Remplacer la librairie de la NASA par une autre équivalente : la librairie HEALPix en Java qui vient d’être publiée par le CDS.

- Installer le projet ASTROIDE sur nos machines (et Spark-FITS également?).

- Intégrer Spark-FITS à ASTROIDE.

- Optimiser les requêtes : analyse syntaxique et sémantique du langage. Il y a l’optimisation logique et physique (les heuristiques).

- Définir un type tableau multidimensionnel  et des requêtes de manipulation.

### III. Questions
* Est ce qu’on doit utiliser le format FITS au lieu du CSV et Parquet?

* Concernant la comparaison entre Spark-FITS et ASTROIDE. Quels critères de comparaison devons nous prendre en considération?

* L’optimisation étant inclue dans ASTROIDE, l’objectif est-il de l’inclure dans Spark-FITS également? 

* Pour l’optimisation physique avec les heuristiques. Avec quels algorithmes vous avez travaillé (Glouton, Recuit simulé, fourmis…)?

* Nous avons quelques questions en ce qui concerne la tâche du remplacement de la librairie HEALPix ;
Nous avons identifié les fonctions à remplacer dans le code d'ASTROIDE, elles sont les suivantes :
* _public long ang2pix(Pointing ptg)_
* _public static long ang2pixNest(int order, Pointing ptg)_
* _public static long[] neighboursNest(int order, long pix)_
* _public static RangeSet queryDiscInclusiveNest(int order, Pointing ptg, double radius, int fact)_
_dont deux constructeurs :_
* _HealpixBase(long nside_in, Scheme scheme_in)_
* _Pointing(double theta, double phi)_
Ce que nous avons compris :
- Pointing est une classe qui correspond aux coordonnées sphériques d'un point, elle est donné comme variable en paramètre à d'autres fonctions comme par exemple : ang2pix.

**Remarque 1 :** nous n'avons pas pu identifier un équivalent de cette classe dans la libraire Healpix du CDS.
- ang2pix permet de retourner le pixel qui contient un point sphérique donné, la fonction prend en paramètre une instance de type Pointing.

**LY:** La fonction ang2pix prend aussi deux floats (polymorphisme, voir la doc) et normalement retourne la même chose que hash. Voir https://healpy.readthedocs.io/en/latest/generated/healpy.pixelfunc.ang2pix.html

**Remarque 2 :** nous pensons que la fonction long hash(double lonRad, double latRad) est l'équivalent de ang2pix car d'aprés la doc : " Hash Returns the HEALPix hash value of the given coordinate at this object depth. "
LY: De ce que j'ai lu, oui. Un simple test aurait pu lever le doute (convertir lonRad et latRad en ipix, puis de ipix vers lonRad et latRad (qui doit pointer cette fois ci au centre). Il se peut que le long retourné ne soit pas identique pour les deux, mais ca n'a pas d'importance.

**Remarque 3 :** On a du mal à comprendre la notion "Nested" pour comprendre la différence entre ang2pix(Pointing ptg) et ang2pixNest(int order, Pointing ptg) qui n'est pas expliquée dans la doc.

**LY:** dans le premier cas, le roder est fixé par le constucteur de classe https://healpix.sourceforge.io/html/java/index.html?healpix/essentials/HealpixProc.html

**LY:** et dans le second cas, c'est une autre facon d'implementer comme paramétre d'une méthode d'une classe abstraite https://healpix.sourceforge.io/html/java/index.html?healpix/essentials/HealpixProc.html.

**Remarque 4 :** de même pour la fonction queryDiscInclusiveNest(int order, Pointing ptg, double radius, int fact) ; la doc ne mentionne pas ce que fait cette fonction.

**LY:** Un cone, toutes les cellules healipx STRICTEMENT à l'interieur sont candidates.

Pour la fonction long[] neighboursNest(int order, long pix) nous avons pu identifié comme son équivalent la fonction public NeighbourList neighbours(long hash) ; les deux retournent la liste des voisins du "pixel" donné en paramètre.
N'ayant pas beaucoup de connaissances dans le métier de l'astrophysique, nous rencontrons également des problèmes dans la compréhension de quelques mots techniques présents dans les librairies Healpix notamment pour des termes comme "HEALPix Hash Value", "depth" , surtout que le vocabulaire dans les deux librairies n'est pas toujours le même. 
Peut-être que les développeurs de la librairie du CDS pourraient nous aider à identifier les fonctions équivalentes à celles qu'on a pu relever?

**LY:** Ca aurrait êtait bien avant :-)