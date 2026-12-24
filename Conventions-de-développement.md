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

### Ségrégation des interfaces (ISP)

Définir les contrats à partir des besoins réels des consommateurs. Si la transmission d’une donnée suffit, la transmettre directement. Composer plusieurs interfaces quand leurs rôles sont complémentaires.

Une méthode inutilisée par un consommateur ne justifie pas à elle seule une nouvelle interface. Examiner ce qu’elle impose. Une dépendance dédiée, un accès en écriture injustifié ou une responsabilité indépendante peuvent motiver la séparation.

**Exemple.** Déterminer le vainqueur relève du moteur. Calculer des statistiques exploite les résultats du moteur et peut évoluer indépendamment de l’arbitrage.

### Inversion des dépendances (DIP)

L’injection détermine comment un composant reçoit ses collaborateurs. L’inversion concerne le sens des dépendances dans le code. Injecter une classe concrète laisse une référence directe à cette classe.

- Définir les contrats selon les besoins du cœur de l’application. Les détails d’infrastructure s’adaptent à ces contrats.
- Si l’application a besoin de rendre un match, elle peut définir `IGameRenderer`. L’adaptateur console implémente ce port. L’application doit pouvoir compiler sans référencer cet adaptateur.
- Envisager un projet de contrats communs lorsque plusieurs applications réutilisent réellement ces contrats. Éviter les interfaces systématiques autour des règles pures et stables.

### Orchestration

L’orchestrateur coordonne les collaborateurs nécessaires à son cas d’usage. Un constructeur très fourni invite à vérifier leur cohésion. Extraire un service intermédiaire si sa responsabilité peut être nommée et justifiée.

Proscrire les *Dependency Bags*, ces objets qui transportent des dépendances sans assumer de responsabilité propre. Regrouper les paramètres ne réduit pas le travail de coordination.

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

## Fonctions pures et immutabilité

- Rendre les entrées explicites pour que le lecteur puisse raisonner localement. Un calcul pur produit le même résultat pour les mêmes entrées, sans modifier ses paramètres ni l’état extérieur.
- Privilégier les données immuables et les contrats de lecture seule. Par défaut, les données confiées à la fonction restent la propriété de l’appelant.
- Retourner un nouvel état pour une transformation. Une mutation strictement locale est acceptable si elle simplifie le calcul ou améliore ses performances sans effet observable.
- Effectuer une copie défensive pour un besoin identifié, par exemple trier sans modifier l’ordre fourni par l’appelant. Une vue en lecture seule laisse d’autres détenteurs de la source libres de la modifier.
- Isoler les effets de bord, notamment les accès au stockage et la journalisation, dans les composants qui en ont la responsabilité.

### Collections et exécution différée

Par défaut, matérialiser le résultat à la frontière du traitement. À l’intérieur, composer les étapes LINQ dans des fonctions privées nommées sans créer de collections intermédiaires inutiles. Vérifier combien de fois la source est énumérée.

| Besoin du consommateur | Choix à privilégier |
|---|---|
| Bilan final d’une série de matchs | Agréger les compteurs en un passage et retourner le bilan. |
| Export progressif de chaque match | Exposer un flux si cela répond au besoin. Préciser quand le calcul démarre, si une seconde lecture le relance et quand les erreurs remontent. |
| Plusieurs analyses des mêmes matchs | Conserver les données utiles en mémoire ou sur disque selon leur volume. |
| Écriture groupée | Traiter par lots si le coût des écritures individuelles le justifie. |

**Risque.** Deux appels à `Count` avec des prédicats différents sur un générateur qui simule les matchs à chaque parcours peuvent compter les victoires rouges et bleues sur deux séries distinctes.

## Bibliothèques et infrastructure

### Choisir une solution

1. Vérifier les capacités du langage et de sa bibliothèque standard.
2. Avant de développer une solution technique maison, rechercher les bibliothèques existantes et les évaluer sur les cas réels du projet, notamment les cas limites.
3. Évaluer la complexité du problème et notre maîtrise de ses subtilités. Pour une grammaire complexe comme CSS, privilégier un parseur éprouvé.
4. Comparer les coûts d’intégration et de maintenance. Examiner maturité, sécurité, licence et dépendances transitives.
5. Pour un problème simple et maîtrisé, envisager une solution maison si le coût des alternatives est disproportionné. Expliquer pourquoi les solutions évaluées ne conviennent pas.

Un agent soumet tout ajout de dépendance à validation humaine avant installation.

### Limiter la propagation du changement

- Isoler une bibliothèque tierce derrière un adaptateur lorsque son remplacement obligerait à modifier de nombreux consommateurs. Garder les types propres à la bibliothèque hors des contrats métier.
- Exprimer les besoins de persistance et de communication dans le vocabulaire du consommateur. Encapsuler `DbContext` et `HttpClient` dans les adaptateurs concernés.
- Réutiliser les abstractions du framework qui répondent au besoin. Une seconde interface reproduisant simplement `ILogger<T>` serait redondante.

### Journalisation

Journaliser de préférence dans les services applicatifs et l’infrastructure. Préserver les entités métier et les calculs purs des dépendances de journalisation. Retirer toute instrumentation temporaire à la fin de l’investigation.

Distinguer une trace de diagnostic d’un fait métier. Une trace n’est pas une garantie de reconstitution de la partie.

## Validation et erreurs

- Justifier tout contrôle préalable par une exigence métier ou technique. Éviter de refaire dans le repository les validations garanties par le modèle.
- Refuser une écriture connue comme invalide. Éviter une requête de disponibilité avant chaque sauvegarde. Prévoir le traitement des échecs à l’exécution.
- Privilégier le Result Pattern pour les échecs maîtrisés. Réserver les exceptions aux situations exceptionnelles.

## Tests et TDD

Un test décrit un comportement observable. Son nom doit permettre de comprendre la règle et le contexte dans lequel elle s’applique.

Le TDD strict est la méthode par défaut. Il guide la conception et sécurise chaque étape. Un développeur humain peut choisir une approche plus simple et plus pertinente selon le contexte.

**Pour un agent, toute dérogation au TDD strict exige un accord humain préalable.** Suspendre l’implémentation concernée, expliquer la difficulté, proposer une alternative justifiée et attendre la décision. L’accord vaut uniquement pour le cas présenté.

### Développer par petits pas

1. **Point de départ.** Exécuter les tests existants avant de modifier le code. Signaler tout échec initial et en distinguer les effets de ceux du changement.
2. **Rouge.** Écrire le plus petit test qui révèle le comportement manquant. Pour un bug, reproduire l’anomalie avant de la corriger. Exécuter le test et expliquer pourquoi il échoue. Une erreur de configuration ne prouve rien sur le comportement métier.
3. **Vert.** Écrire le minimum de code de production qui satisfait le test. Relancer le test ciblé et les tests concernés.
4. **Refactoring.** 
	Examiner systématiquement les possibilités d’amélioration de la lisibilité, de la cohésion et de l’expression des intentions, dans le code de production comme dans les tests. Appliquer les principes de la section « Refactoring et arbitrage ». 
	Garder les tests au vert et ne pas introduire de nouveau comportement pendant cette étape.
5. **Validation.** Avant de proposer l’intégration, vérifier la compilation et exécuter la suite complète. Un rouge local est une étape du TDD. Ne pas intégrer une version qui casse le build ou les tests.

Si un test passe dès sa création, vérifier ce qu’il démontre avant de changer le moteur. Il peut déjà couvrir un comportement existant. Ne pas provoquer artificiellement un échec.

### Écrire des scénarios lisibles

- Rendre visibles la situation initiale, l’action et le résultat attendu (*Arrange, Act, Assert*). Les commentaires de section sont facultatifs.
- Nommer localement les valeurs qui déterminent le résultat. Préfixer par `any` les données dont la valeur précise importe peu, par exemple `anyPlayerName`.
- Définir les attentes indépendamment de la production. Pour vérifier la limite des sept tours, déclarer `const int expectedNumberOfTurns = 7;` dans le test. Réutiliser la constante du moteur masquerait une modification accidentelle de cette limite.
- Garder les données décisives visibles. Extraire une préparation commune seulement si elle clarifie le scénario. Éviter les helpers qui cachent la condition testée.
- Rendre le test reproductible et indépendant de l’ordre d’exécution, des chemins propres à une machine, de l’heure courante et des tirages aléatoires non maîtrisés.

### Exemple métier • Le septième tour

Vérifier uniquement que le compteur vaut sept laisserait passer un moteur qui incrémente le compteur puis ignore les instructions. Le scénario suivant rend l’exécution du tour observable.

```gherkin
Scénario: Le dernier joueur peut marquer au septième tour
  Étant donné que six tours se sont terminés sans but
  Et que la soule est à une ligne de l’en-but rouge
  Et que le joueur bleu n° 11 est en jeu, juste derrière la soule
  Et que tous les autres joueurs restent immobiles
  Quand le joueur bleu n° 11 avance au septième tour
  Alors l’équipe bleue remporte la partie
```

Le rouge a l’initiative au septième tour. Le bleu n° 11 joue donc en dernier. Ce scénario distingue une résolution complète d’un arrêt prématuré, même après la vingt-et-unième instruction. Il reste à construire une situation atteignable dans le moteur. 
Vérifier également le match nul et l’arrêt immédiat après un but, en s’appuyant sur les scénarios existants lorsque leur enrichissement suffit à démontrer ces comportements.

### Une intention par test

Regrouper les assertions qui décrivent un même résultat métier. Si une frappe met le joueur KO, son état et ses incapacités à avancer et à frapper peuvent être vérifiés ensemble. Privilégier une assertion groupée comme `ShouldSatisfyAllConditions` lorsque l’outil est disponible et que les vérifications sont indépendantes.

Si le joueur est déjà KO au début du scénario, exprimer cette précondition dans le *Given*, par exemple avec `CreateKnockedOutPlayer()`. Faire confiance au helper. Si une vérification préalable est indispensable, l’isoler dans le *Given*. Réserver le *Then* aux conséquences de l’action testée.


Avant de proposer un nouveau scénario, examiner les comportements déjà couverts par les tests existants.
Privilégier l’enrichissement d’un scénario existant lorsque les assertions supplémentaires portent sur les conséquences d’une même action métier et que la lisibilité du scénario est préservée.
Chaque nouveau scénario doit apporter une garantie supplémentaire identifiable. Rechercher la pertinence de la couverture plutôt que le nombre de tests.

### Doubles de test et persistance

Privilégier les composants réels simples et déterministes. Introduire un double lorsqu’il faut maîtriser un état complexe à préparer, une dépendance externe ou une source de variabilité. Un *stub* fournit une réponse contrôlée, un *fake* offre une implémentation simplifiée et un *mock* permet de vérifier une interaction prévue par le contrat.

Tenir compte des tests existants. Séparer si possible la vérification de l’état à sauvegarder de celle de la persistance effective. Un test d’intégration peut confirmer que les données sont bien relues après écriture.

Éviter un test qui confirme uniquement que `SaveAsync` délègue un appel. Si le contrat prévoit des résultats distincts en cas de réussite, de base indisponible ou de délai dépassé, vérifier chaque comportement attendu, y compris les exceptions spécifiques prévues.

### Autonomie dans le cycle TDD

Si un sous-composant exige plusieurs cycles TDD, l’agent peut garder le scénario initial rouge localement, le mettre temporairement de côté pour repartir du vert ou isoler la dépendance avec un double. Revenir au scénario initial et vérifier le comportement complet avant de conclure. Aucun test ne doit rester désactivé du fait de cette intervention.

### Limites de la délégation

- Respecter les permissions et le point d’arrêt de la mission. Une mission limitée à la reproduction d’un bug s’arrête après la démonstration de l’échec, avant toute correction.
- Sans autorisation humaine explicite, ne pas supprimer, ignorer ou affaiblir un test existant. Si le test et la règle métier divergent, soumettre l’écart à arbitrage.
- Une analyse en lecture seule peut identifier une anomalie probable. Seule une exécution effective permet d’annoncer un résultat de test.

## Refactoring et arbitrage

Appliquer la Boy Scout Rule avec discernement. Justifier chaque changement, préserver le comportement observable pendant un refactoring et vérifier la non-régression.

| Situation | Conduite à tenir |
|---|---|
| Nettoyage nécessaire identifié en amont | Créer une tâche distincte dans le [backlog](https://github.com/users/antrax2013/projects/4), la relier à la Feature et la traiter avant celle-ci. |
| Adaptation indispensable au nouveau comportement ou simplification du cycle TDD | L’intégrer à la Feature. L’ampleur seule ne détermine pas le découpage. |
| Nettoyage autonome nécessaire découvert en cours de réalisation | Suspendre la Feature et appliquer la règle d’escalade ci-dessous. |
| Amélioration indépendante | La signaler sans intervenir. |
| Préférence cosmétique sans bénéfice identifié | S’abstenir. |

Lors du refactoring, rechercher les concepts implicites introduits pendant le développement.Identifier les données et les comportements qui participent à une même responsabilité. Évaluer la pertinence de leur regroupement.
Privilégier les types nommés lorsque ceux-ci expriment mieux un concept que des tuples ou des ensembles de paramètres.Extraire les traitements dans des fonctions nommées lorsque cela facilite la lecture et homogénéise les niveaux d’abstraction.
Appliquer ces principes au code de production comme au code de test.La création d’une abstraction doit apporter un bénéfice concret en matière de lisibilité, de cohésion ou de maintenance. Elle ne doit pas anticiper un besoin hypothétique

**Exemple du bouclier.** Simplifier au préalable le calcul des dégâts à comportement constant relève d’une tâche préparatoire. Introduire l’état de protection et adapter les conséquences d’une frappe relève de la Feature.

### Règle d’escalade des agents

1. Suspendre la Feature et préserver les travaux en cours.
2. Expliquer le blocage, son impact et les options envisagées.
3. Attendre l’arbitrage humain.
4. Si le nettoyage est retenu, le faire inscrire dans une tâche dédiée, puis le traiter séparément dans les limites des autorisations reçues.
5. Vérifier la non-régression et attendre la validation avant de reprendre la Feature.

L’agent ne doit effectuer aucun push. La clôture d’une issue reste une décision humaine.

## Compte rendu des agents

Dans cette première phase, chaque agent fournit un compte rendu à la fin de chaque tâche, même mineure ou limitée à une analyse. Conserver les huit rubriques. Une phrase par rubrique peut suffire. Indiquer « Sans objet » lorsque la rubrique ne s’applique pas.

Privilégier une communication concise et dense en informations, aussi bien dans les échanges intermédiaires que dans les comptes rendus.

Présenter les faits, les décisions, leurs justifications, les risques et les arbitrages attendus. Éviter de répéter les informations déjà communiquées ou les décisions déjà validées.

Adapter le niveau de détail à la complexité du sujet et aux besoins de compréhension du développeur humain.

| Rubrique | Contenu attendu |
|---|---|
| Objectif | Rappeler le besoin et le périmètre confié. |
| Implémentation | Résumer les modifications ou les constats d’une analyse en lecture seule. |
| Décisions techniques | Justifier les choix effectués. |
| Tests | Préciser les comportements vérifiés, l’échec initial observé en TDD et les résultats finaux. Signaler toute vérification non exécutée et pourquoi. |
| Écarts | Rappeler les dérogations validées et leur périmètre. |
| Risques | Signaler les limites et incertitudes restantes. |
| Vérification humaine | Désigner les points à examiner en priorité. |
| Appropriation du code | Identifier explicitement le point d’entrée du comportement concerné (fichier, classe et méthode). Indiquer le chemin de lecture recommandé et les principales interactions entre les composants afin de faciliter la compréhension et la reprise du code. |

## Décisions de conception à laisser ouvertes

Identifier le besoin et les conséquences d’un report avant d’adopter un mécanisme d’extension. Les agents proposent les choix structurants et attendent un arbitrage humain.

| Sujet | Ce qui permettra de décider |
|---|---|
| Forme de `VictoryRules` | Comparer sur un cas réel une fonction statique, une implémentation injectée et une méthode d’interface par défaut. Évaluer lisibilité, substitution, tests et coût de modification. |
| Historique du match | Préciser si l’on veut les états de fin de tour, le détail des actions ou une reconstruction complète. Un décorateur limité aux états initial et final ne peut pas retrouver tous les déplacements intermédiaires. |

Ces pistes ne constituent pas des tâches à implémenter par anticipation.
