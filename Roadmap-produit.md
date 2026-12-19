# Roadmap produit

## Objectif

La roadmap présente les évolutions envisagées de Soule Royale,
leurs objectifs et leurs dépendances fonctionnelles.

Elle s’organise autour de trois horizons.

- **MVP** : disposer d’une première version jouable.
- **Évolutions** : enrichir les capacités stratégiques de l’IA
  et améliorer l’expérience de jeu.
- **Exploration** : expérimenter de nouvelles approches
  d’intelligence artificielle.

Le suivi opérationnel et la priorisation des fonctionnalités
sont disponibles dans le [backlog](https://github.com/users/antrax2013/projects/4).

## Vue d’ensemble

```mermaid
flowchart TD

    subgraph MVP["MVP"]
        EP01["EP01 • Fiabilisation du moteur"]
        EP02["EP02 • État du match"]
        EP03["EP03 • Capitaine artificiel"]
        EP04["EP04 • Partie contre une IA"]
        V1(["Première version jouable"])

        EP01 --> EP02
        EP02 --> EP03
        EP02 --> EP04
        EP03 --> EP04
        EP04 --> V1
    end

    subgraph EVOL["Évolutions"]
        EP05["EP05 • Simulation de matchs"]
        EP06["EP06 • Intelligence stratégique"]
        EP07["EP07 • Interface graphique"]

        EP05 --> EP06
    end

    subgraph EXPL["Exploration"]
        EP08["EP08 • Apprentissage automatique"]
    end

    V1 --> EP05
    V1 --> EP07
    EP06 --> EP08

    classDef mvp fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef evolution fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef exploration fill:#f3e8ff,stroke:#9333ea,color:#581c87

    class EP01,EP02,EP03,EP04,V1 mvp
    class EP05,EP06,EP07 evolution
    class EP08 exploration
```

## Horizon 1 — MVP

L’objectif est de permettre à un capitaine humain de disputer
une partie complète contre un capitaine artificiel produisant
des instructions aléatoires valides.

Une interface console est envisagée pour cette première version.

| Epic | Objectif |
|---|---|
| [EP01 – Fiabilisation du moteur de jeu](https://github.com/antrax2013/SouleRoyale/issues/1) | Garantir la conformité du moteur aux règles du jeu. |
| [EP02 – Consultation de l’état du match](https://github.com/antrax2013/SouleRoyale/issues/7) | Permettre l’observation de la situation de jeu. |
| [EP03 – Capitaine artificiel](https://github.com/antrax2013/SouleRoyale/issues/13) | Générer un placement initial et des instructions de jeu valides. |
| [EP04 – Partie contre une IA](https://github.com/antrax2013/SouleRoyale/issues/18) | Permettre à un capitaine humain de disputer une partie complète contre une IA. |

### Critères de réussite

- Le moteur applique les règles du jeu.
- Le capitaine humain peut positionner ses joueurs.
- Le capitaine humain peut transmettre ses instructions à chaque tour.
- Le capitaine artificiel produit des instructions valides.
- Les deux capitaines disposent des mêmes informations de jeu.
- Le capitaine humain peut consulter l’état du match après chaque tour.
- La partie se termine dans le respect des conditions de victoire ou de match nul.

## Horizon 2 — Évolutions

L’objectif est d’améliorer progressivement les capacités du capitaine
artificiel et l’expérience du joueur.

Deux axes d’évolution peuvent être menés indépendamment après le MVP.

### Intelligence artificielle

| Epic | Objectif |
|---|---|
| [EP05 – Simulation de matchs](https://github.com/antrax2013/SouleRoyale/issues/25) | Exécuter des matchs automatisés et mesurer les performances des stratégies. |
| [EP06 – Intelligence stratégique](https://github.com/antrax2013/SouleRoyale/issues/31) | Développer des stratégies de jeu de complexité croissante et évaluer leur efficacité. |

La simulation permettra de comparer les stratégies dans des conditions
reproductibles et d’évaluer objectivement leurs performances.

### Expérience utilisateur

| Epic | Objectif |
|---|---|
| [EP07 – Interface graphique](https://github.com/antrax2013/SouleRoyale/issues/38) | Faciliter la compréhension du terrain, la prise de décision et la visualisation des actions. |

## Horizon 3 — Exploration

L’objectif est d’étudier la capacité d’un capitaine artificiel
à améliorer ses performances grâce à l’expérience acquise.

| Epic | Objectif |
|---|---|
| [EP08 – Apprentissage automatique](https://github.com/antrax2013/SouleRoyale/issues/44) | Explorer les mécanismes permettant à une IA d’apprendre à jouer. |

Les approches techniques seront déterminées en fonction des résultats
obtenus lors des phases précédentes.

## Évolutions potentielles

Les fonctionnalités suivantes pourront faire l’objet de réflexions ultérieures.

- Multijoueur.
- Championnats.
- Compétitions entre capitaines artificiels.

Ces fonctionnalités ne font l’objet d’aucun engagement de réalisation
à ce stade.