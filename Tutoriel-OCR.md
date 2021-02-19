**FineReader 15 pour des dictionnaires de médecine, mémoire d’expériences acquises.**


Pour plus d’informations, on peut consulter [documentation complète (en)](https://help.abbyy.com/en-us/finereader/15/user_guide/workwithocr) du logiciel, mais on trouvera ici des trucs et astuces acquis avec l’expérience, afin d’être au plus vite opérationnel au meilleur niveau de qualité.

La reconnaissance de caractères (OCR) résulte d’une chaîne de traitement avec plusieurs étapes où l’utilisateur peut apporter des optimisations, en fonction de ses sources et de ses objectifs. Le logiciel permet l’intervention d’un opérateur pouvant ajuster les paramètres des opérations suivantes :

# Table of Contents

-

![ops](https://user-images.githubusercontent.com/5686231/108426915-ac583c00-723c-11eb-8fc8-795de079d8fc.png)

* traitement des images de page [Modifier l’image]
* zonage automatique ou manuel [Analyser la page]
* dictionnaires de mots, entraînement à la reconnaissance de caractères [Reconnaître la page]
* exporter le texte [Enregistrer la page]


# Ouvrir un projet OCR et traitement des images

Le logiciel _FineReader_ se destine à son client principal, les bureaux, où il sert surtout à créer des pdf cherchables, son slogan est en effet « _ABBYY FineReader PDF : La solution PDF intelligente_ ». Notre utilisation est différente puisque nous souhaitons produire un document traitement de textes structuré (qui rentrera ensuite dans une chaîne XML-TEI). _FineReader_ propose une interface de numérisation soignée…

![FRMainWindow](https://user-images.githubusercontent.com/5686231/108483599-333c0180-729b-11eb-83ed-8a6d7d1ecde6.png)

mais il faut la trouver, sur l’écran d’accueil, chercher dans la barre Fichier / (Créer ou Ouvrir) projet d’OCR.

![image1](https://user-images.githubusercontent.com/5686231/108424762-e3791e00-7239-11eb-96ed-d6dbc9d1f90e.png)

Avant de charger vos premières images, il est important de décocher l’option « _Traiter automatiquement les images…_ », afin de maîtriser vous-mêmes le moment où vous déclenchez l’opération. Les options de traitement cochées ci-dessous se sont avérées les meilleures pour l’instant. Il est nécessaire d’afficher les options avancées (explications : [ABBYY, traitement d’images, options avancées](https://help.abbyy.com/en-us/finereader/15/user_guide/scanoptions))

![image5](https://user-images.githubusercontent.com/5686231/108425239-79ad4400-723a-11eb-9043-80356169d656.png)

Note : le traitement optimal a été établi en fonction de l’évaluation fournie pas _FineReader_ lui-même, son pourcentage de doute (cf. plus bas). Un algorithme n’ajoute jamais d’information, la seule source d’information est la lumière frappant la page et un capteur (écouter par exemple le début de  ce [cours de Jean Michel Morel au collège de France](https://www.college-de-france.fr/site/stephane-mallat/seminar-2018-02-14-11h15.htm)). Les algorithmes de traitement d’image proposés par ABBYY retirent aussi de l’information lumineuse, mais relativement à la reconnaissance de caractères, il s’agit de bruit (ex : erreur de para)

Fausses bonnes idées testées qui n’améliorent pas la reconnaissance :

* conversion jpeg2000. La compression jpeg2000 (ondelettes) est meilleure que la compression jpg simple, car elle n’est pas matricielle mais épouse les arrêtes des images, ce qui paradoxalement rend des images de page de meilleure _qualité_ qu’un original bruité. Cependant, si l’image source a été initialement compressée en jpg simple, la compression jpeg2000 ajoute du bruit autour des artefact jpeg simple. Ces indices sont peu visibles pour l’humain mais troublent sensiblement l’OCR. Donc, si l’original est en jpg, surtout ne pas convertir l’image de page, rien ne rendra les pixels perdus . 

![image14](https://user-images.githubusercontent.com/5686231/108485744-8b740300-729d-11eb-9978-e40ae963db51.png)


