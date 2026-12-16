# Cycle de vie d'une réservation

## Objet suivi et périmètre

Le diagramme suit **une seule réservation**, de sa création à son état final. Il commence à la création d'une réservation `EN_ATTENTE`, pas à la saisie des dates. Il couvre aussi l'abandon et l'expiration, absents du flowchart.

Les six états (R03 à R08) : `EN_ATTENTE`, `CONFIRMEE`, `REFUSEE`, `ANNULEE`, `EXPIREE`, `TERMINEE`.

## Diagramme

```mermaid
stateDiagram-v2
    [*] --> EN_ATTENTE: création (creerSiDisponible)
    EN_ATTENTE --> CONFIRMEE: paiement accepté
    EN_ATTENTE --> REFUSEE: paiement refusé
    EN_ATTENTE --> ANNULEE: abandon du client
    EN_ATTENTE --> EXPIREE: 15 min sans issue
    CONFIRMEE --> TERMINEE: fin du séjour
    REFUSEE --> [*]
    ANNULEE --> [*]
    EXPIREE --> [*]
    TERMINEE --> [*]
```

Quatre issues terminales : `REFUSEE`, `ANNULEE`, `EXPIREE` (depuis `EN_ATTENTE`) et `TERMINEE` (après `CONFIRMEE`). `CONFIRMEE` n'est pas final. L'annulation d'une réservation confirmée est hors périmètre (R06).

## Blocage et libération des dates

| État | Dates du logement | Remarque |
| --- | --- | --- |
| `EN_ATTENTE` | Bloquées (provisoirement) | Dès la création (R03) |
| `CONFIRMEE` | Bloquées | Le séjour est acquis |
| `REFUSEE` | Libérées | Transition depuis `EN_ATTENTE` (R05) |
| `ANNULEE` | Libérées | Abandon (R06) |
| `EXPIREE` | Libérées | Après 15 min (R07) |
| `TERMINEE` | Sans objet : le séjour est passé | Le séjour est fini (R08) |

Un état final ne signifie pas que les données sont effacées : la réservation reste conservée (historique, vérification).

## Réponses aux questions

- **Pourquoi « Vérifier les dates » n'est-il pas un état de réservation ?** Parce qu'à ce moment aucune réservation n'existe encore : c'est une étape du parcours (flowchart), pas une situation durable d'un objet. Le cycle de vie commence à la création.
- **Une demande invalide peut-elle être une réservation `REFUSEE` ?** Non. `REFUSEE` désigne un refus de paiement sur une réservation qui a existé. Des dates invalides ou un logement indisponible ne créent aucune réservation (R01, R02), donc aucun état.
- **Et si le client veut réessayer après un refus ?** `REFUSEE` n'a pas de transition sortante : il faut une **nouvelle** réservation, qui repasse par le contrôle des dates et la disponibilité (R05).

## Vérification

Règles couvertes : R03 (état initial), R04, R05, R06, R07, R08. Relu : chaque flèche a un événement ; aucune transition ne sort d'un état terminal ; seule `EN_ATTENTE` mène à `CONFIRMEE`. Rendu : voir [05-verification.md](05-verification.md).
