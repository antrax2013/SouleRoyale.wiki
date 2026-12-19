# Cadrage

## Structure de découpage

| Niveau | Responsabilité |
|---|---|
| Epic | Capacité globale |
| Feature | Capacité fonctionnelle |
| User Story | Besoin contextualisé |
| Check | Vérification préalable |
| Spike | Recherche pour lever une incertitude |
| Task | Travail technique |

Le niveau de découpage est adapté à la complexité du besoin.
Chaque élément doit apporter une information ou une valeur utile.

## Organisation des sprints

Un sprint dure deux semaines, soit dix jours ouvrés.

Les travaux sont sélectionnés en fonction de leur priorité,
de leurs dépendances et de la capacité disponible.

## Story Points

L’estimation repose sur une échelle de tailles (T-shirt sizing)
associée à une charge de travail estimée.

| Taille | Charge estimée | Part du sprint |
|---|---|---|
| XS | < 1 jour | < 10 % |
| S | 1 à < 2 jours | < 20 % |
| M | 2 à < 2,5 jours | < 25 % |
| L | 2,5 à < 5 jours | < 50 % |
| XL | 5 à < 10 jours | < 100 % |
| XXL | ≥ 10 jours | À découper |

### Règles d’estimation

- L’estimation est réalisée avant le développement.
- Elle inclut la conception, l’implémentation, les tests et le refactoring.
- Une tâche XXL doit être découpée avant son intégration dans un sprint.
- L’estimation initiale est conservée pour permettre les analyses rétrospectives.
- Un agent peut proposer une estimation.
- La validation de l’estimation relève d’une décision humaine.

Le référentiel d’estimation pourra évoluer en fonction
des retours d’expérience.

## Definition of Ready (DoR)

Une issue est considérée comme prête à être réalisée lorsque
l’ensemble des critères applicables est satisfait.

- [ ] L’objectif est explicite.
- [ ] La valeur attendue est identifiée.
- [ ] Le périmètre est défini.
- [ ] Les exclusions sont précisées si nécessaire.
- [ ] Les critères d’acceptation sont vérifiables.
- [ ] Les dépendances sont identifiées.
- [ ] L’estimation est réalisée.
- [ ] Le livrable attendu est défini.
- [ ] Les décisions métier nécessaires ont été prises.
- [ ] Le niveau d’autonomie est défini.
- [ ] Les points d’arrêt nécessitant une intervention humaine sont identifiés.

## Definition of Done (DoD)

Une issue est considérée comme terminée lorsque l’ensemble
des critères applicables est satisfait.

### Conformité fonctionnelle

- [ ] Les critères d’acceptation sont satisfaits.
- [ ] Les règles métier sont respectées.
- [ ] Le périmètre de l’issue est respecté.
- [ ] Aucun comportement supplémentaire non demandé n’a été introduit.

### Qualité du code

- [ ] Les conventions de développement sont respectées.
- [ ] Le code est concis, lisible et compréhensible.
- [ ] Les responsabilités sont clairement identifiées.
- [ ] Le code inutile ou devenu obsolète dans le périmètre est supprimé.
- [ ] Aucune complexité injustifiée n’a été introduite.
- [ ] Aucune dépendance inutile n’a été ajoutée.

### Tests et validation

- [ ] Le développement respecte la démarche TDD.
- [ ] Les nouveaux comportements sont couverts par des tests automatisés.
- [ ] Les cas limites pertinents sont couverts.
- [ ] Les tests existants passent.
- [ ] La compilation réussit.
- [ ] Aucune régression connue n’est introduite.

### Documentation

- [ ] La documentation impactée est mise à jour.
- [ ] Les décisions architecturales significatives sont documentées.
- [ ] Les éventuelles limites identifiées sont explicitées.

### Revue et appropriation

- [ ] Les modifications ont été relues.
- [ ] Les décisions techniques sont comprises et justifiées.
- [ ] Le fonctionnement de la solution est compris.
- [ ] La capacité à maintenir et faire évoluer le code est préservée.

### Développement délégué à un agent

- [ ] Le contrat de délégation a été respecté.
- [ ] Les limites d’autonomie ont été respectées.
- [ ] Les décisions nécessitant un arbitrage humain ont été validées.
- [ ] Les modifications réalisées sont identifiées.
- [ ] Les résultats des vérifications sont communiqués.
- [ ] Les écarts éventuels sont signalés.

### Livraison et mise en production

- [ ] Les modifications sont intégrées à la branche principale.
- [ ] Les contrôles d’intégration continue sont satisfaits.
- [ ] Une version de l’application est identifiée.
- [ ] Une release GitHub est publiée.
- [ ] Les exécutables sont disponibles au téléchargement.
- [ ] Les instructions d’installation et d’utilisation sont disponibles.
- [ ] Le bon fonctionnement de la version publiée est vérifié.

## Conditions de clôture

Les conditions de clôture dépendent de la nature du travail réalisé.

| Type | Condition de clôture |
|---|---|
| Epic | L’objectif est atteint et les éléments nécessaires à sa réalisation sont terminés. |
| Feature | La fonctionnalité est disponible et vérifiée en production. |
| User Story | Le besoin est satisfait et vérifié en production. |
| Bug | La correction est disponible et vérifiée en production. |
| Check | La vérification est réalisée et son résultat est validé. |
| Spike | L’investigation est terminée et ses conclusions sont validées. |
| Task | Le livrable est réalisé et validé. |

## Cycle de vie d’une issue

| Statut | Signification |
|---|---|
| Backlog | Besoin identifié |
| Ready | Definition of Ready satisfaite |
| In progress | Réalisation en cours |
| In review | Revue en cours |
| Ready to deploy | Réalisation validée et intégrée |
| Deployed | Version publiée, vérification en attente |
| Done | Definition of Done satisfaite |

```mermaid
flowchart TD
    A[Backlog] --> B[Ready]
    B --> C[In progress]
    C --> D[In review]
    D -->|Corrections| C
    D -->|Validation| E[Ready to deploy]
    E --> F[Deployed]
    F -->|Vérification réussie| G[Done]
    F -->|Anomalie| C
    D -->|Livrable non déployable validé| G
```

Les étapes de livraison et de déploiement s’appliquent uniquement
aux travaux produisant un élément destiné à la production.

## Définition de la production

Pour la version console de Soule Royale, la mise en production
correspond à la publication d’une release GitHub utilisable
par les utilisateurs finaux.

L’utilisateur doit pouvoir télécharger et exécuter l’application
sans disposer d’un environnement de développement ni compiler
le code source.

Une fonctionnalité est considérée comme terminée lorsqu’elle
est disponible et vérifiée dans une release de production.

## Stratégie de livraison

### Préversion (Pre-release)

Une préversion permet de mettre à disposition des testeurs
une version fonctionnelle de l’application afin de :

- Vérifier les conditions d’installation et d’utilisation.
- Identifier les anomalies.
- Évaluer l’expérience utilisateur.
- Recueillir des propositions d’amélioration.

Les anomalies et les évolutions retenues alimentent le backlog.

La publication d’une préversion ne suffit pas à satisfaire
la Definition of Done d’une fonctionnalité.

### Version de production (Release)

Une version de production est une version validée et mise
à disposition des utilisateurs finaux.

Chaque version de production doit être identifiable,
téléchargeable et accompagnée des informations nécessaires
à son utilisation.

### Cycle de livraison

```mermaid
flowchart TD
    A[Besoin utilisateur] --> B[Backlog]
    B --> C[Développement]
    C --> D[Revue humaine]
    D --> E[Préversion]
    E --> F[Tests utilisateurs]
    F --> G{Validation}
    G -->|Corrections nécessaires| B
    G -->|Validé| H[Production]
    H --> I[Retours utilisateurs]
    I --> B
```

## Gouvernance et responsabilités

La délégation d’une mission à un agent ne transfère pas
la responsabilité des décisions humaines.

L’humain reste responsable de la conservation de la connaissance
et de la compréhension du produit, de son fonctionnement,
de son architecture et des décisions qui ont conduit à sa conception.

### Responsabilités humaines

- Conserver la connaissance et la compréhension fonctionnelle et technique du produit.
- Maintenir la capacité à intervenir aisément et de manière autonome dans le code.
- Définir les objectifs et les priorités.
- Valider les estimations.
- Arbitrer les décisions métier.
- Valider les décisions architecturales structurantes.
- Définir le niveau d’autonomie des agents.
- Contrôler les réalisations.
- Autoriser les publications.
- Valider la clôture des issues.

### Responsabilités des agents

- Respecter le périmètre de la mission.
- Respecter les conventions du projet.
- Respecter les permissions accordées.
- Signaler les ambiguïtés et les incohérences.
- Identifier les décisions nécessitant un arbitrage humain.
- Justifier les choix techniques réalisés.
- Restituer les résultats des vérifications.
- Respecter les points d’arrêt définis.

### Autorisation des transitions

| Transition | Agent | Humain |
|---|---|---|
| Backlog → Ready | Proposition | Validation |
| Ready → In progress | Sur délégation | Autorisation |
| In progress → In review | Proposition | Validation |
| In review → Ready to deploy | Proposition | Validation |
| Ready to deploy → Deployed | Autorisation explicite requise | Autorisation |
| Deployed → Done | Proposition | Validation |

Seul un humain peut déclarer une issue terminée.

### Restrictions initiales

Sans autorisation humaine explicite, un agent ne peut pas :

- Modifier le périmètre fonctionnel d’une issue.
- Modifier les critères d’acceptation.
- Supprimer ou affaiblir un test existant.
- Introduire une dépendance.
- Modifier une décision architecturale validée.
- Effectuer un commit.
- Effectuer un push.
- Fusionner une Pull Request.
- Publier une préversion ou une release.

Ces restrictions pourront évoluer en fonction du niveau
de maîtrise acquis et des résultats des expérimentations.