<table border="0">
  <tr>
    <td>
      <img src="https://github.com/CnesUvsqAstroide/ASTROIDE/blob/ly/Images_Rapport/27.PNG" align:"center">
    </td>
  </tr>
</table>

# Projet d’évaluation 2018 – 2019

# **Requêtage de données scientifiques: ASTROIDE**
<table border="0">
  <tr>
    <td>
      <img src="https://github.com/CnesUvsqAstroide/ASTROIDE/blob/master/Images_Rapport/1.PNG" align:"center">
    </td>
  </tr>
</table>

> **Réalisé par:**
* Mlle. ABID Soukaina
* Mr. ATTOUT Mohamed Elamine
* Mlle. CHERKAOUI Malak
* Mlle. EL IDRISSI Imane
* Mr. HAYANI Youssef
* Mlle. LAKRAFLI Chaymae


> **Encadré par:**
   *  Mme. ZEITOUNI Karine
   *  Mr. YEH Laurent



> _Année Académique: 2018-2019_



## Contexte générale du projet

  Récemment, divers systèmes basés sur Spark ont ​​été abordés par d'autres disciplines telles que les données géospatiales et en raison de la croissance exponentielle du domaine astronomique donné, les défis liés aux données astronomiques sont uniques. En effet, ces systèmes souffrent de plusieurs limitations en ce qui concerne les besoins en données astronomiques.


  Dans ce rapport, nous présentons des techniques pour le traitement des requêtes de données astronomiques en utilisant ASTROIDE afin d’aider les astronomes à tirer parti de la richesse des données astronomiques .

  On propose dans ce projet notre solution ASTRO-fits qui  prend en charge des opérateurs astronomiques complexes exprimés à l’aide de ADQL (astronomique Data Query Language), une extension de SQL couramment utilisée par les astronomes. 

  Spark-fits Un connecteur Spark pour le fichier FITS. propose des techniques d'indexation spatiale et de partitionnement pour mieux filtrer l'accès aux données , de lire des fichiers de formats fits, et  l’évaluation expérimentale basée sur des ensembles de données réels démontre que le cadre actuel est évolutif et efficace.

## **Remplacement de la librairie HEALPix NASA par HEALPix CDS**
### HEALPix

HEALPix est un acronyme pour Hierarchical Equal Area isoLatitude Pixelization d’une sphère. Comme son nom l’indique, cette pixellisation produit une sous-division d’une surface sphérique dans laquelle chaque pixel couvre la même surface que tous les autres pixels. 
Une autre propriété de la grille HEALPix est que les centres de pixels apparaissent sur un nombre discret d'anneaux de latitude constante. Ce nombre d'anneaux de latitude constante dépend de la résolution de la grille HEALPix [4].
<table border="0">
  <tr>
    <td>
      <img src="https://github.com/CnesUvsqAstroide/ASTROIDE/blob/master/Images_Rapport/2.PNG" align:"center">
    </td>
  </tr>
</table>

### Apport de HEALPix au projet ASTROIDE
La librairie Healpix est d’un grand intéret dans le projet ASTROIDE. De manière générale, elle a été utilisée pour transformer des coordonnées sphériques (bidimensionnelles), vers une valeur représentée par un identifiant de pixel.
Par la suite, cet identifiant est utilisé dans deux niveaux  :

* Partitionnement et indexation : 

L’identifiant HEALPix résultant de la linéarisation des données sphériques  est utilisé comme un index. L’avantage c’est que cela permet de préserver la localisation des données car les points voisins de l’espace bidimensionnel sont également proches dans l’espace unidimensionnel correspondant. 
Les points spatialement proches sont donc stockés dans les mêmes partitions ou dans des partitions consécutives.

* Optimisation et requêtage de données : 

La méthode de partitionnement et d’indexation implémenté dans ASTROIDE permet d’optimiser l'exécution des requêtes; d’une part elle permet de ramener une requête compliquée à une requête plus facilement et rapidement traitable (en substituant le détail de la position exacte par un numéro healpix), et d’autre part elle permet de regrouper les accès aux objets proches et ainsi d’éviter l'accès aux partitions non pertinentes et récupérer de manière efficace les données en fonction de la position spatiale.

### Remplacement de HEALPix NASA par HEALPix CDS

Pour réaliser cette tâche, il est nécessaire dans un premier temps d’identifier les parties du code ainsi que les fonctions pour lesquels la librairie à été utilisée. Dans un second temps, il est nécessaire de bien comprendre le contexte d’usage de ces fonctions et de cerner leur utilité. Une fois que c’est fait, l’étape suivante consiste à détecter leurs équivalents dans la librairie substitutrice pour finalement, concevoir comment implémenter cette substitution. 
Pour résumer, les étapes de cette tâche sont donc les suivantes :
* Identification des fonctions utilisées et compréhension de leurs utilités
* Identification des fonctions de substitution dans la librairie HEALPix du CDS
* Conception de la substitution
* Implémentation

**Identification des fonctions utilisées et compréhension de leur utilité**

La librairie a été utilisée dans 16 fichiers différents dans lesquels nous avons pu identifier six fonctions qui reviennent souvent dont deux constructeurs. Le tableau suivant résume ces méthodes, leurs utilités ainsi que les fichiers dans lesquels elles sont appelées. Il faut noter qu’il existe d’autres manières d’appeler les constructeurs mais c’est avec celle mentionnée dans le tableau qu’ils ont été appelés dans le projet.

<table border="0">
  <tr>
    <td>
      <img src="https://github.com/CnesUvsqAstroide/ASTROIDE/blob/master/Images_Rapport/3.PNG" align:"center">
    </td>
  </tr>
</table>
<table border="0">
  <tr>
    <td>
      <img src="https://github.com/CnesUvsqAstroide/ASTROIDE/blob/master/Images_Rapport/4.PNG" align:"center">
    </td>
  </tr>
</table>

**Identification des fonctions de substitution dans la librairie HEALPix du CDS**

Durant notre étude de la documentation de HEALPix CDS, nous avons remarqué que ces derniers n’utilisent pas les notions de Pointing, HealpixBase et Scheme en tant que classes ou types d’objets. Leur approche c’est plutôt de donner les coordonnées sphériques directement à une fonction de pixellisation, sans passer par un constructeur de point sphérique et de même pour l’ordre du schema. Ils ont implémenter une classe (HealpixNested) qui implémente les méthodes de base de Healpix sous le schéma NESTED. Pour résumer, nous avons élaboré le tableau suivant, qui fait le mapping entre HEALPix NASA et HEALPix CDS.

<table border="0">
  <tr>
    <td>
      <img src="https://github.com/CnesUvsqAstroide/ASTROIDE/blob/master/Images_Rapport/5.PNG" align:"center">
    </td>
  </tr>
</table>

# Intégration et partitionnement de Spark-FITS
## Introduction

Ce chapitre présente l’intégration de Spark-FITS dans ASTROIDE qui va nous  permettre de lire en plus du CSV, des fichiers FITS. Nous avons réussi à effectuer la lecture du fits, et nous avons fait un test avec un fichier .fits qu’on a généré avec un script à travers le Shell du connecteur du fits. Dans cette partie nous avons travaillé sur les jeux de données dans les liens ci-dessous:
* https://github.com/astrolabsoftware/spark-fits/tree/master/src/test/resources
* http://cdn.gea.esac.esa.int/Gaia/gdr1/gaia_source/fits/

## C’est quoi un format FITS?
### 2.1. La structure d’un fichier fits
Tout d’abord, on va définir le HDU qui représente une notion indispensable d’un fichier fits. Le HDU comme son nom l'indique, chaque HDU est constituée d'une unité d'en-tête au format ASCII suivie d'une unité de données. En réalité, l’unité de données peut avoir une longueur nulle et donc ne pas exister. Comme on peut le constater, l'en-tête consiste en une série d'enregistrements de mots-clés de 80 caractères de longueur fixe, le nom du mot-clé (8 caractères au plus) étant généralement suivi d'un signe égal, d'une valeur, puis d'un commentaire facultatif. Les premiers mots-clés de l'en-tête sont obligatoires et définissent le type et la taille des données qui suivent l'en-tête. Les mots-clés restants sont facultatifs et fournissent des informations descriptives sur les données ou le traitement du fichier.
<table border="0">
  <tr>
    <td>
      <img src="https://github.com/CnesUvsqAstroide/ASTROIDE/blob/master/Images_Rapport/6.PNG" align:"center">
    </td>
  </tr>
</table>
Un fichier de données au format FITS est constitué d'une ou plusieurs HDUs, chacune de ces HDU contenant deux parties : un en-tête lisible ASCII et un bloc de données binaires.
L'en-tête comporte une série de mots clés (header keywords) qui décrivent les données binaires de la HDU.

Le premier en-tête du fichier est appelé l'en-tête primaire (primary header). Les HDUs qui suivent la HDU primaire sont appelées extensions.
La HDU primaire doit forcément contenir un en-tête et peut contenir ou non des données binaires. Les extensions peuvent contenir indifféremment différents types de données tels que en-tête ASCII, tables binaires, images,...

L'en-tête est constitué de paires "mot clé / valeur" de longueur fixe 80 caractères. Le mot clé est généralement en majuscule. Certains mots clés de l'en-tête primaire sont obligatoires (appelés mandatory keywords).
Ces mandatory keywords sont : SIMPLE (T si le fichier est conforme au standard, F sinon), BITPIX (nombre de bits par pixel de données), NAXIS (dimension des données), NAXISn (nombre d'éléments dans la dimension n) et END (fin de l'en-tête).

A ces mots clés obligatoires, d'autres mots clés réservés (mais optionnels) peuvent être rajoutés comme DATE (date de création de la HDU), ORIGIN (Source de la création du fichier FITS), EXTEND (présence d'extensions ou non), DATE-OBS (date de l'observation), TELESCOP, INSTRUME, FILENAME, COMMENT,...

Enfin, de nouveaux mots clés peuvent être insérés dans l'en-tête (additional keywords). Ils doivent respecter le standard (longueur de la paire "mot clé / valeur" de 80 caractères) et ne pas rentrer en conflit avec les noms des mots clés obligatoires ou réservés. Après le mot clé END, le HDU peut se poursuivre avec des données binaires.

### 2.2. Pourquoi utiliser un fits au lieu d'un csv:
Ce format est couramment employé en astronomie car il permet d'associer les informations d'observations (les mesures sous forme binaire) et les métadonnées associées sous forme ASCII (informations sur le satellite qui observe, données déjà connues sur la zone d'observation...). Ainsi, lorsque l'on récupère un fichier FITS de provenance inconnue, on peut savoir, grâce à ses métadonnées, de quelle observation il s'agit.

FITS est généralement classé dans la catégorie "Format d'image". Mais ce format n'est pas aussi limité que les autres formats d'images classiques (matrices de points en 2D ou 3D, la troisième dimension étant utilisé pour le codage des couleurs) dans la mesure où il peut être de dimension arbitraire.
Ainsi, un fichier FITS peut contenir plusieurs en-têtes différents associés à une même image. De même, un seul fichier peut contenir plusieurs images (par exemple, une image représentée sous plusieurs longueurs d'ondes différentes).

##  3. Mise en oeuvre
Afin d’intégrer la lecture des fichiers fits à ASTROIDE, nous avons mis en place les étapes suivantes:
* Ajouter le connecteur spark-fits pour lire le fichier avec l'extension fits.
* Mettre à jour les fonctions du parseArguments pour accepter un nouveau paramètre hdu.
* Changer quelques paramètres dans l’exécution des requêtes:
    1. Ajouter un schéma avant le schéma de paramètre si elle existe (facultatif)
    2. Nous n'avons pas besoin de séparer le schéma si le fichier d'entrée n'est pas un fichier csv.
    3. Ajouter le paramètre hdu

**_Exemple :_**

 * Fichier Fits :

spark-submit --class fr.uvsq.adam.astroide.executor.BuildHealpixPartitioner [ --master ] <astroide.jar> -fs [ -schema ] [-hdu] [hdu] [infile] <outfile.parquet> [partitionSize] [healpixOrder] <name_coordinates1> <name_coordinates2> [boundariesFil]

    * hdu: (Header Data Unit), est le composant de plus haut niveau de la structure de fichier FITS (0,1,2 ..)
    * schéma: l’utilisation du schéma (schema.txt) est optionnelle.
    * suppression du séparateur
 
*  Le fichier .csv :

spark-submit --class fr.uvsq.adam.astroide.executor.BuildHealpixPartitioner [ --master ] <astroide.jar> -fs [ -schema ] [infile] <outfile.parquet> [partitionSize] [healpixOrder] <name_coordinates1> <name_coordinates2> [boundariesFil]

    * schéma: l’utilisation du schéma (schema.txt) est optionnelle.

Les captures ci-dessous montrent les modifications effectuées sur le code pour lire du format Fits.
La première figure concerne la mise à jour des fonctions parseArguments pour accepter le nouveau paramètre hdu:

<table border="0">
  <tr>
    <td>
      <img src="https://github.com/CnesUvsqAstroide/ASTROIDE/blob/master/Images_Rapport/7.PNG" align:"center">
    </td>
  </tr>
</table>
Sur le script ci-dessous nous avons changer l'ordre de parametres pour collecter theta et phi pour les requêtes de type Knn:
<table border="0">
  <tr>
    <td>
      <img src="https://github.com/CnesUvsqAstroide/ASTROIDE/blob/master/Images_Rapport/8.PNG" align:"center">
    </td>
  </tr>
</table>
La figure ci-dessous montre le changement de l'ordre de parameters pour collecter les cells:
<table border="0">
  <tr>
    <td>
      <img src="https://github.com/CnesUvsqAstroide/ASTROIDE/blob/master/Images_Rapport/9.PNG" align:"center">
    </td>
  </tr>
</table>

**Etapes d’exécution:**

Dans ce projet, nous avons trois types de requêtes (conesearch, KNN et … ) qui sont enregistrées chacune dans un fichier .txt.
Nous avons travaillé sur le jeu de données Gaia pour les deux types d’extension. Les deux fichiers gaia.fits et gaia.cvs représentent le même jeu de données. 

### 1- Requête de type “conesearch”:

Permet de récupérer des enregistrements à partir d'un catalogue de sources astronomiques.
Décrit la position du ciel et une distance angulaire, définissant un cône sur le ciel.
Renvoie une liste de sources astronomiques du catalogue dont les positions sont situées dans le cône

* **_Exemple:_**

La figure ci-dessous représente la première requête “conesearch” qu’on va exécuter pour les deux types de jeu données .fits et .csv:
<table border="0">
  <tr>
    <td>
      <img src="https://github.com/CnesUvsqAstroide/ASTROIDE/blob/master/Images_Rapport/10.PNG" align:"center">
    </td>
  </tr>
</table>

**1.1- Les données FITS:**

Pour partitionner le jeu de données Gaia d’extension FITS, nous exécutons la commande représentée dans la figure ci-dessous en lui donner le début et la fin ainsi que le nombre de pas enregistrés dans le fichier “SchemaGaiafits.txt”  ([0,0,79691776]).
<table border="0">
  <tr>
    <td>
      <img src="https://github.com/CnesUvsqAstroide/ASTROIDE/blob/master/Images_Rapport/11.PNG" align:"center">
    </td>
  </tr>
</table>
Après avoir partitionné les données Gaia.fits, on exécute la première requête par la commande sur la capture ci-dessous:
<table border="0">
  <tr>
    <td>
      <img src="https://github.com/CnesUvsqAstroide/ASTROIDE/blob/master/Images_Rapport/12.PNG" align:"center">
    </td>
  </tr>
</table>
Après l'exécution de la requête, nous avons obtenu le résultat suivant:
<table border="0">
  <tr>
    <td>
      <img src="https://github.com/CnesUvsqAstroide/ASTROIDE/blob/master/Images_Rapport/13.PNG" align:"center">
    </td>
  </tr>
</table>

**1.2- Les données CSV:**

Concernant le jeu de données gaia.csv, nous avons exécuter la requête de type conesearch par la commande ci-dessous:
<table border="0">
  <tr>
    <td>
      <img src="https://github.com/CnesUvsqAstroide/ASTROIDE/blob/master/Images_Rapport/14.PNG" align:"center">
    </td>
  </tr>
</table>
Ainsi que nous avons obtenu le résultat suivant:
<table border="0">
  <tr>
    <td>
      <img src="https://github.com/CnesUvsqAstroide/ASTROIDE/blob/master/Images_Rapport/15.PNG" align:"center">
    </td>
  </tr>
</table>

**=>** D’après l'exécution de la première requête sur le jeu de données Gaia: 
Pour le fichier gaia.fits, nous avons obtenu une seule partition dans un temps d’exécution de 109 secondes.
Pour le fichier gaia.csv, nous avons obtenu 4 partitions dans un temps d’exécution de 18 secondes.

### 2- Requête de type “KNN” search:

Centrer une fenêtre sphérique sur chaque pointes qu'il a grossi jusqu'à ce qu'il capture k échantillons (le plus proche voisin).

* **_Exemple:_**

La deuxième requête de type “KNN” search qu’on va exécuter pour les deux types de jeu données .fits et .csv:
<table border="0">
  <tr>
    <td>
      <img src="https://github.com/CnesUvsqAstroide/ASTROIDE/blob/master/Images_Rapport/16.PNG" align:"center">
    </td>
  </tr>
</table>

**2.1 Les données FITS:**

Après avoir partitionné les données Gaia.fits, on exécute la deuxième requête KNN par la commande sur la capture ci-dessous:
<table border="0">
  <tr>
    <td>
      <img src="https://github.com/CnesUvsqAstroide/ASTROIDE/blob/master/Images_Rapport/17.PNG" align:"center">
    </td>
  </tr>
</table>
Nous obtenons le résultat ci-dessous:
<table border="0">
  <tr>
    <td>
      <img src="https://github.com/CnesUvsqAstroide/ASTROIDE/blob/master/Images_Rapport/18.PNG" align:"center">
    </td>
  </tr>
</table>

**2.2- Les données CSV:**

Concernant le jeu de données gaia.csv, nous avons exécuter la requête de type KNN par la commande ci-dessous:
<table border="0">
  <tr>
    <td>
      <img src="https://github.com/CnesUvsqAstroide/ASTROIDE/blob/master/Images_Rapport/19.PNG" align:"center">
    </td>
  </tr>
</table>
Ainsi que nous avons obtenu le résultat illustré dans la figure ci-dessous:
<table border="0">
  <tr>
    <td>
      <img src="https://github.com/CnesUvsqAstroide/ASTROIDE/blob/master/Images_Rapport/20.PNG" align:"center">
    </td>
  </tr>
</table>

**=>** D’après l'exécution de la deuxième requête sur le jeu de données Gaia, nous avons remarqué qu’il n’y a qu’une seconde de différence au niveau du temps de l’exécution de la requête knn sur chacune d’extension (fits et csv) avec le même nombre de partition.

### 3- La requête cross match:

Implique de rechercher dans le second catalogue une contrepartie pour chaque objet du premier catalogue.
Basé sur la recherche dans le rayon en fonction des incertitudes de la position et le calcul de la distance angululaire.

* _**Exemple:**_
<table border="0">
  <tr>
    <td>
      <img src="https://github.com/CnesUvsqAstroide/ASTROIDE/blob/master/Images_Rapport/21.PNG" align:"center">
    </td>
  </tr>
</table>

**3.1 Les données FITS:**

Concernant le jeu de données gaia.csv, nous avons exécuter la requête de type cross match par la commande ci-dessous:
<table border="0">
  <tr>
    <td>
      <img src="https://github.com/CnesUvsqAstroide/ASTROIDE/blob/master/Images_Rapport/22.PNG" align:"center">
    </td>
  </tr>
</table>
Ainsi que nous avons obtenu le résultat illustré dans la figure ci-dessous:
<table border="0">
  <tr>
    <td>
      <img src="https://github.com/CnesUvsqAstroide/ASTROIDE/blob/master/Images_Rapport/23.PNG" align:"center">
    </td>
  </tr>
</table>

**3.2 Les données CSV:**

Pour les fichiers d’extension .csv, nous avons exécuter la requête de type cross match par la commande ci-dessous:
<table border="0">
  <tr>
    <td>
      <img src="https://github.com/CnesUvsqAstroide/ASTROIDE/blob/master/Images_Rapport/24.PNG" align:"center">
    </td>
  </tr>
</table>
Ainsi que nous avons obtenu le résultat suivant:
<table border="0">
  <tr>
    <td>
      <img src="https://github.com/CnesUvsqAstroide/ASTROIDE/blob/master/Images_Rapport/25.PNG" align:"center">
    </td>
  </tr>
</table>

**=>** D’après l'exécution de la requête cross match, nous avons constaté qu’il y a une grande différence au niveau du temps d’exécution, pour le fichier fits nous avons 18 secondes et pour le fichier csv, nous avons obtenu une réponse de 72 secondes. 

### 4. Synthèse: Comparaison entre ASTROIDE et SPARF-FITS

* En terme de temps d'exécution : on voit une grande amélioration lorsqu'on lit les données à partir d’un fichier FITS, temps d'exécution est réduit à 50 % pour la requête la plus coûteuse “cross matching”.

* En terme de temps de partitionnement: Partitionnement des fichiers FITS prennent plus de temps que des fichiers CSV.

* Nombre de partitions: En gardant les mêmes paramètres, avec FITS on a plus de partitions(4 partitions pour CSV et 8 partitions pour FITS) 
→ On bénéficie du parallélisme.

* Remarque:

Scheduling peut prendre plus de temps que le temps d'exécution réel quand on a beaucoup de partitions.


# Conclusion et perspectives :

  Dans cet article, nous avons présenté un module de traitement de requêtes qui améliore l'exécution de requêtes astronomiques à l'aide de ASTROIDE, un cadre de traitement astronomique en mémoire. ASTRO-fits atteint l’évolutivité astronomique indexation et partitionnement,  optimiseur efficace.

 ASTRO-fits est une solution réalisable destinée à être utilisée par des astronomes ou comme support pour d’autres services en tant que services virtuels. observatoires ou outils graphiques.

Durant notre travail, on a rencontré quelque problèmes qu’on peut les résumer comme suit:

Pour la partie de changement de librairie healpix de la NASA par celle de CDS (centre observatoire de Strasbourg), afin de comprendre l’utilité des fonctions utilisées et identifiées les fonctions de substitution dans la librairie du CDS.
Code ASTROIDE est sans commentaires, et on était pas très familiarisé avec le langage scala.
Absence du code java de la librairie HEALPix NASA.

Dans les futurs travaux nous proposons une amélioration à cette approche, une  perspective intéressante consiste l'utilisation d’un compilateur ou d’une image jupyter , qui aide à identifier le type de requête(KNN, conesearch ou cross-match) automatiquement, outil, qui faciliterait les expériences, mais donnerait également un aperçu du processus d’optimisation.

# Références:
<ol>
<li> http://perso.prism.uvsq.fr/users/zeitouni/papers/SIGSPATIAL2018_Preprint.pdf
<li> https://github.com/CnesUvsqAstroide/ASTROIDE
<li> https://github.com/astrolabsoftware/spark-fits/commits?author=JulienPeloton 
<li> https://healpix.sourceforge.io/html/java/index.html
<li> http://cdn.gea.esac.esa.int/Gaia/gdr1/gaia_source/fits/
<li> http://www.stsci.edu/documents/dhb/web/c02_datafiles.fm2.html 
</ol>

<table border="0">
  <tr>
    <td>
      <img src="https://github.com/CnesUvsqAstroide/ASTROIDE/blob/master/Images_Rapport/26.PNG" align:"center">
    </td>
  </tr>
</table>