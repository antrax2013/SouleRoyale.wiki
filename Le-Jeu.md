# La Soule Royale

## Principe du jeu

La Soule Royale est un jeu de stratégie opposant deux équipes de onze joueurs,
chacune dirigée par un capitaine.

L’objectif est de pousser la soule dans la zone d’en-but adverse.

Les deux capitaines définissent simultanément les instructions de leurs joueurs.
L’arbitre les résout ensuite dans un ordre déterminé.

## Le terrain

Le terrain est composé de sept lignes.

- Une ligne centrale.
- Trois lignes dans chaque camp.
- Les deux lignes situées aux extrémités constituent les zones d’en-but.

Au début de la partie, la soule est positionnée sur la ligne centrale.

## Les équipes

Chaque équipe est composée de onze joueurs numérotés de 1 à 11.

- L’équipe rouge est l’équipe qui reçoit.
- L’équipe bleue est l’équipe visiteuse.

Chaque joueur dispose initialement de quatre points de vie.

## Déroulement d’une partie

### Placement initial

Chaque capitaine détermine la position initiale de ses onze joueurs
sur les trois lignes de son camp.

Les lignes sont numérotées de 1 à 3 pour chaque équipe.

| Ligne | Position |
|---|---|
| 0 | Ligne centrale |
| 1 | Ligne la plus proche de la ligne centrale |
| 2 | Ligne intermédiaire |
| 3 | Zone d’en-but |

### Initiative

À chaque tour, une équipe est désignée comme équipe active
et l’autre comme équipe passive.

L’équipe rouge dispose systématiquement de l’initiative au premier tour
et constitue donc l’équipe active.

L’initiative alterne ensuite entre les deux équipes à chaque tour.

| Tour | Équipe active | Équipe passive |
|---|---|---|
| 1 | 🔴 Rouge | 🔵 Bleue |
| 2 | 🔵 Bleue | 🔴 Rouge |
| 3 | 🔴 Rouge | 🔵 Bleue |
| 4 | 🔵 Bleue | 🔴 Rouge |
| 5 | 🔴 Rouge | 🔵 Bleue |
| 6 | 🔵 Bleue | 🔴 Rouge |
| 7 | 🔴 Rouge | 🔵 Bleue |

### Définition des instructions

À chaque tour, les deux capitaines transmettent à l’arbitre
une instruction pour chacun de leurs joueurs.

Les instructions sont définies simultanément et indépendamment.

| Instruction | Action |
|---|---|
| `0` | Rester immobile |
| `+` | Avancer d’une ligne |
| `-` | Reculer d’une ligne |
| `1` à `11` | Frapper le joueur adverse désigné |
| `X` | Joueur KO |

### Résolution des instructions

L’arbitre résout alternativement les instructions des deux équipes
dans l’ordre croissant des numéros des joueurs.

1. Joueur n° 1 de l’équipe active.
2. Joueur n° 1 de l’équipe passive.
3. Joueur n° 2 de l’équipe active.
4. Joueur n° 2 de l’équipe passive.
5. Et ainsi de suite jusqu’au joueur n° 11 de l’équipe passive.

Chaque instruction est résolue en tenant compte de l’état du terrain
au moment de son exécution.

Les actions précédentes peuvent donc influencer la résolution
des actions suivantes.

## Mécanismes de jeu

Lorsqu’une instruction de déplacement conduirait un joueur hors des limites du terrain, cette instruction est sans effet. Le joueur conserve sa position et la résolution des instructions suivantes se poursuit normalement.

Cette règle s’applique aux deux équipes.

### Immobilité

Un joueur qui reçoit l’instruction de rester immobile conserve sa position
et n’effectue aucune action.

### Avancer

Un joueur qui avance se déplace d’une ligne en direction
de l’en-but adverse.

Lorsqu’il avance sur une ligne occupée par la soule,
il la pousse obligatoirement d’une ligne vers l’en-but adverse.

### Reculer

Un joueur qui recule se déplace d’une ligne en direction
de son propre en-but.

Un joueur qui recule ne déplace jamais la soule.

### Frapper

Un joueur peut frapper un adversaire désigné si celui-ci se trouve
sur la même ligne que lui au moment de la résolution de son instruction.

Si l’adversaire ne se trouve pas sur la même ligne,
la frappe est sans effet.

Chaque frappe réussie retire un point de vie à l’adversaire.

### KO

Un joueur dont les points de vie sont épuisés est déclaré KO.

Il ne peut plus effectuer d’action jusqu’à la fin de la partie.

Si un joueur est déclaré KO avant la résolution de son instruction,
celle-ci n’est pas exécutée.

## Fin de partie

Une partie comporte au maximum sept tours.

### Victoire

Dès que la soule atteint une zone d’en-but, la partie s’arrête immédiatement.

L’équipe adverse de celle dont l’en-but est atteint remporte la partie.

Les instructions restantes du tour ne sont pas exécutées.

### Match nul

Si aucune équipe n’a marqué à l’issue du septième tour,
la partie se termine par un match nul.