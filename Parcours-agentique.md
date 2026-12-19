# Parcours agentique

## Objectif

Le projet Soule Royale constitue un terrain d’expérimentation
du développement logiciel assisté par des agents IA.

L’objectif est d’acquérir progressivement les compétences nécessaires
pour organiser, déléguer, contrôler et orchestrer des travaux
de développement logiciel.

Cette démarche vise à augmenter la capacité de production tout en
préservant la maîtrise technique, la capacité de décision
et la connaissance du système.

## Principes directeurs

- Apprendre par l’expérimentation.
- Accorder progressivement de l’autonomie aux agents.
- Conserver la maîtrise des décisions structurantes.
- Privilégier la simplicité des solutions.
- Vérifier les comportements par des tests.
- Mesurer les gains et les limites de chaque approche.
- Capitaliser sur les expériences et les erreurs rencontrées.
- Préserver la capacité à intervenir sans assistance.

## Vue d’ensemble

```mermaid
flowchart TD

    subgraph N1["Niveau 1 • Maîtriser"]
        AG01["AG01 • Environnement agentique"]
        AG02["AG02 • Gestion du contexte"]
        AG01 --> AG02
    end

    subgraph N2["Niveau 2 • Déléguer"]
        AG03["AG03 • Délégation"]
        AG04["AG04 • Contrôle qualité"]
        AG03 --> AG04
    end

    subgraph N3["Niveau 3 • Orchestrer"]
        AG05["AG05 • Spécialisation"]
        AG06["AG06 • Orchestration"]
        AG07["AG07 • Parallélisation"]
        AG05 --> AG06 --> AG07
    end

    subgraph N4["Niveau 4 • Industrialiser"]
        AG08["AG08 • Automatisation"]
    end

    AG02 --> AG03
    AG04 --> AG05
    AG07 --> AG08

    subgraph TRANS["Compétences transversales"]
        AG09["AG09 • Mesure de la performance"]
        AG10["AG10 • Préservation de la connaissance"]
    end

    AG01 -.-> TRANS
    AG08 -.-> TRANS

    classDef maitriser fill:#dbeafe,stroke:#2563eb,color:#172554
    classDef deleguer fill:#dcfce7,stroke:#16a34a,color:#14532d
    classDef orchestrer fill:#fef3c7,stroke:#d97706,color:#78350f
    classDef industrialiser fill:#f3e8ff,stroke:#9333ea,color:#581c87
    classDef transversal fill:#f1f5f9,stroke:#64748b,color:#0f172a

    class AG01,AG02 maitriser
    class AG03,AG04 deleguer
    class AG05,AG06,AG07 orchestrer
    class AG08 industrialiser
    class AG09,AG10 transversal
```

## Niveau 1 — Maîtriser

Comprendre le fonctionnement d’un agent et maîtriser
son environnement d’exécution.

| ID | Epic | Compétences visées |
|---|---|---|
| AG01 | [Maîtriser l’environnement agentique](https://github.com/antrax2013/SouleRoyale/wiki/AG-01-%E2%80%90-Ma%C3%AEtriser-l%E2%80%99environnement-agentique) | Permissions, isolation, sécurité, configuration |
| AG02 | Maîtriser le contexte | AGENTS.md, instructions, gestion du contexte, Context Engineering |

### Critères de réussite

- Comprendre les capacités et les limites d’un agent.
- Configurer ses permissions.
- Vérifier les restrictions effectivement appliquées.
- Maîtriser les informations mises à sa disposition.
- Définir les règles permanentes de développement.

## Niveau 2 — Déléguer

Être capable de confier une mission délimitée à un agent
et d’en contrôler la réalisation.

| ID | Epic | Compétences visées |
|---|---|---|
| AG03 | Déléguer une fonctionnalité | Spécifications, critères d’acceptation, TDD, autonomie |
| AG04 | Contrôler la qualité | Revue de code, conformité fonctionnelle, analyse des décisions |

### Critères de réussite

- Formaliser une mission suffisamment précise.
- Définir le périmètre d’intervention d’un agent.
- Identifier les points de validation humaine.
- Contrôler le respect des conventions de développement.
- Détecter les dérives fonctionnelles et techniques.
- Comprendre et reprendre le code produit.

## Niveau 3 — Orchestrer

Organiser la collaboration de plusieurs agents disposant
de responsabilités distinctes.

| ID | Epic | Compétences visées |
|---|---|---|
| AG05 | Spécialiser les agents | Responsabilités, instructions et compétences spécialisées |
| AG06 | Orchestrer les agents | Workflows, dépendances, coordination, validations |
| AG07 | Paralléliser les développements | Git worktrees, isolation, gestion des conflits, intégration |

### Critères de réussite

- Définir des responsabilités complémentaires.
- Organiser les échanges entre agents.
- Maîtriser les dépendances entre les missions.
- Exécuter plusieurs travaux en parallèle.
- Garantir la cohérence des réalisations.
- Conserver la maîtrise de l’intégration.

## Niveau 4 — Industrialiser

Rendre les processus de développement agentique reproductibles,
observables et progressivement automatisables.

| ID | Epic | Compétences visées |
|---|---|---|
| AG08 | Automatiser les contrôles | CI/CD, tests automatisés, qualité, sécurité, observabilité |

### Critères de réussite

- Automatiser les contrôles reproductibles.
- Détecter les anomalies et les régressions.
- Identifier les responsabilités nécessitant une intervention humaine.
- Reproduire l’environnement agentique sur un autre projet.
- Adapter l’organisation en fonction des résultats observés.

## Compétences transversales

Ces compétences sont travaillées dès le début du parcours
et accompagnent l’ensemble des expérimentations.

### AG09 — Mesurer la performance

Évaluer les bénéfices et les coûts du développement agentique.

Les indicateurs envisagés sont les suivants.

- Charge initialement estimée.
- Temps humain investi.
- Temps d’exécution des agents.
- Temps de supervision.
- Temps de revue.
- Temps de reprise et de correction.
- Nombre d’itérations nécessaires.
- Coût économique.
- Qualité des livrables.

### AG10 — Préserver la connaissance

Conserver la maîtrise intellectuelle et technique du système
malgré la délégation croissante des travaux de développement.

À l’issue d’une réalisation, le développeur doit être capable de :

- Expliquer le fonctionnement de la fonctionnalité.
- Identifier les composants impliqués.
- Comprendre et justifier les décisions techniques.
- Anticiper les conséquences d’une évolution.
- Localiser et diagnostiquer une anomalie.
- Modifier le code sans assistance.
- Transmettre la connaissance acquise.

## Démarche expérimentale

Chaque expérimentation pourra faire l’objet d’un retour d’expérience
permettant de documenter les éléments suivants.

- Le contexte.
- L’objectif.
- L’hypothèse de départ.
- Le protocole expérimental.
- Les résultats observés.
- Les difficultés rencontrées.
- Les enseignements.
- Les ajustements retenus.

Le parcours évoluera en fonction des compétences acquises,
des résultats obtenus et des limites rencontrées.

## Question directrice

> Peut-on réellement prétendre conserver la maîtrise des décisions
> lorsqu’on délègue également les circonstances qui nous permettent
> de prendre conscience de leur existence ?