# Vérifications, cohérence et revue

## Questions de découverte

Exemple recopié puis modifié (libellé changé, étape ajoutée sur la branche Oui, essai en `LR` puis retour à `TD`, plus lisible ici) :

```mermaid
flowchart TD
    A["Lire la demande"] --> B{"Demande complète ?"}
    B -->|Oui| E["Vérifier les pièces jointes"]
    E --> C["Examiner la demande"]
    B -->|Non| D["Demander des précisions"]
```

En `LR`, le diagramme se lit de gauche à droite : avec des libellés longs il devient très large. `TD` reste plus lisible pour un parcours à décisions.

1. **Identifiant et libellé :** `A` est l'identifiant, stable, utilisé dans les flèches et jamais affiché ; `Lire la demande` est le texte affiché. On peut changer le texte sans toucher aux liens.
2. **Source et capture :** la source texte est versionnable, comparable avec `git diff`, relisible en revue et modifiable. Une capture n'est ni éditable ni comparable ligne à ligne, et devient fausse dès que le modèle évolue.
3. **Erreur syntaxique et erreur métier :** une faute de syntaxe empêche le rendu, par exemple une accolade fermante oubliée. Une faute métier se rend sans problème mais contredit les règles, par exemple une transition « paiement refusé » vers `CONFIRMEE`. Le moteur ne détecte que la première.

## Diagnostics et corrections

### A. Erreur de syntaxe

Code initial :

```text
flowchart TD
    A["Saisir les dates"] --> B{"Dates valides ?"
    B -->|Oui| C["Continuer"]
```

**Diagnostic :** la décision `B{"Dates valides ?"` ouvre l'accolade mais ne la ferme pas ; il manque `}` après le guillemet fermant.

Version corrigée :

```mermaid
flowchart TD
    A["Saisir les dates"] --> B{"Dates valides ?"}
    B -->|Oui| C["Continuer"]
```

**Justification :** seul le délimiteur est ajouté. On n'ajoute pas de branche « Non » : c'est une décision métier, pas une réparation de syntaxe (le diagramme reste d'ailleurs un fragment, pas le parcours complet).

### B. Erreur métier malgré un rendu possible

Code initial :

```mermaid
stateDiagram-v2
    [*] --> EN_ATTENTE
    EN_ATTENTE --> CONFIRMEE: paiement refuse
    CONFIRMEE --> TERMINEE: fin du sejour
    TERMINEE --> [*]
```

**Diagnostic :** il se rend, mais un paiement refusé mène à `CONFIRMEE`. Or, d'après R04 et R05, seule une réponse **acceptée** confirme ; un refus donne `REFUSEE` et libère les dates.

Fragment corrigé (il ne couvre pas tout le cycle de vie) :

```mermaid
stateDiagram-v2
    [*] --> EN_ATTENTE
    EN_ATTENTE --> CONFIRMEE: paiement accepte
    EN_ATTENTE --> REFUSEE: paiement refuse
    CONFIRMEE --> TERMINEE: fin du sejour
    REFUSEE --> [*]
    TERMINEE --> [*]
```

**Justification :** l'événement est corrigé sur `CONFIRMEE` et la branche de refus est ajoutée. L'abandon (`ANNULEE`) et l'expiration (`EXPIREE`) sont volontairement absents : voir le diagramme complet dans [03-etats.md](03-etats.md).

### C. Multiplicité incorrecte

Code initial :

```mermaid
classDiagram
    Client "0..*" --> "1" Reservation : effectue
```

**Diagnostic :** lecture de gauche à droite : « une réservation est liée à 0 à plusieurs clients » et « un client effectue exactement 1 réservation ». C'est l'inverse de R09 : un client peut avoir zéro à plusieurs réservations, et une réservation a exactement un client.

Version corrigée :

```mermaid
classDiagram
    Client "1" --> "0..*" Reservation : effectue
```

**Justification :** « 1 client effectue 0 à plusieurs réservations », et en sens inverse « chaque réservation est effectuée par exactement 1 client ». Voir [04-classes.md](04-classes.md).

## Scénarios de vérification

**Ces scénarios préparent des tests. Ce ne sont pas des résultats de tests : aucun site web n'a été exécuté.**

| ID | Règle | Précondition et entrée ou événement | Résultat observable attendu | Diagramme |
| --- | --- | --- | --- | --- |
| T01 | R01 | Arrivée le 10/03/2027, départ le 10/03/2027 (dates invalides) | Message demandant de corriger les dates ; aucune réservation ni paiement créés | Parcours, Séquence |
| T02 | R02 | Logement déjà réservé du 10 au 15/03/2027 ; nouvelle demande sur les mêmes dates | Demande refusée ; aucune réservation, aucun paiement ; dates inchangées | Parcours, Séquence |
| T03 | R03 | Dates valides, logement libre | Réservation `EN_ATTENTE` créée et dates bloquées ; paiement demandé seulement ensuite | Séquence, États |
| T04 | R04 | Réservation `EN_ATTENTE`, réponse de paiement acceptée | Statut `CONFIRMEE`, confirmation affichée | Parcours, États |
| T05 | R05 | Réservation `EN_ATTENTE`, réponse de paiement refusée | Statut `REFUSEE`, dates libérées ; un nouvel essai exige une nouvelle réservation | Parcours, États |
| T06 | R06 | Réservation `EN_ATTENTE`, le client abandonne | Statut `ANNULEE`, dates libérées | États, Classes |
| T07 | R07 | Réservation `EN_ATTENTE` sans issue depuis 15 min (délai simulé) | Statut `EXPIREE`, dates libérées | États, Classes |
| T08 | R08 | Réservation `CONFIRMEE`, fin du séjour | Statut `TERMINEE` | États |
| T09 | R04, R08 | Réservation `REFUSEE` (ou `ANNULEE`, `EXPIREE`, `TERMINEE`) ; on tente `confirmer()` | Transition refusée ; le statut reste inchangé | États, Classes |
| T10 | R06 | Réservation `CONFIRMEE` ; le client demande l'annulation | Hors périmètre : aucune transition `CONFIRMEE` vers `ANNULEE` n'existe | États |
| T11 | R09 | Client sans réservation ; réservation sans paiement | Cas autorisés (0 réservation, 0 paiement) ; une réservation ne peut avoir deux paiements | Classes |
| T12 | R10 | Parcours complet de réservation | Le navigateur ne contacte que l'API ; le stockage et le prestataire ne sont appelés que par l'API | Séquence |

## Traçabilité

| Règle | Emplacement et couverture | Scénario |
| --- | --- | --- |
| R01 | Parcours (décision sur les dates, retour à la saisie) ; Séquence (alt dates invalides). Couverture complète | T01 |
| R02 | Parcours (D, Non) ; Séquence (alt indisponible). Couverture complète | T02 |
| R03 | Parcours (création `EN_ATTENTE`) ; Séquence (`creerSiDisponible`) ; États (`[*]` vers `EN_ATTENTE`). L'atomicité est supposée, non prouvée | T03 |
| R04 | Parcours, Séquence, États (acceptation vers `CONFIRMEE`) ; Classes (`confirmer()`). La condition « encore `EN_ATTENTE` » est dans les préconditions | T04, T09 |
| R05 | Parcours (libération) ; Séquence ; États (`REFUSEE`) ; Classes (`refuser()`). Le nouvel essai est expliqué en prose | T05 |
| R06 | États (abandon) ; Classes (`annuler()`). Absent du parcours (limite indiquée) | T06, T10 |
| R07 | États (15 min) ; Classes (`expirer()`). Délai simulé, aucun minuteur | T07 |
| R08 | États (`CONFIRMEE` vers `TERMINEE`, quatre états finals) ; Classes (`terminer()`) | T08, T09 |
| R09 | Classes (3 associations et multiplicités). Partiel : « une seule tentative » est surtout lisible dans `0..1` | T11 |
| R10 | Séquence (cinq participants, aucun lien Navigateur vers Stockage ou Paiement). Les autres vues n'en parlent pas | T12 |

## Revue

**Relecteur :** auto-revue (aucun binôme disponible au moment de la rédaction). À remplacer par le nom du relecteur si un échange a lieu.

| Élément | Contenu |
| --- | --- |
| Emplacement | `docs/02-sequence.md`, messages `A->>S: enregistrer CONFIRMEE` et `enregistrer REFUSEE` |
| Observation | Le message laisse croire que l'API écrit le nouvel état sans condition, alors que R04 et R05 parlent d'une réservation « encore `EN_ATTENTE` » |
| Raison | Sans cette condition, une réservation déjà `EXPIREE` ou `ANNULEE` pourrait être confirmée |
| Proposition | Ajouter « (si encore EN_ATTENTE) » dans les libellés |
| Décision | Retenue : c'est cohérent avec le contrat et ne change pas la structure du diagramme |
| Nouvelle vérification | Rendu relu, la séquence et le tableau de préconditions de [04-classes.md](04-classes.md) disent la même chose |

## Environnement de rendu

Les diagrammes ont été validés avec Mermaid CLI 11.16.0 (rendu SVG sans erreur). Le rendu sur la plateforme cible (GitHub ou GitLab) et dans l'aperçu VS Code **reste à vérifier par l'étudiant** ; la date de vérification est à noter dans le [README](../README.md).

## Aides utilisées

- Documentation Mermaid officielle (flowchart, séquence, états, classes) et sujet du TP.
- Cette documentation a été rédigée avec l'aide d'une IA (Claude). Si l'enseignant autorise l'IA : l'étudiant doit relire chaque diagramme, le comprendre et pouvoir l'expliquer ; les validations faites sont le rendu par Mermaid CLI et la relecture des quatre chemins clients et des règles R01 à R10. À adapter selon ce que l'étudiant a réellement fait.
