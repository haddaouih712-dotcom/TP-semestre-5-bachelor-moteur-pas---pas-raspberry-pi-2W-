# TP-semestre-5-bachelor-moteur-pas---pas-raspberry-pi-2W-


Rapport stratégique en programmation embarquée


SUIVI DES TÂCHES 

À faire pour la séance 
Prendre de meilleures photos pour le rapport 
Technique à utiliser camscanner 
Poser des questions au professeur après avoir cherché 
Recherche 1: n est pas une bibliothèques (tuto à une erreur (c est plutôt from line_detector import * 
+Inverser line et détecter 
+ coïncide avec la création de la variable position 


On a créée une partie de suivi des taches : un petit planning de ce qu’on va faire
Pourquoi une partie “Suivi des tâches” ?

On est en équpe de 2 et la personne qui veut le faire, le fait. Mais comment assurer une bonne réparition des taches.


Cette partie  “Suivi des tâches” nous permet :
d’entrer dans le bain rapidement 
de visualiser ce qu’on a faire 
d’assurer une progression régulière du rapport sur différents plans 
d’éviter de nous attribuer trop de travail à faire sur le moment. Ce qui peut être contre productif et très fatiguant. Ce qui nous permet d’ailleurs de tenir sur la durée et de progresser souvent.

Cette partie est très intéressante et pourrait décupler notre efficacité.

Pourquoi le placer tout en haut ?
Placer cette partie tout en haut permet de revenir sur le bain rapidement et de savoir ce qui nous reste.

	

Pour les chaque sessions de travails  on devrait à chaque fois : 
Se référer à des stratégies dont la stratégie de résolution de problèmes à développer.
mettre à jour et trier le rapport petit à petit 
push le dossier à jour sur github
prendre du recul sur sa manière de travailler et proposer des solutions 
Suivre notre efficacité (le but ici pour l’instant est de ne pas resté bloqué et nous inviter à s’efforcer de prendre des initiatives préalablement réfléchi)
refaire les captures d’écrans et vérifier la cohérence de nos réponses par nos résultats actuels suite à nos expérimentations.



Il y souvent des taches non prévus et cela sera marqué afin d’y revenir en débrief précisément et alimentera la stratégie de recherche.


Avant la prochaine séance 
	
session de travail 1 ( le 3 octobre)
préparer le code en programmation 
Savoir comment ajouter des photos sur github





prochaines étapes 
	simuler la raspberry et les capteurs à verser des logiciels
		https://velxio.dev/editor

	Répondre aux questions 
	améliorer sa compréhension sur github et savoir mieux l’utiliser 
	ajouter des photos 








Réponse aux questions de réflexions 



Questions 1 : Notez le hostname et le nom d'utilisateur choisis. Pourquoi est-il nécessaire de définir ces informations avant le premier démarrage d'une Raspberry Pi utilisée sans écran ?

Notre hostname est : C106-MH-WA
Notre identifiant est : userwm.
MDP : 1234@

Définir ces informations permet de configurer la carte SD. En configurant la carte SD, on donne un identifiant et un mot de passe pour s’identifier. Ce qui permet de ne pas laisser n’importe qui se connecter surtout quand plusieurs Raspberry sont connectés. D'ailleurs en configurant, on pourra connecter le Raspberry à un appareil via le même Wifi que notre ordinateur. Ce qui permettra de connecter via SSH ou UART plus facilement à notre ordinateur et notre Raspberry.

Question 2 : Expliquez pourquoi TX est relié à RX et RX à TX. 

Dans notre cas on a une communication série asynchrone par 2 appareils (Le pcb et la Raspberry). Les deux appareils un moment devront échanger des données.  Lorsqu'un appareil envoie un signal en même temps et que TX est relié avec RX et RX à TX, cela évite que des signaux entrent en conflit. Ce qui évite la perte de données. On est sûr de l’avoir bien reçue. TX (transmit) correspond en effet au transmetteur et RX(receive) au récepteur.
TX relié à RX et RX à TX permet une communication entre les émetteurs TX et récepteur RX. Ce qu’on appelle full-duplex.

Le second appareil va devoir envoyer un signal pour confirmer la réception du signal du premier appareil. 

Question 3 : Expliquez le rôle de GND dans cette liaison. 

Le GND est la masse du circuit, la référence applicable pour tous les signaux. Il ferme le circuit électrique par un retour du courant. Il permet de conserver la stabilité et le bon fonctionnement du circuit électrique.
Les signaux UART ont besoin du GND pour être bien interprétés par les cartes électroniques.

Question 4 : Que signifie le réglage 115200 8N1 ? 

Le réglage 115200 8N1 est appelé BAUD rate. Il correspond à la vitesse de transmission en bits par seconde. Baud est une unité de mesure pour quantifier l'envoi de données sous des bits soit des 0 ou des 1.

Le 8 signifie que les données sont découpées en groupes de 8 morceaux (par paquet de 8 bits)
Le N signifie qu'il n'y a pas de vérification pour savoir si l'information a été déformée.
Le 1 sert à indiquer la fin de la transmission d'un caractère. Cela est très souvent utilisé pour l’UART.


Question 5 : Pourquoi ne faut-il pas connecter la broche 5 V de l'adaptateur aux GPIO de la Raspberry Pi ?
Il ne faut pas connecter la broche 5 V de l'adaptateur aux GPIO de la Raspberry Pi car cela risque d’endommager la Raspberry Pi , il ne peut pas supporter 5V. Il peut supporter au maximum 3,3 V.

Question 6 : Que se passe-t-il si le terminal série est configuré à une autre vitesse que la Raspberry Pi ?

Lorsqu'on envoie des instructions de la Raspberry PI au PCB la communication ne va pas se faire et les données peuvent être corrompues.

Question 7 : Dessinez un schéma de câblage représentant le shield utilisé. 

Comparez la connexion UART et la connexion SSH : quels équipements et quelles configurations sont nécessaires dans chaque cas ? Donnez un avantage et une limite à chaque méthode. 

Pour l'UART
Les équipements nécessaires sont : 
Une Raspberry Pi 
Une carte microSD 
Un adaptateur UART-USB 3,3V 
Un terminal série minicom

Les configurations nécessaires sont :
La connexion physique (TX/RX/GND)
L’ajout des paramètres de baud rate
L’écriture de la carte microSD 
L’installation de Minicom sur le terminal 

Un avantage est que tu as accès directement à la Raspberry sans devoir passer un réseau vu que la connexion UART est physique.

Il est donc limitée par la distance physique des câbles qui ne peut pas dépasser quelques mètres pour ne pas perdre le signal. 
 

Tandis que pour le SSH 
Les équipements nécessaires sont :
Une Raspberry Pi 
Un routeur ou un réseau Wifi fonctionnel
Un terminal classique (par exemple : l’invite de commandes)

Les configurations nécessaires sont pour le SSH :
Un réseau fonctionnel
Une authentification par clé SSH ou par mot de passe 
La connexion SSH est une connexion via réseau. On n’a pas besoin d’un cable de plusieurs mètres, très utile pour l’embarquée. 

Néanmoins la connexion SSH est donc totalement dépendante du réseau informatique. Si le Wi-Fi ou le routeur tombe en panne, le réseau est inutilisable et donc la connexion SSH ne peut pas se faire.



Question 8 : Notez l'adresse IP obtenue. Avez-vous accès à internet ? 

en attente de résoudre le problème.  
Notre Raspberry semble avoir accès à internet.(à clarifier)



Question 9 : Pourquoi la commande sudo fonctionne ici ?

La commande Sudo marche sur la Raspberry parce qu'on est un super utilisateur (un utilisateur qui a tous les droits) sur la Raspberry.

Avant la connexion avec la Raspberry 
Lorsqu'on envoie une commande, la commande atteint uniquement la zone accessible par défaut mais n'atteint pas les autres même si la commande sudo existe. C'est à ce moment-là que tu trouves comme réponse une “commande introuvable ou ‘permission denied”.

Avant la connexion avec la raspberry notre terminal pouvait exécuter des commandes pour notre ordinateur Linux. Le moment où on s'est connecté les commandes suivantes s'envoyaient à notre Raspberry dans laquelle on est le super utilisateur. On remarque que le terminal envoie des commandes à partir du moment où on observe myuser@myhost~   avant l'endroit où on commence à écrire.







Question 10 : Où se trouve la clé privée ? Où se trouve la clé publique ? Pourquoi la clé privée ne doit-elle pas être copiée dans ~/.ssh/authorized_keys ? Quel est le rôle de authorized_keys ? Quelle différence faites-vous entre le mot de passe du compte Raspberry Pi et la phrase secrète de la clé privée ? Pourquoi faut-il tester une nouvelle connexion avant de désactiver l'authentification par mot de passe ? Quels droits doivent avoir les dossiers et fichiers .ssh pour limiter les risques ?



Réflexion Répondez aux questions suivantes :

Pourquoi un moteur ne doit-il pas être branché directement sur une broche GPIO ?
Quelle différence y a-t-il entre une adresse I2C et une sélection de périphérique SPI ?
Pourquoi une communication UART nécessite-t-elle d'accorder le débit entre les deux appareils ?
Pourquoi les programmes des TP doivent-ils toujours fermer ou nettoyer les interfaces matérielles ?
Quel est le rôle d'un driver et que gagne-t-on à séparer main.py, config.py et le driver ?
Pour chaque TP suivant, indiquez l'interface et la bibliothèque principalement utilisées : LSM6DSOX, MCP3208 et TMC2225.
Livrable
Ajoutez au compte rendu :

le résultat de l'installation et du test des imports ;
le résultat de la détection I2C et de la présence du périphérique SPI ;
le schéma des interfaces utilisées dans les TP suivants ;
les réponses aux questions de réflexion.


Pourquoi une mesure sur deux octets doit-elle être interprétée en complément à deux ?
Comment reconnaît-on qu'une valeur signée est négative ?
Pourquoi faut-il activer BDU avant de lire les six octets d'un bloc de mesures ?
Quel est le rôle de l'auto-incrément d'adresse IF_INC ?
Que peut-on déduire si le capteur répond à l'adresse 0x6B mais pas à 0x6A ?

Réflexion Dans votre compte rendu :

Quelle valeur d'accélération doit-on observer approximativement sur un axe aligné avec la gravité lorsque le capteur est immobile ?
Pourquoi les angles calculés avec atan2 sont-ils plus robustes qu'un simple rapport entre deux axes ?
Quelle est l'influence de READ_DELAY sur la fréquence d'affichage et la charge du processeur ?
Que se passe-t-il si la plage FS_2G est dépassée ? Proposez une configuration adaptée à des mouvements plus brusques.

Pourquoi la valeur maximale d'un ADC 12 bits est-elle 4095 et non 4096 ?
Quelle tension correspond à une mesure brute de 2048 avec vref = 3.3 V ?
Quel serait l'effet d'une mauvaise valeur de vref sur les tensions calculées ?
Pourquoi faut-il vérifier le numéro du canal avant de construire la commande SPI ?





Suivi de la progression 
 
Séance 1  ( date à mettre et heures)
On a suivi les étapes pour configurer notre carte SD, on a choisi le bon modèle, le bon modèle d’exploitation et on a écrit sur la carte SD les instructions. On a ensuite choisi notre hostname ainsi que notre identifiant et notre mot de passe. Ensuite on a suivi les instructions en mettant les codes dans le fichier config.txt. On a ensuite utilisé un adaptateur UART - USB de 3,3 V pour connecter la Raspberry Pi Zero W au PC. 

On est désormais bloqué à la connexion login. 


Séance 2 : 

De 8h à 9h :
On a branché le câble USB avec l'adaptateur USB-UART et notre PC. On s’est renseigner sur le datasheet de la pi zéro 2W pour mieux comprendre 

On a identifié le modèle de la raspberry pour voir ses pins. Puis on a identifié les pins contenant UART TX ET UART RX et des GPIO, l'alimentation 5V/3,3V et le GND.


Datasheet de la Raspberry Pi zéro 2 W



On a vérifié qu'on a mis les bons fichiers On s'est assuré de bien remplacer user par notre utilisateur. Une fois avoir accédé au terminal et lancez la commande min 

On a avait toujours le message login incorrect. 


Comme initiative, on est retourné aux étapes précédentes : la réécriture de ma carte microSD.
On a suivi encore une fois les étapes de réécriture de la carte en faisant attention de bien noter le login, hostname et mot de passe. On a appelé le professeur pour qu'il confirme la réécriture.

9h à 10h 
On a fait plusieurs tests pour bien instaurer les fichiers user et conf. 
On a essayé de remettre les fichiers user conf et conf en changeant la clé. Puis on a essayé de changer de remettre notre utilisateur par monuser. On a essayé cette fois-ci de déplacer les fichiers “conf.txt” et “userconf.txt” sur l'ordinateur de la salle et non sur nos ordinateurs. Ceux-là ne marchaient toujours pas. 

Initiatives
On a demandé à un camarade et on a testé à partir d'une autre clé USB pour visualiser l'utilisateur.

On a compris qu'on devait revenir à l'étape du début et essayer de réécrire la carte micro SD avec un utilisateur et mot de passe différent. 
10h-11h
Le login est toujours incorrect. On a réécrit la carte microSD. Cette fois-ci on a suivi les étapes attentivement pour ensuite arriver à la confirmation du login pour confirmer notre écriture sur la carte. On attend le prof et en attendant on poursuit la compréhension et le développement des questions.
On a essayé d'utiliser un identifiant et un mot de passe plus simple et le login était toujours incorrect et ne marchait pas.

On a émis comme hypothèse que c'était un problème de clavier d'après l'IA.
On a essayé de changer les lettres pour adapter au clavier d'une autre langue possible et on a toujours login incorrect.

Après la demande d'aide d'un camarade qui a réussi, on a compris que le login provenait du téléchargement de minicom.

Quand on a réessayé encore de lancer la commande Sudo apt update par exemple, un message d'erreur d'affichage dans le terminal 


“sudo : I'm sorry, student. I'm afraid I can't do that” 

On a compris qu'il fallait suivre à la lettre chaque étape dont l'étape du téléchargement de minicom.

séance 3 : 

on a essayé de reflasher la carte et de revoir chaque ligne du tutoriel sur moodle.


après avoir exécuté la commande pour télécharger “minicom” avec comme erreur sudo : I'm sorry, student. I'm afraid  I can't do that”, on a compris après avoir demandé au professeur que minicom était déjà téléchargé. On croyait que le problème venait d’ici. On a ensuite poursuivi les recherches.


On a réessayé plusieurs fois de mettre le bon fichier pour ‘userconf.txt” et “conf.txt” mais cela ne marchait pas.

On a alors décidé de revenir tout au début et de réécrire la carte On a compris que le problème était le wifi. On avait choisi la wifi de eduroam et non la wifi de la salle. Ce qui explique pourquoi on a avait “login incorrect".


En continuant les exécutions de commandes pour configurer la wifi, on a rencontré un autre problème. On n'arrivait pas à trouver l'adresse IP de la Raspberry après l'exécution de la commande “ip a”. 


L'adresse IP est 10.10.3.255 de la ligne inet 10.10.2.186/23 brd 10.10.3.255 scope global noprefixroute wlan0.


Après des recherches de l'adresse IP, on a appris que l'interface WI-FI (wlan0) ne semble pas connectée au réseau de la salle. Ce qui explique pourquoi l'adresse IP de notre raspberry ne s'était pas affichée après avoir exécuté la commande “ip a”. On a essayé de relancer la raspberry par la commande “sudo reboot”.

On a refait la même manipulation.
Le problème était peut-être un manque d'adresse IP dans le WIFI. C'est peut être pour cela qu'on n'arrive pas à se connecter.

Attendant que le professeur essaye de résoudre, on a essayé d’installer un firmware pour mettre à jour les pilotes wifi et cela n’a pas fonctionné.


Après avoir fait ip a avec le problème résolu par le professeur 
On a eu cette fois-ci :


“userwm@C106-MH-WA:~$ ip a
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute 
       valid_lft forever preferred_lft forever
2: wlan0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
    link/ether 2c:cf:67:9d:2a:34 brd ff:ff:ff:ff:ff:ff
    inet 10.10.2.186/23 brd 10.10.3.255 scope global noprefixroute wlan0
       valid_lft forever preferred_lft forever
    inet6 fe80::2ecf:67ff:fe9d:2a34/64 scope link proto kernel_ll 
       valid_lft forever preferred_lft forever
userwm@C106-MH-WA:~$ “.


On a exécuté la commande “ssh userwm@C106-MH-WA.local” et le terminal a affiché le message   “Connection refused”.

On a essayé cette fois-ci de mettre l'adresse IP à la place de ‘notre_nom_de_hôte.local@adresseip”
 
Pour l'instant on ne sait pas si on a accès à internet et on n’a pas identifié l’adresse IP de la Raspberry. On est bloqué à cette étape depuis une trentaine de minutes 

Séance 4 à notre domicile (de 22h à 22H45) 


On a identifié les critères possibles de notations 
	Conserver une rigueur, une clarté et une présentation professionelle aux dossiers et à nos codes 
	Réponse aux questions bonnes, claires et synthétiques
	Partager proprement et clairement l’évolution avec des indicateurs précis
Suivre nos travaux er progrès de près comme de loin 
	Exprimer bien nos ressentis et idées 
Conceptionner des stratégies 
Expliquer nos erreurs
Pouvoir initier à partir de notre dossier n’importe qui grâce à d’expériences vécues, au partage de techniques de recherches, sur la programmation embarquée et essayer de gagner le temps des autres en réflexions,  en suivant notre dossier et en écoutant des conseils.
Aboutir à des réalisations par suivre les instructions du professeur
	Ajouter une touche personelle au dossier 
	Informer régulièrement le professeur 
bien utiliser github


Chez nous, on trie le dossier et on répond du mieux qu’on peut aux questions. 

Pour l’instant on a divisé notre dossier en 3 parties : 

La réponse aux questions 
Notre suivi de progressions 
Nos idées à trier


On a identifié nos points faibles sur notre progression :
	
points faibles recensés : 
absence de feedback globale après une séance de travail sur la forme et le contenu du dossier mais aussi sur l’investissement qu’on porte pour se former en programmation embarquée
développer une stratégies solides résolutions de problèmes techniques (dont une répartition des taches en équipe) afin d’éviter de dépendre trop du professeurs face à des problèmes techniques ou par manque de rigueur de suivi et écoutes de consignes.
Prendre des meilleures captures d’écrans 
Faire une bibliographie et table des matières par thème
améliorer le rendu visuelle du dossier pour qu’il soit agréable à lire. Comment ? Par élaborer petit à petit un réseau de connaissances interconnecté issue des questions.
Il faudrait aussi améliorer la clarté des réponses. Il faut s’assurer aussi que nos réponses soient correctes, cohérentes et synthétiques. 


C’est alors qu’on va créer une quatrième partie qui est la stratégie de recherches

On a donc 4 parties pour le dossier.

séance 6 en dehors des cours 3 oct. 2026 de 15h50 à 16h50 
réflexion sur la gestion des tâches 
Avancement dans les questions de réflexions 
Triage du dossier
Ressenti :
N'ayant plus accès à nos équipements pour continuer le TP malgré notre volonté de vouloir prendre de l’avance, on a eu l’occasion de  
vraiment prendre notre temps pour bien comprendre 
reprendre plaisir sur ce qu'on faisait. Auparavant on était bloqué. Ce qui n'était pas vraiment agréable.

Finalement, pour que ça soit toujours  agréable même quand on serait bloqué, on pourrait continuer à exposer nos réflexions, nos expérimentations et remettre en défi davantage nos stratégies de recherches tout en mettant bien en forme le tout. 

D’ailleurs on a remarqué que bien répartir les tâches entre nous et sur la durée faciliterait la tâche. La stratégie de recherches paraît ambitieuse. Pour l’instant, on n’a pas réussi à accomplir complètement cette stratégie de recherches. Il est à revoir pour la prochaine fois.
 





À FAIRE : Phase de reorganisation pour mise en application

Message d’erreurs identifié





Stratégie de recherches
Pour les prochaines séances, on devrait à chaque fois : 
Se référer à des stratégies dont la stratégie de résolution de problèmes à développer.
Suivre notre efficacité (le but ici pour l’instant est de ne pas resté bloqué et nous inviter à s’efforcer de prendre des initiatives préalablement réfléchi)
refaire les captures d’écrans et vérifier la cohérence de nos réponses par nos résultats actuels suite à nos expérimentations.
Le choix de cette couleur pour le titre “Pour les prochaines séances, on devrait à chaque fois” et le fond de ce titre permet de le reconnaître facilement 



sénaces 3 en dehors des cours 
test d’un logiciel de simulation 
génération de clé
voici la phrase
	 La raspberry peut marcher 


Reprise 
Mon coéquipier a arrêté les etudes. Je suis donc face au projet, tout seul. Et c'est pour ça que la stratégie de travail va devoir changer. Je ne vais plus devoir répartir les tâches avec quelqu'un ou bien vouloir déléguer une tâche. 

J'opte ensuite une autre stratégie pour pallier à cela

J’ai commencé à développer une toute autre stratégie.

Cette stratégie se base sur un micro-planning. 

Par exemple, toutes les 15 minutes, je change de mission.

Précisément, je vais alterner les missions, le rapport et la réalisation technique, pour commencer. 
Pourquoi ?
Ceour éviter d'être bloqué trop longtemps sur la tâche, ce qui me force un peu à rester productif. Et à essayer d'avoir des résultats. Souvent, quand on reste bloqué sur une tâche, il pourrait avoir tendance à être moins efficace et à se laisser aller et à ne pas essayer de se surpasser. Et cette technique aiderait à se surpasser.




8h45 | 
9h15 | 

Limites de la stratégie 
Cette stratégie peut soulever des limites lorsqu'une tâche a besoin qu’un autee tache soit nécessairement accompli 

Essais de la stratégie au plus simple 

C'est pourquoi, je vais commencer au plus simple avec seulement deux tâches non forcement dependantes, c'est-à-dire rédiger le rapport et avancer dans la partie technique. On va essayer d'alterner par des sessions de 15 minutes

Exemple 
8h45 | redactiondu rapport Technique 


Ressenti

Mentalement, cela a été difficile de rompre une tâche. Comme ça, après avoir bien avancé.

Mais à mon avis, On peut voir des limites. Une limite, c'est un avantage. La limite... Et que... Oui, je vais regarder tout ça. Moi, je vais le dire. La limite est que ela peut nuire à une concentration optimale. 

Néanmoins, comme avantage à soulever et que cela nous permet d'être davantage productifs. d'une autre manière, mais aussi nous permet de travailler sur un suivi solide à la reprise. 

Cette stratégie est davantage intense. Mais est-ce que cela permettrait un meilleur avancement ? 

Feedback
J'ai bien avancé dans le rapport ici. Mais je me suis pas assez concentré sur la réponse aux questions.



La stratégie des 15minutes ouvre la voie à une autre stratégie à déployer pendant les sessions technique : Le graph en papier.

Le graphe consiste à émettre des idées et à les organiser de manière stratégique.

La contrainte que j'ai rencontrée est que cela n'est pas présentable pour d'autres personnes, surtout si c'est pour enseigner.

Je dois donc le mettre en application, mais comment assurer l'application de présenter des résultats sur papier sachant que je possède depuis longtemps des difficultés à présenter de manière claire, depuis des années.

La solution est de le réaliser en numérique à mon avis : la meilleure solution pour le moment , En effet, d'après expérience en tant que responsable Wiki et d'après le conseil de l'alumni Ousmane, effectuer sur numériques les explications profondes pourrait être plus simple et permettrait de modifier des informations. 

Également, on risque de garder tout de même des explications en cas de corruption des des illustrations.

Néanmoins, réaliser sur papier pourrait permettre plus facilement de réaliser des graphiques, des schémas et aussi de proposer l'approche par graphe plus facilement. 

L'approche par graphe, m'aide beaucoup à avoir de nouvelles idées, à m'organiser, mais aussi à innover.


comme idée que j'aimerais réaliser est qu' avant le 15 décembre, et la réalisation d'un software, un logiciel, qui permettrait de développer mes démarches techniques et rédactionnelles, tout en permettant de communiquer. Mes recherches, mes expérimentations, et tout en permettant d'avancer.

Utiliser les liens pour naviguer entre les pages. Je n'ai pas la solution sur le site. d'organiser mes connaissances.

Il faudra donc que je me forme extrêmement bien sur github pour bien utiliser cette approche.


Séance TP1 

Je n'ai pas commencé directement le TP5, le TP noté. J'ai plutôt essayé de retravailler le TP5 où il y avait des blocs de code auxquels je pouvais travailler, notamment le RPI.GPIO. Ou encore j'ai retravaillé le TP1 vu que j'avais un retard énorme concernant la préparation de la rasbille.


J'ai essayé de travailler sur des blocs de code.

J'ai réalisé un plan pour travailler sur le projet. Comme stratégie, c'est de noter sur une feuille à travers une grande carte mentale pour la partie développement de compétences et compréhension du code, ainsi que des composants. Il y a une autre partie qui correspond à la partie planning. Ici, je pose des deadlines pour éviter de passer trop de temps sur les tâches. Et de pouvoir maintenir une certaine productivité.et une certaine activité sur les efforts. Et aussi, il y a une autre carte, une grande carte mentale qui propose sur... Sur la représentation. simplifié.de toutes les cartes mentales. Également dans la grande carte mentale de développement de compétences, il y a une sous-carte mentale. Toute petite qui correspond à une map qui permet de visualiser les différents titres et de pouvoir les interconnecter. Aussi on peut encore voir une autre partie, une autre grande part mentale qui correspond à la partie organisationnelle, la partie plutôt méthode de travail utilisée. Il s'agit ici de toute la remise en question de comment je vais procéder pour les recherches de manière guidée, mais aussi de manière libre. Pour permettre une amélioration des méthodes de travail. Et de compréhension.passant un sujet complexe.


Si je me suis remis dans le bain, j'ai essayé de me remettre dans le banc en essayant de connecter la Raspberry avec Visual Studio Code. J'ai en effet accumulé du retard par rapport aux autres groupes. Par rapport au programme, je possède actuellement un point faible majeur. Je suis en train de chercher comment Connecter la Raspberry. Avec Visual Studio Code. J'ai commencé à créer les différents fichiers correspondant à l'architecture, une tâche qui me paraît plutôt simple.Et j'essaye également de... Réaliser une sorte de mini-planning temporel pour chacune des tâches. Soit de manière... Soit de manière coupée ou soit entièrement.Autre stratégie est d'essayer de faire une version présentable tout d'abord, et ensuite de complexifier. De manière présentable et de manière compréhensible par moi-même et par les autres.


J'essaye de construire petit à petit des sortes de Si je me suis remis dans le banc, j'ai essayé de me remettre dans le banc en essayant de connecter la Raspberry avec Visual Studio Code. J'ai en effet accumulé du retard par rapport aux autres groupes. Par rapport au programme, je possède actuellement un point faible majeur. Je suis en train de chercher comment connecter la Raspberry. Avec Visual Studio Code. J'ai commencé à créer les différents fichiers correspondant à l'architecture, une tâche qui me paraît plutôt simple.Et j'essaye également de... Réaliser une sorte de mini-planning temporel pour chacune des tâches. Soit de manière... Soit de manière coupée ou soit entièrement.Autre stratégie est d'essayer de faire une version présentable tout d'abord, et ensuite de complexifier. De manière présentable et de manière compréhensible par moi-même et par les autres. qui finalement vont se regrouper durant la phase de réorganisation. Les idées des méthodes de travail et des méthodes de compréhension pour permettre de le mettre en application en un plan d'action numéroté à travers toute la carte mentale et qui permet aussi de s'imaginer mes résultats.

Comme je l'ai vu avec mes précédents projets, l'augmentation de mes idées risque d'être intense. Et face à les connaissances que je reçois, je risque de collecter de grandes quantités d'informations. Et c'est pourquoi je vais essayer de les réorganiser de manière stratégique. Et de manière progressive. Pour éviter une forme d'accumulation. Mais pour l'instant, je vais me concentrer sur le code et le montage électronique afin d'optimiser les résultats. En effet, je n'aurai pas tout le temps accès à ce matériel, contrairementC'est vraiment l'organisation des contrats, alors qu'organiser des idées peut se faire avant ou bien Après le prochain TP, après les TP, les travaux pratiques. J'essaierai au prochain TP de... Mettre en application, même dans ce TP, de mettre en application ces techniques de travail. Pour l'instant, je vais opter pour une technique plutôt simple et je vais essayer de complexifier progressivement les stratégies. Le tout en l'appliquant de manière le plus efficacement possible.


une stratégie qui nous permet d'écrire autant facilement. Et le fait que j'aborde une pause entre les sessions de travaux pratiques afin de faire un briefing de ma progression et de mes stratégies. Également, j'utilise la commande, la retranscription vocale en texte, ce qui me permet d'écrire plus en quantité, et ce qui me permet aussi de clarifier mes idées à l'oral, tout en me posant dans le rapport.Il y a bien sûr tout un travail d'organisation à réaliser après ces transcriptions.



Le professeur a réussi à résoudre le message d’erreurs.


J'ai utilisé la stratégie de me focaliser ligne par ligne du tutoriel du TP1.

J'ai ensuite assuré une bonne connexion chiffrée via SSH en configurant l'authentification par clé. Et j'ai vérifié via la commande ping nom de l'hôte.local pour vérifier si la Raspberry est bien allumée et connectée au réseau Wi-Fi eduroam ?

 
Message qui s’affiche par la commande continuellement toutes les secondes.

J'ai appuyé sur la touche CTRL-C pour arrêter le ping. Et j'ai noté l'adresse IP.
195.154.179.210





Essais de sudo systemctl status ssh

Essais dz sudo systemctl status ssh 
Et entrer le mot de passe chiffiré defini c’est à dire le mot de passe 151 

Unreachable 
Et connection refused  

Collecte de commande 
sudo systemctl status ssh
sudo systemctl enable ssh
sudo systemctl start ssh
sudo ufw allow ssh






Essai : Activation ssh par :
sudo systemctl start ssh 
Puis vérification du statut par
sudo systemctl status ssh.

On observe bien active (running) à la place de inactive (dead)





Essais avec l’adressse ip situé en dessous de wlan après inet 

Ici l’adresse ip de ma raspberry est 192.168.34.233


Avoir réalisé une session du vingt-quatre deux minutes à la pause du déjeuner


Réalisation d'une session de 1h30 pour assurer un bon avancement dans la pratique. Après avoir réfléchi, sur comment optimiser les travaux, restons avant la présentation orale avec le rendu final. À ce moment-là, j'ai alors travaillé prioritairement à l'école  la connexion entre la raspberry et visual studio code via le terminal.



Sans me rendre compte,
Je me suis alors questionné sur les raisons de pourquoi la connexion avec visual studio code ne sais qu'est pas établi correctement.

Je me suis posé la question de si c'était un problème avec la connexion ssh

J'ai effectué de nombreuses commandes afin de trouver des solutions.


Comme dernier hypothèse probablement est que les deux appareils, c'est-à-dire la race Berry et l'ordinateur, ne sont pas connectés à un même réseau : d'autant plus que nous savons que l'ordinateur est connecté via un câble éthernet, alors que la raspberry lui est connectée à Eduroam.
idées pour plus tard recueillies à organiser 



La bibliothèque Bus2 permet de faire une communication I2C 
Schéma I2C demandé
Comprendre pourquoi on configuré l'adresse IP

Pour résoudre ce problème 

Nmcli est le logiciel network manager cli 

Il fallait faire sudo nmcli Device wifi list


Pas de limite pour le rapport, rapport avec <détails> balises de htmk pour répondre aux questions le plus synthtiquement possible puis faire des liens pour expliquer davantage en profondeur 

Si cela ne s’affiche pas alors un programme est en train de tourner, on appuie sur CTRL+C. Sinon on appuie sur entrée pour réactualiser.

Si tu veux envoyer une commande à ta Raspberry, est ce que tout à gauche souvent dans une autre couleur Si oui tu est bien connecté Sinon, tu n'es pas sur le bon terminal, il faut alors vérifier ta connexion avec ta Raspberry (voir partie précédente intitulée “Se connecter avec la Raspberry”).

Explication du mot magique Il y a plusieurs zones (3 actuellement identifié avec des droits d'accès différents super utilisateur(t’as tous les droits de l’ordinateur). éditeur de texte Zone accessible par défaut

C'est pourquoi, il faut identifier quelle zone ta commande appartient :

Si tu veux modifier les fichiers de la Raspberry, il faudra alors atteindre la zone d'éditeur de texte. C’est pourquoi, juste avant ta commande t'écris : Nano

Et si tu veux modifier des paramètres de ton profil tels que modifier le mot de passe. Il faudra atteindre la zone du super utilisateur. C’est pourquoi, juste avant ta commande t'écris : Sudo



voici une autre limite du ssh 

Le SSH est désactivé par défaut. Donc on doit toujours l'activer manuellement avant la toute première utilisation.




avantage du ssh 
	chiffrement 

On peut copier-coller des commandes ou des fichiers grâce au ssh 

qd a  on ajouté ca sur le tp 
l’ajout de paramètres de baud rate, 




Une bonne configuration du ssh limite les risques d’attaques
