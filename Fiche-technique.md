# Claims - Fiche technique

## Objectif

Le système de claims protège des chunks dans le monde `conquete`. Les joueurs peuvent revendiquer un chunk, consulter leurs claims sur une carte, configurer quelques options et partager l'accès avec les membres de leur société.

Cette page décrit le fonctionnement général pour les administrateurs. Elle ne remplace pas la vérification du code avant une modification.

## Utilisation en jeu

- `/claim` (alias `/claims`) ouvre la carte des chunks autour du joueur.
- `/map` ouvre également cette carte.
- Depuis la carte, un joueur peut revendiquer un chunk libre s'il lui reste un ticket de claim, ouvrir la configuration de l'un de ses chunks ou voir les chunks protégés.
- Le menu de configuration permet de définir un nom (7 caractères maximum), un point de téléportation, l'accès de la société, ou de supprimer la protection.
- `/adminclaim bypass` (permission `admin`) active ou désactive le bypass de protection pour l'administrateur.
- `/adminclaim list <joueur>` est prévu pour consulter les claims d'un joueur.

Les claims ne peuvent être créés que depuis le monde `conquete`. Les notifications d'entrée et la barre d'action sont également limitées à ce monde.

## Cycle de vie d'un claim

1. La carte calcule les chunks autour du joueur et affiche leur état : libre, appartenant au joueur, à sa société, privé ou protégé par le serveur.
2. Lorsqu'un chunk libre est sélectionné, le script vérifie le nombre de tickets. S'il y en a un, il lance l'animation, consomme un ticket, enregistre le propriétaire et ajoute le chunk aux listes du joueur et du système.
3. Le propriétaire peut configurer son claim depuis la liste ou la carte. La suppression enlève le chunk des listes et efface ses données.

La configuration de société est censée utiliser l'identifiant de société du joueur. À noter pour la maintenance : dans `Claim_Create`, la variable `societe` du claim est actuellement initialisée à la valeur fixe `15`, tandis que la variable `id` reçoit l'identifiant réel. Vérifier ce comportement avant de modifier la gestion des accès de société.

## Données principales

Les données sont stockées dans les variables Skript :

- `Claim_%chunk%::owner` : joueur propriétaire ou valeur `admin` pour un chunk protégé par le serveur.
- `Claim_%chunk%::societe` : société associée au claim.
- `Claim_%chunk%::close` : verrouille l'accès aux autres membres de la société lorsque cette variable est définie.
- `Claim_%chunk%::name` et `Claim_%chunk%::tp` : nom et point de téléportation configurés.
- `Claim_list.%joueur%::*` : claims associés au joueur.
- `Claim_total::*` : liste générale des claims.
- `Claim_Ticket.%joueur%` : tickets consommés lors d'une revendication.
- `Claim_bypass.%joueur%` : bypass activé par la commande d'administration.
- `Claim_bar.%joueur%` et `Claim_message.%joueur%` : préférences d'affichage du joueur.

## Protection et notifications

La fonction `Claim_protect` bloque les interactions interdites dans un chunk protégé et les dégâts causés par un joueur aux animaux. Elle refuse l'action pour les claims `admin`, pour les joueurs qui ne sont ni propriétaires ni membres de la société autorisée, et lorsque l'accès de la société est fermé. Le bypass administrateur permet de passer ces vérifications.

Lorsqu'un joueur entre dans un chunk du monde `conquete`, le script compare le propriétaire du chunk précédent à celui du nouveau et affiche le message correspondant (territoire libre, personnel, de société ou privé), sauf si les messages de claim sont désactivés. Une tâche périodique affiche aussi l'état du chunk dans la barre d'action, sauf si cette option est désactivée.

## Fichiers du système

- `claims/commandes.sk` : commandes joueur et administrateur.
- `claims/fonctions/animations.sk` : animation visuelle lors d'une revendication.
- `claims/fonctions/enter.sk` : messages à l'entrée et à la sortie des territoires.
- `claims/fonctions/interract.sk` : protection des interactions et dégâts aux animaux.
- `claims/fonctions/map.sk` : calcul des positions et chunks affichés sur la carte.
- `claims/menu/main.sk` : carte des claims, création et suppression.
- `claims/menu/list.sk` : liste paginée des claims du joueur.
- `claims/menu/config.sk` : réglages d'un claim.
- `claims/menu/parametres.sk` : préférences d'affichage du joueur.
- `claims/menu/dialogues/namechunk.sk` : saisie du nom d'un chunk.

## Points d'attention pour les administrateurs

- Le bypass est destiné à l'administration : le désactiver après usage.
- La valeur fixe `15` écrite dans `Claim_%chunk%::societe` à la création peut affecter les contrôles d'accès à la société.
- Les données sont des variables Skript persistantes ; une suppression manuelle doit garder cohérentes les listes du joueur et `Claim_total::*`.
- Après une modification des scripts, vérifier le rechargement Skript et tester la revendication, les accès de société, la suppression et les notifications sur le serveur.
