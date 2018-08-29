# Le labo
## Histoire
Vous êtes chercheurs dans un laboratoire ultra secret sur la lune. Votre but est de modifier génétiquement des animaux pour les rendre plus rentables.
Dernièrement, le gouvernement vous à demander de créer une créature pouvant remplacer les soldats sur le champ de bataille : un monstre capable de résister à des explosions en série, capable de se régénérer en mangeant ses
adversaire; Une créature maître dans l'art de la destruction.
Un matin l'alarme sonne... Vous connaissez cette alarme : ce n'est pas une perte d'oxygène... ni un problème de micro-gravité... C'est bien pire... Il s'est échappé... Des mesures de sécurité on été prises. L'électricité à été coupé pour bloquer le monstre derrière la porte du laboratoire, vous avez une lampe torche pour ses situations là. Aucun espoir de voir des secours arriver à temps, il leur faut au moins 1 mois pour préparer une mission de sauvetage.
$$C'est\ lui\ ou\ vous.$$

## Les règles
### La carte
la taille de la map depend du nombre de survivant

| nb de survivant | taille     | nombre de cases | difference |
| --------------- | ---------- | --------------- | ---------- |
| 1               | $6\times6$ | 36              |            |
| 2               | $8\times6$ | 48              | 12         |
| 3               | $8\times7$ | 56              | 8          |
| 4               | $9\times7$ | 63              | 7          |
| 5               | $9\times9$ | 81              | 18         |

|     |     |     |     |     |     |     |     |     |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 5   | 5   | 5   | 5   | 5   | 5   | 5   | 5   | 5   |
| 3   | 3   | 3   | 3   | 3   | 3   | 3   | 3   | 4   |
| 2   | 1   | 1   | 1   | 1   | 1   | 1   | 2   | 4   |
| 2   | 1   | 1   | 1   | 1   | 1   | 1   | 2   | 4   |
| 2   | 1   | 1   | 1   | 1   | 1   | 1   | 2   | 4   |
| 2   | 1   | 1   | 1   | 1   | 1   | 1   | 2   | 4   |
| 2   | 1   | 1   | 1   | 1   | 1   | 1   | 2   | 4   |
| 2   | 1   | 1   | 1   | 1   | 1   | 1   | 2   | 4   |
| 5   | 5   | 5   | 5   | 5   | 5   | 5   | 5   | 5   |

### Les dés
Le jeu peux se jouer avec $4d6$, $2d10$ ou $1d20$ (ou tout ensemble de dés permettant un résultat proche de 5%)
Les proba sont affiché pour les 3 dés a chaque fois

Exemple :
> d: 8|4|1(5%)
> indique que l'événement se produit si
4d6 font un résultat <= 8
2d10 font un résultat <= 4
1d20 font un résultat <= 1
ce qui est proche de 5% de chance

4D6 : https://anydice.com/program/44b
2D10: https://anydice.com/program/392

### Les actions
Chaque joueur à $2\ actions$ par tour.
#### Le monstre peux :
- odorat `1 action`
    - désigne $1\ case$ **sans** portée maximale :
        - les survivants doivent dire s'il sont sur `cette case` **ou** `une case adjacente`
        - les survivants `détectés` deviennent `effrayé` pendant $3\  tours$
- marcher `1 action`
    - se déplace de $1$ case
    - si la case de destination contient un piège celui-ci se `déclenche`
    - si un survivant est sur la case de destination celui-ci se fait `manger`
- courir `2 actions`
    - se déplace de $3$ cases
    - si la case de destination du `premier mouvement` contient un piège celui-ci se `déclenche`. Le monstre ne peux **pas** effectuer son `second mouvement`
    - si la case de destination du `second mouvement` contient un piège celui-ci se `déclenche`
    - si un survivant est sur la case de destination du `premier mouvement` ou du `second mouvement` celui-ci se fait `manger`
#### Les survivant peuvent :
##### s'il ne sont pas effrayé
- écouter `1 actions`
    - désigne $1\ case$ : le monstre doit indique s'il est sur cette case
- détecter un piège `1 action`
    - détecte la présence d'`un` piège sur une case adjacente à la position actuelle
    - un piège détecté est `déclenché` `d: 9|5|2(10%)`
- amorcer un piège `1 action`
    - `déclenche` un piège sur une case adjacente
- ramasser une ressources `1 action`
    - le joueur choisi la ressource a ramasser parmi celles disponible sur la case où il se trouve
    - s'il n'y a pas de ressource sur la case actuelle le point d'action est perdu
- marcher `1 action`
    - déplacement de $1$ cases
    - $\max\ 1\ fois$ par tour
- courir `2 action`
    - déplacement de $2$ cases
    - risque de tomber de `d: 8|4|1(5%)` -> marcher coûte 2 actions pour le tour prochain, le survivant ne peux pas courir pendant un tour
- rassurer `1 action`
    - enlève l'état effrayé d'un joueur sur la même case
- `relever` un survivant à terre `3 actions`
- construire un piège `coup depend du piège`
    - les actions en trop sont retiré des tours suivants
        > Exemple : si un survivant pose un piège coûtant $5$ actions :
        Il lui reste $-3$ actions sont tour se termine.
        Au tour suivant, il commence avec $-3$ actions, les $2$ actions du tour sont ajouté -> le survivant à donc $-1$ action restante sont tour se termine avant qu'il puisse jouer
        Au tour suivant, il commence avec $-1$ actions, les $2$ actions du tour sont ajouté -> le survivant à donc $1$ action restante pour finir sont tour

##### si effrayé (voir action `odorat` du monstre)
- ramasser une ressources `2 action`
    - le joueur choisi la ressource a ramasser parmi celles disponible sur la case où il se trouve `d: 11|7|5(25%)`
        - un échec entraîne l'un des effets suivants (second lancé de dés, seul le premier effet étant validé par le lancé est déclenché):
            - `d: 14|11|10(50%)` rien ne se passe
            - `d: 16|13|15(75%)` se blesse -> marcher coûte 2 actions pour le tour prochain, le survivant ne peux pas courir pendant un tour
            - `d: 24|20|20(100%)` s'énerve -> indique au monstre la position exacte du survivant, le survivant perd $1$ tour d'état effrayé
    - s'il n'y a pas de ressource sur la case actuelle le point d'action est perdu
- courir `2 action`
    - déplacement de $2$ cases
        - risque de tomber de `d: 11|7|5(25%)` -> `marcher` coûte `2 actions` pour le tour prochain, le survivant ne peux pas courir pendant un tour
        - un survivant effrayé qui cours doit indiquer la direction de son déplacement (`nord`, `sud`, `est`, `ouest`)

#### Quelques notions
Chaque point d'actions restant à la fin du tour est perdu

Quand un survivant se fait `manger` :
- le monstre récupère $2\ points\ de\ vie$
- le survivant `mangé` est à terre jusqu'à ce qu'il soit `relevé`
    - un survivant à terre ne peux effectuer aucune action mais à le droit de communiquer
- le survivant à `d: 9|5|2(10%)` de voir le nom de la carte du monstre `dans ce cas il est le seul à la voir`

**Sauf contre-indication, si les joueurs communiquent ou se montrent des cartes, ils doivent le faire de façon à ce que tous puissent entendre la communication ou voir les cartes**


## début de partie
Au debut de partie chaque survivant :
- reçoit $3$ exemplaire du piège `pique`
- choisi $4$ cartes pièges parmi celles qui restent

Le joueur monstre `choisi` l'une des créatures disponibles. (sans l'indiquer aux survivants)

Le joueur monstre `choisi` sa position de départ parmi les cases disponibles pour les parties à $1\ survivant$

Les survivants choisissent ensuite leurs positions de départ, celles-ci ne doivent **pas** être sur le bord de la carte (**sauf** parties a $1\ survivant$)

Le joueur a gauche du monstre commence à jouer
Les joueurs jouent dans le sens des aiguilles d'une montre
## déroulement d'un tour
Le joueur utilise ses actions librement

A `chaque déplacement` il regarde si la case où il va est piégé si oui le piège est `activé` et le tour est terminé

Les survivants ne peuvent pas regarder les ressources de la case (où même leur présence) sans utiliser la compétence de récupération

## conditions de victoire
Le monstre gagne s'il ne reste aucun survivant capable d'effectuer des actions.

Les survivants gagnent s'il ne reste que des survivants

## Les pièges

Les debris des pieges sont inferieur ou egal au cout du piege (faut bien gerer les ressources) (chaque piege a forcement un retour minimal pour eviter une penurie)

- lance acide
- lance flamme
- eau electrifiée
- tapette a mouche motorisé géante
- leurre bruyant
- leurre de viande (cout viande + metal)
    - applique `saignement`
    - peux consommer +1 metal + acide pour avoir `explosion`
- piques
    - applique `saignement`

`saignement` : perd 1 pv par tour
`explosion` : alerte
`bruyant` : tous les joueurs sont alertés de l'activation du piège
