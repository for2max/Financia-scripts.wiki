# CLAIMS - Documentation joueur

## À quoi sert un claim ?

Un claim protège un chunk, c'est-à-dire une zone de 16 × 16 blocs. Dans le monde `conquete`, il vous permet de réserver un terrain et de gérer l'accès des membres de votre société.

## Ouvrir la carte

Utilisez `/claim` (ou `/claims`) pour ouvrir la carte autour de vous. La commande `/map` ouvre le même menu.

La carte affiche les chunks proches de votre position. Le symbole avec votre tête indique le chunk où vous vous trouvez. Les couleurs et noms permettent de repérer les zones libres, vos propres claims, ceux associés à votre société, les territoires privés et les zones protégées par le serveur.

Les claims ne peuvent être créés que dans le monde `conquete`. Si vous êtes dans un autre monde, rendez-vous dans le monde conquête avant de revendiquer un terrain.

## Revendiquer un terrain

1. Ouvrez `/claim`.
2. Repérez un chunk libre sur la carte.
3. Cliquez dessus pour le revendiquer.

Chaque nouveau claim consomme un ticket. Le nombre de tickets disponibles est indiqué dans le menu ; le script renvoie vers `/grades` pour en obtenir davantage. Si vous n'avez plus de ticket, vous ne pourrez pas revendiquer de chunk.

## Voir et configurer vos claims

Dans la carte, sélectionnez **Vos claims** pour afficher la liste de vos terrains. Si vous en avez beaucoup, utilisez les boutons de page, puis cliquez sur un claim pour ouvrir sa configuration.

Dans ce menu, vous pouvez :

- **Renommer le chunk** : choisissez un nom de 7 caractères maximum. Le nom ne peut pas être vide.
- **Définir le point de téléportation** : rendez-vous dans le claim, puis faites un clic molette sur l'option de téléportation. Vous devez être dans le chunk concerné.
- **Vous téléporter** : cliquez normalement sur l'option de téléportation une fois le point défini.
- **Gérer l'accès de la société** : le claim est fermé aux autres membres de la société par défaut. Utilisez l'option d'accès pour l'ouvrir ou le refermer.
- **Supprimer le claim** : sélectionnez l'option de suppression, attendez la fin du compte à rebours, puis confirmez.

## Société et protection

Le réglage d'accès indique si les membres de votre société peuvent accéder au claim. Quand il est fermé, le claim reste réservé à son propriétaire. Si l'accès de la société ne fonctionne pas comme prévu, contactez un administrateur : l'association du claim à la société dépend de la configuration du serveur. Les territoires protégés par le serveur ne peuvent pas être revendiqués par les joueurs.

Le système bloque certaines actions dans les territoires protégés, notamment les interactions avec les blocs et les dégâts causés aux animaux. Les règles exactes peuvent dépendre de la configuration du serveur.

## Personnaliser les notifications

Ouvrez **Configuration** depuis la carte des claims pour régler les informations affichées :

- **Statut Action-bar** active ou désactive l'indication du statut du chunk dans la barre d'action.
- **Statut Message** active ou désactive les messages affichés lorsque vous entrez dans un nouveau territoire.

Ces notifications concernent le monde `conquete`.

## Questions rapides

**Je ne peux pas revendiquer le chunk.**  
Vérifiez qu'il est libre, que vous êtes dans le monde `conquete` et qu'il vous reste un ticket.

**Je ne peux pas définir le point de téléportation.**  
Vous devez vous trouver à l'intérieur du claim que vous configurez.

**Je ne vois pas mes messages de territoire.**  
Vérifiez l'option **Statut Message** dans le panneau **Configuration**.
