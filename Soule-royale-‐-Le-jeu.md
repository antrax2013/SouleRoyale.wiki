**Produit** : développer Soule Royale pour pouvoir jouer contre une IA.
**Apprentissage **: maîtriser progressivement le développement agentique.

ID | Epic | Features principales
-- | -- | --
[AG01](https://github.com/antrax2013/SouleRoyale/wiki/AG-01-%E2%80%90-Ma%C3%AEtriser-l%E2%80%99environnement-agentique) | Maîtriser l’environnement agentique | Permissions, isolation, sécurité, configuration
AG02 | Maîtriser le contexte | AGENTS.md, instructions, gestion du contexte
AG03 | Déléguer une fonctionnalité | Spécifications, critères d’acceptation, TDD
AG04 | Contrôler la qualité | Revue, conformité, analyse des décisions
AG05 | Spécialiser les agents | Analyste, développeur, testeur, reviewer
AG06 | Orchestrer les agents | Workflow, dépendances, points de validation
AG07 | Paralléliser les développements | Git worktrees, isolation, intégration
AG08 | Automatiser les contrôles | CI/CD, tests, qualité, sécurité
AG09 | Mesurer la performance | Coût, vélocité, reprises, autonomie
AG10 | Préserver la connaissance | Documentation, appropriation, réversibilité

# Définition du MVP
En tant que capitaine, je souhaite pouvoir disputer une partie complète de Soule Royale contre un capitaine artificiel jouant aléatoirement, afin de pouvoir jouer seul.

```mermaid
flowchart TD
    A["EP01 • Fiabilisation du moteur"]
    B["EP02 • État du match"]
    C["EP03 • Capitaine artificiel"]
    D["EP04 • Partie contre une IA"]
    E["MVP jouable"]
    F["EP05 • Simulation"]
    G["EP06 • Stratégies"]
    H["EP07 • Interface graphique"]
    I["EP08 • Apprentissage"]

    A --> B
    B --> C
    B --> D
    C --> D
    D --> E
    E --> F
    E --> H
    F --> G
    G --> I
```

# Notre structure de découpage
Niveau | Responsabilité | Exemple
-- | -- | --
Epic | Capacité globale | Capitaine artificiel
Feature | Capacité fonctionnelle | Générer un placement initial
User Story | Besoin contextualisé | Disposer d’un adversaire correctement positionné
Critères d’acceptation | Comportements vérifiables | Les 11 joueurs occupent une position autorisée
Scénario Gherkin | Exemple concret | Placement d’une équipe complète
Task | Travail technique | Implémenter la génération du placement

