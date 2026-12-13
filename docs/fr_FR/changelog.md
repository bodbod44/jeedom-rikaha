**Changelog**

Vous retrouverez le détail complet des mises à jour sur https://github.com/bodbod44/jeedom-rikaha (init : https://github.com/openhautomation/rikaha)

Liste des évolutions majeures de la version courante :

# 12/12/2026 (beta) — LTPE51
- Modification des plages horaires du poêle depuis Jeedom (jusqu'ici en lecture seule) :
  - 14 commandes action « Modifier plage 1/2 [jour] » (message HHMMHHMM, ex. 06000900 ; 00000000 = plage non utilisée)
  - commande « Modifier les plages horaires » pour en changer plusieurs en un seul envoi (ex. Mon1=06000900;Sat2=18002330 ; les plages non citées ne changent pas)
  - commande « Activer les plages horaires » (0 = désactivées, 1 = activées)
- Vérification des heures avant l'envoi (00-24 h, 00-59 min) et remise à 8 chiffres (Jeedom stocke les plages en numérique et perd les zéros de tête)
- Les plages ne sont envoyées à Firenet que lorsqu'on modifie une plage : aucun changement pour les autres commandes
- Nouvelles commandes action (comme sur Firenet) :
  - « Modifier la température de maintien » (mode Confort, en dehors des plages) : 12 à 20 °C
  - « Activer le hors gel » (0 / 1) et « Modifier la température hors gel » : 4 à 10 °C
- Les valeurs hors limites sont refusées avant l'envoi
- /!\ Après la mise à jour, sauvegarder l'équipement pour créer les nouvelles commandes

# 23/01/2026 (beta)
- Ajout des choix 1min et 2min pour la fréquence de rafraichissement

# 04/01/2026 (beta)
- Optimisation et agrégation des 3 fonctions getStoveBrandUrl*
- Vérification que l'équipement est bien activé dans jeedom pour aller récupérer la mise à jour des données

# 03/01/2026 (beta)
- Corrections pour Debian12
  - Passage de 3 fonctions en static ([Signalement](https://community.jeedom.com/t/compatibilite-rikaha-debian-12/130063/5))
  - Correction d'une condition sur la variable $data ([Signalement](https://community.jeedom.com/t/compatibilite-rikaha-debian-12/130063/11))
- Mise en place du choix de la fréquence de rafraichissement des données depuis le cloud pour chaque équipement (10 min par défaut)
- Ajout d'une icône "Documentation plugin" dans la page de configuration (qui redirige vers https://bodbod44.github.io/jeedom-rikaha/fr_FR/)
- Ajout d'une icône "Manuels utilisateur" dans la page de configuration (qui redirige vers https://www.rika.fr/downloads)
- Ajout d'une icône "Assistance" dans la page de configuration (qui redirige vers https://community.jeedom.com/tag/plugin-rikaha)
- Remise en forme du changelog
- Modification du info.json (pour changer les liens vers la doc et le changelog)

# 02/01/2026 (beta)
---
---
Création du fork
---
---

# 20/01/2022 (stable)
- Ajout de la possibilité de gérer les poêles de la marque Animo (filiale de Rika).
- Correction de la gestion du coefficient pour le calcul de la consommation de pellets, possibilité de saisir un coefficient négatif.
- /!\ attention après la mise à jour, il est nécessaire de sauvegarder vos équipements
- Merci pour les contributions de jbx

# 24/11/2019 (stable)
- Ajout des paramètres suivants dans la configuration des équipements :
  - Poids d'un sac de pellet (Kg)
    - Ce paramètre, lorsqu'il est activé, permet de remplir le réservoir sac par sac.
    - Il est nécéssaire d'afficher la commande "+1 sac dans le réservoir" sur le widget
  - Correction de la consommation (%)
    - Ce paramètre, lorsqu'il est activé, permet de corriger la consommation calculée, en applicant un poucentage. Par exemple, si vous saisissez 30, la consommation sera majoré de 30 %

# 17/11/2019 (stable)
- Gestion des commandes d'information d'ouverture de porte et de couvercle de réservoir à pellets.
- Attention, pour que cela fonctionne il faut :
   - que l’information d’ouverture (porte ou couvercle) soit intégrée dans l’environnement Rika,
   - que la mise à jour des commandes du plugin soit exécutée pendant cet événement.
- Les commandes sont inputCover et inputDoor.

# 10/11/2019 (stable)
- Modifications de la gestion des états
- Modifications du calcul de la consommation de pellets
- Modification de la gestion des commandes

# 24/09/2019 (stable)
- Modifications nécessaires afin d'assurer la compatibilité avec Jeedom v4

# 13/09/2019 (stable)
- Patch pour prendre en compte les lenteurs du site Rika

# 12/04/2019 (stable)
/!\ attention après la mise à jour, il est nécessaire de supprimer puis, de créer à nouveau vos équipements

**1. Modification des commandes et du widget**
- toutes les commandes peuvent désormais être affichées sur le widget, pas uniquement celles pré-sélectionnées.  
  - Pour cela, il faut utiliser la case à cocher "Afficher" présente sur la liste des Commandes
- Ajout du champ "ordre d'affichage" sur la liste des Commandes
  - Il permet de gérer l'ordre d'affichage des commandes sur le widget.
- Ajout du bouton "Icone" sur la liste des Commandes
  - Il permet d'afficher la commande avec l'icone sélectionnée sur le widget.
- Supression d'un ensemble de commande non utilisé (debug, compteur d'erreur...)
  - L'objectif est de moins solliciter votre Jeedom.

**2. Commandes envoyées au poêle**
- Ajout des commandes :  
  - Modif état Convection MultiAir 1 et 2  
  - Modif étendue de convection MultiAir 1 et 2  
  - Modif degré de convection MultiAir 1 et 2
- Gestion de l'envoi des commandes  
  - Abandon du sytème qui envoyait automatiquement plusieurs fois la commande demandée. Aux utilisateurs de gérer l'eventuelle non execution de la commande demandée dans l'environnement Rika.  
  - Il est recommandé d'attendre 12 secondes au minimum entre 2 commandes ou une demande de mise à jour.

**3. Ajout des templates dans la configuration des équipements**
- Les templates pré-sélectionnent des commandes qui seront affichées sur le widget.  
- Sur cette version 3 templates sont disponibles : standard, domo, induo

**4. correction de bugs**
- bug d'affichage sur le widget après l'envoi d'une commandes  
- bugs mineurs

# 19/11/2018 (stable)
- Validation du fonctionnement du plugin après la mise à jour de la clef Firenet
- Modification du système de retry des ordres envoyés au poêle

# 30/10/2018 (stable) /!\ attention après la mise à jour, il est nécessaire de supprimer puis, de créer à nouveau vos équipements
- Gestion du niveau de pellet dans le réservoir. Vous pouvez gérer des actions en configurant dans votre Jeedom la commande "Niveau du réservoir à pellet"
- Réorganisation du widget du dashboard

# 21/09/2018 (stable) /!\ attention après la mise à jour, il est nécessaire de supprimer puis, de créer à nouveau vos équipements
- Ajout de la modification de la puissance de chauffe. Le range est compris entre 30 et 100 % par pas de 5.

# 19/09/2018 (stable) /!\ attention après la mise à jour, il est nécessaire de supprimer puis, de créer à nouveau vos équipements
- Prise en compte dans les scénarios des actions de modification de la temp. de consigne, du mode et de l'état.
- Ajout des cron 5, 15 minutes et une heure
- Ajout sur le widget de la consommation restante avant entretien
- Affichage sur le widget de puissance conditionnée par le mode utilisé
- Affichage de temps lorsque le poêle est hors ligne (ne s'affiche que si il est hors ligne).

# 11/09/2018 (stable)
- Possibilité de modifier l'état (On/Off) du poêle.