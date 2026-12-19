# Conventions de développement

Ces conventions s’appliquent aux développeurs et aux agents de Soule Royale. Elles complètent le [cadrage](https://github.com/antrax2013/SouleRoyale/wiki/Cadrage). Le code doit rester compréhensible et modifiable sans l’assistance de son auteur.

## Simplicité et nécessité

- **KISS**. Choisir la solution la plus simple qui satisfait les critères d’acceptation. Préférer une intention claire à quelques lignes économisées.
- **YAGNI**. Chaque abstraction, dépendance ou mécanisme d’extension doit répondre à un besoin actuel.
- Supprimer ce que la modification rend inutile dans son périmètre. Laisser le reste du code en place tant qu’aucun bénéfice concret ne justifie d’y toucher.

## Responsabilités et abstractions

### Duplication de connaissance (DRY)

> La ressemblance du code est un indice de mutualisation possible. Le besoin en est la justification.

Deux objets peuvent avoir une propriété `Name` et évoluer indépendamment. Si le consommateur affiche uniquement une chaîne, lui passer cette chaîne suffit. Avant de créer un contrat commun, identifier les traitements réellement partagés et le couplage introduit.

### Responsabilité unique (SRP)

Regrouper les comportements qui évoluent pour les mêmes raisons. Une fonction pure locale suffit lorsqu’elle isole clairement un calcul. Si la seule justification d’une extraction est la réutilisation, attendre un deuxième usage réel.

Une responsabilité métier autonome peut justifier une classe dédiée dès le premier consommateur, notamment pour l’isoler dans les tests. Nommer le bénéfice attendu avant de disperser le code.

### Ouverture à l’extension (OCP)

Choisir les axes de variation à protéger. Pour les instructions classiques, un `switch` court qui délègue à des fonctions nommées permet de lire toutes les possibilités au même endroit. Garder la sélection et les calculs à des niveaux d’abstraction distincts.

Réexaminer ce choix si plusieurs variantes doivent coexister ou si la même règle doit être modifiée à plusieurs endroits. Séparer moteur et affichage. Si une évolution touche les deux, préciser les comportements attendus dans les critères d’acceptation et les couvrir par des tests.

### Substitution de Liskov (LSP)

Une implémentation doit accepter les situations prévues par le contrat, tenir ses garanties et préserver ses invariants. Vérifier également les cas d’échec autorisés.

Si le contrat garantit des instructions pour une partie en cours sans historique, un capitaine ne peut pas exiger un appel préalable à `SetHistory`. Renvoyer un `Result.Failure` à la place d’une exception laisserait la violation intacte.

## Lisibilité et nommage

- Nommer une fonction selon son intention. Organiser la lecture du général vers le détail.
- Donner un nom métier aux conditions. Utiliser directement une expression booléenne courte et explicite. Extraire une variable si elle apporte du sens ou allège la lecture.
- Pour une condition négative, préférer un booléen explicite comme `isNotOnSameLine`. Décomposer les prédicats intermédiaires uniquement si la lecture y gagne.
- Remplacer les nombres et chaînes portant une signification métier par des constantes nommées. Garder une constante privée dans sa classe quand elle seule l’utilise. Regrouper les constantes partagées par concept métier dans une classe statique.

```csharp
var isInactive = obj.Reasons.Contains(Reason.Inactive);
```

## État et invariants

Identifier l’origine de chaque contrainte. Le domaine porte les règles métier. Adapter les choix de stockage aux besoins du domaine. Si une limite technique incontournable affecte l’utilisateur, demander un arbitrage.

- Construire un état valide. Choisir des types qui excluent les valeurs impossibles quand c’est pertinent.
- Pour une contrainte locale à une propriété, protéger l’affectation dans le setter ou l’accesseur `init`.
- Pour des valeurs interdépendantes, interdire les écritures publiques séparées. Exposer une opération métier unique qui valide les valeurs ensemble.
- Préserver la cohérence à la fin de l’opération, y compris en cas d’échec. Un état intermédiaire incohérent doit rester inobservable. En présence de concurrence, une méthode unique ne suffit pas à garantir l’atomicité.
- Privilégier les fonctions pures pour les calculs. Une copie avec `with` peut partager des références mutables avec l’original. Vérifier que le nouvel état respecte les invariants.

**Exemple.** Pour déplacer une période du 10–15 janvier au 20–25 janvier, appeler `ChangeDates` avec les deux dates. Le résultat ne doit pas dépendre de l’ordre d’affectation.

## Validation et tests

- Justifier tout contrôle préalable par une exigence métier ou technique. Éviter de refaire dans le repository les validations garanties par le modèle.
- Refuser une écriture connue comme invalide. Éviter une requête de disponibilité avant chaque sauvegarde. Prévoir le traitement des échecs à l’exécution.
- Privilégier le Result Pattern pour les échecs maîtrisés. Réserver les exceptions aux situations exceptionnelles.
- Suivre le cycle TDD. Observer l’échec attendu, faire passer le test, puis simplifier en conservant les tests au vert.
- Nommer localement les valeurs déterminantes du scénario. Préfixer par `any` les données dont la valeur précise importe peu.
- Définir les résultats attendus indépendamment du code testé. Pour vérifier la limite des sept tours, déclarer `const int expectedNumberOfTurns = 7;` dans le test. Réutiliser la constante de production masquerait une modification accidentelle de cette limite.

## Refactoring et arbitrage

Appliquer la Boy Scout Rule avec discernement. Justifier chaque changement, préserver le comportement observable pendant un refactoring et vérifier la non-régression.

| Situation | Conduite à tenir |
|---|---|
| Nettoyage nécessaire identifié en amont | Créer une tâche distincte dans le [backlog](https://github.com/users/antrax2013/projects/4), la relier à la Feature et la traiter avant celle-ci. |
| Adaptation indispensable au nouveau comportement ou simplification du cycle TDD | L’intégrer à la Feature. L’ampleur seule ne détermine pas le découpage. |
| Nettoyage autonome nécessaire découvert en cours de réalisation | Suspendre la Feature et appliquer la règle d’escalade ci-dessous. |
| Amélioration indépendante | La signaler sans intervenir. |
| Préférence cosmétique sans bénéfice identifié | S’abstenir. |

**Exemple du bouclier.** Simplifier au préalable le calcul des dégâts à comportement constant relève d’une tâche préparatoire. Introduire l’état de protection et adapter les conséquences d’une frappe relève de la Feature.

### Règle d’escalade des agents

1. Suspendre la Feature et préserver les travaux en cours.
2. Expliquer le blocage, son impact et les options envisagées.
3. Attendre l’arbitrage humain.
4. Si le nettoyage est retenu, le faire inscrire dans une tâche dédiée, puis le traiter séparément dans les limites des autorisations reçues.
5. Vérifier la non-régression et attendre la validation avant de reprendre la Feature.

L’agent ne doit effectuer aucun push. La clôture d’une issue reste une décision humaine.
