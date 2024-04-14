Vous trouverez ici les guides d'installation et d'utilisation du projet.

# Guide d'installation

## Installation mécanique:

Pour toutes les dimensions des pièces, aller voir les fichiers Solidworks du GitHub.

### 1. Assemblage des joints

![image](https://github.com/GabDucas/Way-2-strong-/assets/166640724/ba385e77-0f51-4605-bea7-cbdc8a6c7800) 
![image](https://github.com/GabDucas/Way-2-strong-/assets/166640724/9ed9df9a-237d-4402-8a4f-ab9dc79cd927)

Images du joint du coude

1.1. Coller la pièce adaptative moteur-arbre à l'arbre de transmission avec de la krazy glue.

1.2. Visser la pièce adaptative moteur-arbre au moteur avec au minimum 2 vis M2 de 5mm de longueur.

1.3. Insérer un insert dans le trou indiqué sur la pièce rotative.

1.4. Placer le palier lisse dans la section du bas de la pièce statique.

1.5. Placer la pièce rotative dans la section centrale de la pièce statique.

1.6. Insérer le moteur sur le dessus de la pièce staique de façon à ce que l'arbre de transmission soit insérée dans la pièce rotative et le palier lisse.

1.7. Visser le moteur à la pièce statique par les trous oblongs avec 4 vis M2.5 de 6mm de longueur.

1.8. Visser une vis M2.5 de 10mm de longueur dans l'insert de la pièce rotative afin de serrer l'arbre de transmission à la pièce rotative.

1.9. Répéter les étapes 1.1. à 1.8. pour les joints de l'épaule et du coude.

### 2. Liaison des joints

![image](https://github.com/GabDucas/Way-2-strong-/assets/166640724/714c2551-3528-45c1-959d-9f31f20d188e)
![image](https://github.com/GabDucas/Way-2-strong-/assets/166640724/3e8f5b11-f4ce-4f88-b1a5-d0986650d007)


Images de la liaison entre l'épaule et le coude en CAD et en réalité (les vis et écrous ne sont pas présents sur le CAD)

2.1. Découper la pièce en bois situées entre le joint de l'épaule et du coude comme sur les images.

2.2. Percer les trous vis-à-vis ceux de la pièce rotative et ceux de la pièce statique des 2 joints à lier.

2.3. Ajouter 4 vis #6-32 avec des rondelles au besoin dans les trous appropriés avec 4 écrous de blocage pour garder l'assemblage serré.

2.4. Répéter les étapes 2.1. à 2.3. pour lier le coude et le poignet.

2.5. Percer 2 trous de grandeur 9/64po en haut de la tige de la base.

2.6. Visser 2 vis #6-32 dans les trous de la pièce statique de l'épaule à travers les 2 trous percés à l'étape 2.5., puis serrer avec 2 écrous de blocage.

2.7. À cette étape, l'exosquelette devrait être assemblé et accroché sur la base.

### 3. Installation du faux bras

![image](https://github.com/GabDucas/Way-2-strong-/assets/166640724/04416dad-8ffa-4425-ac95-d9ca75d900cb)
![image](https://github.com/GabDucas/Way-2-strong-/assets/166640724/a635da1f-5987-432e-905a-19d18aae6a54)
![image](https://github.com/GabDucas/Way-2-strong-/assets/166640724/bd00b65f-fc67-4ef8-a81f-c2580d4d40c0)

Images du faux bras en CAD et en vrai

3.1. Imprimer la main du faux bras en 3D.

3.2. Fabriquer les autres pièces du faux bras en bois.

3.2. Relier les différentes parties par des vis #12-24 avec un écrou de blocage au bout et insérer des rondelles au besoin.

3.3. Visser le faux bras à la tige de la base comme illustré sur les images plus haut.

3.3. Découper un trou sur 2 sangles en velcro.

3.4. Insérer les velcro par leur trou sur une vis plus longue qui sert à relier le joint de l'épaule et du coude comme sur la première image ci-haut.

3.5. Ajouter un écrou et un écrou de blocage de chaque côté afin de tenir en place les velcros sur la vis.

3.6. Attacher les 2 velrcos ensemble autour du faux bras.

3.7. Répéter les étapes 3.3. à 3.6. pour l'avant-bras et la main.

### 4. Finalisation

![image](https://github.com/GabDucas/Way-2-strong-/assets/166640724/7a71547b-9ccd-4b58-a139-0d883faec755)

Image montrant la bandelette protectrice en TPU

4.1. Ajouter une bandelette en TPU sur le dessus du joint du coude comme sur l'image (plastique bleu) ci-haut afin qu'aucun doigt ne puisse s'y coincer.

4.2. Imprimer en PLA le boitier pour le OpenCr et imprimer en TPU le couvercle du boitier.

4.3. Visser le boitier dans la base avec des vis à bois.

4.4. Placer le OpenCr dans le boitier.

4.5. Connecter les fils nécessaires (moteurs, OpenCr, source, ordinateur).

4.6. Ajouter des tie wraps afin de garder les fils compactes et donner un aspect plus esthétique.

4.7. L'assemblage est terminé, il devrait ressembler à l'image ci-bas.

![image](https://github.com/GabDucas/Way-2-strong-/assets/166640724/6505a01f-860c-4571-a939-0bde28701490)

Image de l'assemblage complet terminé


## Installation informatique:
L'équipe a décidé de choisir les logiciels PyCharm pour tout ce qui a trait à l'interface et ArduinoIDE pour toute la communication avec l'openCR (qui agit comme un Arduino).  

### Arduino IDE
La première chose à faire est d'installer les bonnes librairies. 
> * RTOS
> * Dynamixel2Arduino

Une fois que ces librairies sont installées, il faut installer la librairie pour que l'ordinateur reconnaisse le openCR. Voici les étapes à suivre:

> 1. Aller sur l'onglet _Files_ en haut à gauche. Un menu apparaitra. 

> 2. Cliquer ensuite sur _Preferences_.

> 3. Une page comme ceci va apparaitre.

![image](https://github.com/GabDucas/Way-2-strong-/assets/157536676/638af766-a138-4330-9e24-83a765b36321)

> 4. Copier le lien suivant dans la case _Additional boards manager URLs_ : https://raw.githubusercontent.com/ROBOTIS-GIT/OpenCR/master/arduino/opencr_release/package_opencr_index.json 

> 5. Cliquer maintenant sur OK

L'openCR devrait maintenant être reconnu. Pour s'assurer que le microcontrôleur est bel et bien détecté, brancher le openCR dans un port série et vérifier que l'ordinateur le détecte. 

Si l'ordinateur le détecte bel et bien, l'installation sur Arduino IDE est finie! Sinon, vérifier que le lien est bel et bien dans l'encadré. Vérifier aussi que c'est le bon port que vous utilisez.

Il est important de noter le port série qui va apparaître quand le microcontrôleur sera détecté. Cela va être utile pour l'installation du code sur PyCharm.

### PyCharm
Pour l'installation du code sur PyCharm, il suffit seulement de télécharger les librairies suivantes:

>* Time
>* customtkinter
>* Serial
>* threading
>* Numpy
>* sys
>* pyqt5
>* pyqtgraph
>* collections

Quand les librairies sont installées, dans la classe _gestionPort_, il faut modifier le port série (avec le port noté à l'étape précédente) pour qu'il corresponde au même port que le openCR dans ArduinoIDE. 

Une fois que cela est fait, il ne reste qu'à démarrer le code.

# Guide d'utilisation
Lorsque le bras est assemblé et que les codes sont téléversés, vous pouvez commencer à utiliser l'exosquelette. 

> 1. Téléverser le code de l'ArduinoIDE dans le openCR. Si le téléversement n'a pas marché, essayer de débrancher et de rebrancher le câble. Assurez-vous aussi que vous êtes sur le bon port série et qu'ArduinoIDE le reconnaît. Une fois que le code est versé, assurer vous qu'il n'aille pas le _serial monitor_ d'ouvert. 

> 2. Sur PyCharm, vous pouvez téléverser le code. Deux fenêtres devraient apparaître, soit l'interface et le graphique de la position du bras. S'il n'apparaissent pas, essayer de repartir le code.

## Interface:
L'interface graphique contient deux fenêtres.

### Fenêtre de commande
Cette fenêtre est utile pour envoyer des commandes à l'exosquelette, sélectionner le mode ou pour afficher les angles et les couples des moteurs. Elle possède également un bouton d'urgence qui permet d'arrêter les moteurs en cas de problèmes.

Les modes moteurs sont :
* Manuel : Le mode manuel permet d'envoyer, à partir de l'interface, des commandes en angles qui permet de contrôler le bras. Les angles permis sont (en degré):
>>Épaule = -89 à +89
 
>>Coude = 0 à +110

>>Poignet = -74 à +74

> Les angles sont par rapport au zéro des joints. Par exemple, si le joint est à 45 degrés et que la commande envoyée est 15 degrés, le joint se déplacera à 15 degrés et non à 60.

> ![schéma_angle](https://github.com/GabDucas/Way-2-strong-/assets/157536676/e6aeae2d-b0f2-4d82-8b26-8606a4d02f86)

> (Note : L'image ci-dessus montre les joints à leur position 0)

> Donc, pour envoyer une commande en mode manuel, la première chose à faire est d'avoir le mode manuel activé (avec les cases à cocher). Ensuite, il suffit d'entrée dans les cases les mesures d'angle pour un ou plusieurs moteurs, selon le besoin. Enfin, il faut appuyer sur le bouton _Envoie commande_.

* Anti-gravité : Le mode anti-gravité permet d'aider les mouvements. Il contre la gravité et donc, lorsque le mode est activé, soulever une charge ne devrait pas être ressentie. C'est donc une assistance de levage. Quand il y a un déplacement dans une direction, les moteurs vont forcer avec le mouvement. 

* Statique : Le mode statique ressemble à l'antigravité. La différence est qu'il n'offre pas d'assistance aux mouvements. Il reste donc immobile lorsqu'il est statique, mais n'offre aucune assistance lorsque le bras bouge. 

* Levée de poids: Le mode Levée de poids permet de démontrer le mouvement de tous les joints. C'est un mode automatique qui n'a pas besoin de paramètres externes. Il fait donc une boucle. 

* Calibration : Le bouton de calibration n'est pas un mode à proprement parler. Il faut le faire à chaque réinitialisation du robot. Il peut être rappelé à n'importe quel moment. Il prend environ cinq secondes à finir. Donc, pour une bonne utilisation, il ne faut pas toucher le bras, ni envoyer d'autre commande.

### Graphique

Lorsque le graphique apparaît, un bras, composé de lignes rouges, permet de voir en temps réel la position du bras. 

