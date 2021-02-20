**FineReader 15 pour des dictionnaires de médecine, mémoire d’expériences acquises.**

Pour plus d’informations, on peut consulter la [documentation complète (en)](https://help.abbyy.com/en-us/finereader/15/user_guide/workwithocr) du logiciel, mais on trouvera ici des trucs et astuces acquis avec l’expérience, afin d’être au plus vite opérationnel au meilleur niveau de qualité.

La reconnaissance de caractères (OCR) résulte d’une chaîne de traitement avec plusieurs étapes où l’utilisateur peut apporter des optimisations, en fonction de ses sources et de ses objectifs.

![ops](https://user-images.githubusercontent.com/5686231/108426915-ac583c00-723c-11eb-8fc8-795de079d8fc.png)

* traitement des images de page [Modifier l’image]
* zonage automatique ou manuel [Analyser la page]
* dictionnaires de mots, entraînement à la reconnaissance de caractères [Reconnaître la page]
* exporter le texte [Enregistrer la page]


# Ouvrir un projet OCR et traitement des images

Le logiciel _FineReader_ se destine à son client principal, les bureaux, où il sert surtout à créer des pdf cherchables, son slogan est en effet « _ABBYY FineReader PDF : La solution PDF intelligente_ ». Notre utilisation est différente puisque nous souhaitons produire un document traitement de textes structuré (qui rentrera ensuite dans une chaîne XML-TEI). _FineReader_ propose une interface de numérisation soignée…

![FRMainWindow](https://user-images.githubusercontent.com/5686231/108483599-333c0180-729b-11eb-83ed-8a6d7d1ecde6.png)

mais il faut la trouver, sur l’écran d’accueil, chercher dans la barre Fichier / (Créer ou Ouvrir) projet d’OCR. Le chargement d’un paquet d’images pouvant être long, on conseillera de procéder par paquet de 100 images, dans l’ordre des pages [1-100], [101-200], [201-300] (ne pas commencer par 0 ou un multiple de 10, un livre commence toujours pas une page impaire).

![image1](https://user-images.githubusercontent.com/5686231/108424762-e3791e00-7239-11eb-96ed-d6dbc9d1f90e.png)

Avant de charger les premières images, il est important de décocher l’option « _Traiter automatiquement les images…_ », afin de maîtriser le moment où se déclenche l’opération. Les options de traitement cochées ci-dessous se sont avérées les meilleures pour l’instant. Il est nécessaire d’afficher les options avancées (explications : [ABBYY, traitement d’images, options avancées](https://help.abbyy.com/en-us/finereader/15/user_guide/scanoptions))

![image5](https://user-images.githubusercontent.com/5686231/108425239-79ad4400-723a-11eb-9043-80356169d656.png)

Note : le traitement optimal a été établi en fonction de l’évaluation fournie pas _FineReader_ lui-même, son pourcentage de doute (cf. plus bas). Un algorithme n’ajoute jamais d’information, la seule source d’information est la lumière frappant la page et un capteur (écouter par exemple le début de  ce [cours de Jean Michel Morel au collège de France](https://www.college-de-france.fr/site/stephane-mallat/seminar-2018-02-14-11h15.htm)). Les algorithmes de traitement d’image proposés par ABBYY retirent aussi de l’information lumineuse, mais relativement à la reconnaissance de caractères, il s’agit de bruit (ex : erreur de parallaxe).

Fausses bonnes idées testées qui n’améliorent pas la reconnaissance :

* conversion jpeg2000. La compression jpeg2000 (ondelettes) est meilleure que la compression jpg simple, car elle n’est pas matricielle mais épouse les arrêtes des images, ce qui paradoxalement rend des images de page de meilleure _qualité_ qu’un original bruité. Cependant, si l’image source a été initialement compressée en jpg simple, la compression jpeg2000 ajoute du bruit autour des artefact jpeg simple. Ces indices sont peu visibles pour l’humain mais troublent sensiblement l’OCR. Donc, si l’original est en jpg, surtout ne pas convertir dans un autre format, rien ne rendra les pixels qui n’ont pas été pris par le capteur, ou que la compression a perdu. 

![image14](https://user-images.githubusercontent.com/5686231/108485744-8b740300-729d-11eb-9978-e40ae963db51.png)

# Zonage

Pour ses clients principaux, _FineReader_ propose une [reconnaissance automatique des zones](https://help.abbyy.com/en-us/finereader/15/user_guide/editareas) d’une page, capable en théorie de distinguer les titres courants en tête de page, les notes de bas de page, les colonnes, les tables de données, ou même des tables des matières ; grâce à de l’[intelligence artificielle](https://pdf.abbyy.com/blog/finereader-powered-by-ai/) (des réseaux de neurones entraînés sur un jeu de documents représentatifs de leurs clients principaux). À l’usage sur des dictionnaires de médecine, cette _intelligence_ cherche à trouver toutes sortes de structures, jusque des tables de matières, qui ne sont pas présentes dans les pages. Pire, les colonnes sont parfois très mal découpées lorsqu’elles sont interrompues par des illustrations. Les algorithmes ont la fâcheuse tendance à vouloir continuer le flux du texte à l’horizontale sur la colonne de droite et non à la verticale dans la même colonne sous une image. Il en résulte l’ordre des lignes et des articles est très perturbé et doit être rétabli manuellement, sans compter une conservation très aléatoire des sauts de page. Il ne faut pas faire confiance aux zonage automatique du logiciel. Fort de cette expérience malheureuse, nous avons établi le protocole suivant pour chaque page :

* définir une zone de texte pour chaque colonne
* lancer la reconnaissance de caractère manuellement
* s’assurer que le texte en fin d’une colonne coule bien dans la suivante
* préfixer manuellement chaque début de page avec son numéro ex : [p. 589]
* s’il y a des illustrations dans la page, le logiciel voudra lire des caractères, même dans une gravure représentant un foie, il faut donc manuellement nettoyer les scories et raccrocher la dernière ligne avant une image à la première après (on peut, pour une édition numérique future, garder mémoire de l’emplacement de l’image avec convention ex : [fig. 47]).

(expliquer comment enregistrer des zones pour tout un document, à tout de même ajuster pour chaque page)

# reconnaissance des caractères

# Format d’export

# Conclusion
