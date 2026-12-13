Présentation
============

**Le plugin Rikaha** interface les poêles de la marque Autrichienne Rika (et de sa filiale Animo) avec Jeedom.

![rikaha-logo](../images/rikaha_icon.png)

Les principales fonctionnalités de Rikaha sont :

**Le monitoring**
> De nombreuses informations sont accessibles et permettent le monitoring de votre poêle dans votre Jeedom.

Ex: La puissance de chauffe, la température de consigne, la température de flamme, la température de la sonde externe, la consommation de pellets ...

**Le pilotage**
> Vous pouvez depuis votre Jeedom piloter des fonctionnalités du poêle.  
Vous pouvez modifier :  
* la température de consigne
* le mode de fonctionnement (Manuel, Automatique, Confort)
* l'état (On/Off)
* l'état Convection MultiAir 1 et 2
* l'étendue de convection MultiAir 1 et 2  
* le degré de convection MultiAir 1 et 2

**Le widget Rikaha**

> Toutes les commandes peuvent désormais être affichées sur le widget, pas uniquement celles pré-sélectionnées.
Pour cela, il faut utiliser la case à cocher "Afficher" présente sur la liste des Commandes

> Le champ "ordre d'affichage" sur la liste des Commandes
Il permet de gérer l'ordre d'affichage des commandes sur le widget.

> Le bouton "Icone" sur la liste des Commandes
Il permet d'afficher la commande avec l'icone sélectionnée sur le widget.

![rikaha-widget](../images/rikaha_widget.png)

**Informations**

_Il est nécessaire que le poêle soit equipé du système Firenet._

Le développement du plugin est basé sur le modèle Induo

Le plugin Rikaha a été testé sur les modèles :
1. Induo
2. Revo
3. Sumo
4. Domo
5. Corso
6. Paro
7. Avito (Animo)

Vous pouvez me contacter afin d'ajouter d'autres modèles à la liste

**Activation**

Une seule action, vous devez cliquer sur _Activer_.
Les données sont récupérées par la tâche **cron** du plugin (Plugins → Gestion des plugins → Rikaha → Fonctionnalités : cron sur _Oui_, case _Activer_ cochée).
La fréquence se règle ensuite dans chaque équipement, champ **Fréquence de rafraîchissement** : Off, 1, 2, 5, 10 (par défaut), 15, 20 ou 30 minutes.

![rikaha-config2](../images/rikaha_config2.png)

**Création de votre équipement**

Après avoir nommé l'équipement saisissez :

 1. L'identifiant de votre compte Firenet dans le champ Identifiant
 2. Le mot de passe de votre compte Firenet dans le champ Mot de passe
 3. Le numero identifiant votre poêle dans le champ Numéro de l'équipement  
 Ce numero est présent dans l'url lorsque vous êtes conecté sur le site firenet.  
 Ex : `https://www.rika-firenet.com/web/stove/xxxxxxxx`  
 "xxxxxxxx" est la valeur à renseigner dans le champ Numéro de l'équipement  
 4. la Capacité du réservoir (Kg).  
Permet de gérer des alertes en fonction du niveau de pellet restant. Saisissez 0 pour désactiver cette fonctionnalité  
 5. Template du widget  
Les templates pré-sélectionnent des commandes qui seront affichées sur le widget. Sur cette version 3 templates sont disponibles : standard, domo, induo

![rikaha-config](../images/rikaha_config4.png)

N'oubliez pas de sauvegarder !

Félicitation, vous avez terminé la configuration.

Vous pouvez actualiser manuellement les informations en cliquant sur l'icone située en haut à droite du widget.

# Modifier les plages horaires

Le poêle accepte 2 plages horaires par jour (comme sur le site Firenet). Elles sont lues dans les commandes info `heatingTimeMon1` … `heatingTimeSun2`, et se modifient avec les commandes action suivantes (message) :

| Commande | Message attendu | Exemple |
|---|---|---|
| Modifier plage 1 lundi … Modifier plage 2 dimanche | `HHMMHHMM` (début puis fin) | `06000900` = 6h00 → 9h00 |
| Modifier les plages horaires | liste `JourN=HHMMHHMM` séparée par `;` | `Mon1=06000900;Mon2=17002200;Sat1=08002230` |
| Activer les plages horaires | `1` = activées, `0` = désactivées | `1` |

- `00000000` vide une plage.
- Jours : `Mon`, `Tue`, `Wed`, `Thu`, `Fri`, `Sat`, `Sun` ; plage `1` ou `2`.
- Avec « Modifier les plages horaires », seules les plages citées sont changées : pratique pour recopier un jour sur toute la semaine en un seul envoi.
- Les heures sont vérifiées avant l'envoi (heures 00 à 24, minutes 00 à 59) : une valeur incorrecte est refusée et rien n'est envoyé au poêle.

# Température de maintien et hors gel

| Commande | Message attendu | Rôle |
|---|---|---|
| Modifier la température de maintien | `12` à `20` | En mode Confort, température gardée en dehors des plages horaires |
| Activer le hors gel | `1` = activé, `0` = désactivé | Le poêle se rallume si la pièce descend sous la température hors gel |
| Modifier la température hors gel | `4` à `10` | Seuil du hors gel |

Une valeur en dehors de ces limites (celles de Firenet) est refusée et rien n'est envoyé au poêle.

Après la mise à jour du plugin, **sauvegardez votre équipement** pour créer ces nouvelles commandes.
