# Modèle métier

## Question traitée et périmètre

Quels sont les objets métier de la réservation et comment sont-ils reliés ? Le modèle ne contient ni API, ni navigateur, ni base de données, et n'est pas un schéma relationnel.

## Diagramme

```mermaid
classDiagram
    class Client {
        +String identifiant
        +String nom
        +String email
    }
    class Logement {
        +String identifiant
        +String nom
        +String commune
    }
    class Reservation {
        +String identifiant
        +Date dateArrivee
        +Date dateDepart
        +String statut
        +int montantCentimes
        +confirmer()
        +refuser()
        +annuler()
        +expirer()
        +terminer()
    }
    class Paiement {
        +String identifiant
        +int montantCentimes
        +String resultat
    }
    Client "1" --> "0..*" Reservation : effectue
    Logement "1" --> "0..*" Reservation : fait l'objet de
    Reservation "1" --> "0..1" Paiement : est réglée par
```

## Lecture des multiplicités

- Un client effectue 0 à plusieurs réservations ; une réservation est effectuée par exactement 1 client.
- Un logement fait l'objet de 0 à plusieurs réservations ; une réservation concerne exactement 1 logement.
- Une réservation est réglée par 0 ou 1 paiement ; un paiement appartient à exactement 1 réservation.

(R09.) Sur chaque flèche, le chiffre placé près d'une classe donne le nombre d'instances de cette classe : `Client "1" --> "0..*" Reservation` se lit « 1 client pour 0 à plusieurs réservations ». Le « 1 » près de `Reservation` dans la dernière relation traduit qu'un paiement appartient à exactement une réservation. Le statut est un texte parmi `EN_ATTENTE`, `CONFIRMEE`, `REFUSEE`, `ANNULEE`, `EXPIREE`, `TERMINEE` ; le résultat est `ACCEPTE` ou `REFUSE`.

## Préconditions des méthodes

Une méthode présente n'est pas toujours autorisée : le statut courant la conditionne.

| Méthode | Précondition | Statut après | Règle |
| --- | --- | --- | --- |
| `confirmer()` | Statut `EN_ATTENTE` et réponse de paiement acceptée | `CONFIRMEE` | R04 |
| `refuser()` | Statut `EN_ATTENTE` et réponse de paiement refusée ; libère les dates | `REFUSEE` | R05 |
| `annuler()` | Statut `EN_ATTENTE` (client qui abandonne) ; libère les dates | `ANNULEE` | R06 |
| `expirer()` | Statut `EN_ATTENTE` sans issue depuis 15 minutes ; libère les dates | `EXPIREE` | R07 |
| `terminer()` | Statut `CONFIRMEE` et séjour terminé | `TERMINEE` | R08 |

Dans tout autre statut, l'appel est refusé et le statut ne change pas.

## Justifications et limites

- **Statut de réservation et résultat de paiement :** ce sont deux informations distinctes. Le résultat décrit ce que le prestataire a répondu (accepté ou refusé), alors que le statut décrit la situation de la réservation, qui dépend aussi de l'abandon, de l'expiration et de la fin du séjour. Un résultat accepté ne suffit pas : la réservation doit encore être `EN_ATTENTE` pour devenir `CONFIRMEE`.
- **Association et composition :** une association indique seulement qu'il existe un lien. La composition ajoute une dépendance de vie : si le tout disparaît, la partie aussi. Une réservation ne disparaît pas avec son client ou son logement dans ce modèle (les données sont conservées) : ce sont de simples associations. Un paiement dépend davantage de sa réservation, mais le contrat ne dit rien sur sa suppression, donc on ne l'affirme pas.
- **Limites :** montants en centimes (euro) ; calcul tarifaire et compte utilisateur hors périmètre ; ce modèle n'impose pas le blocage des dates, géré par l'opération `creerSiDisponible` (voir [02-sequence.md](02-sequence.md)).
