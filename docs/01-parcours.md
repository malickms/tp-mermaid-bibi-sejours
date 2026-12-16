# Parcours de réservation

## Question traitée et périmètre

Quel chemin suit une demande de réservation, de la saisie des dates jusqu'à la confirmation ou à l'une des issues négatives ?

**Périmètre :** cette vue décrit uniquement le parcours interactif, avec un résultat de paiement immédiat. L'abandon par le client et l'expiration au bout de 15 minutes (R06, R07) ne sont **pas** représentés ici : ils sont traités dans le diagramme d'états ([03-etats.md](03-etats.md)).

## Diagramme

```mermaid
flowchart TD
    A["Le client choisit un logement et des dates"] --> B{"Départ strictement postérieur à l'arrivée ?"}
    B -->|Non| C["Message : corriger les dates<br/>(aucune réservation, aucun paiement)"]
    C --> A
    B -->|Oui| D{"creerSiDisponible :<br/>logement disponible sur ces dates ?"}
    D -->|Non| E["Demande refusée<br/>(aucune réservation, aucun paiement)"]
    D -->|Oui| F["Réservation EN_ATTENTE créée<br/>dates bloquées provisoirement"]
    F --> G["Une demande de paiement<br/>(tentative unique)"]
    G --> H{"Le paiement est-il passer ?"}
    H -->|Acceptée| I["Réservation CONFIRMEE"]
    I --> J["Affichage de la confirmation"]
    H -->|Refusée| K["Réservation REFUSEE<br/>dates libérées"]
    K --> L["Affichage du refus<br/>(un nouvel essai = une nouvelle réservation)"]
```

## Lecture et justification

La saisie est suivie d'un contrôle des dates ; en cas d'erreur, le client est renvoyé à la saisie et rien n'est créé (R01). Si les dates sont valides, la seule décision suivante est `creerSiDisponible` : le contrôle final de disponibilité et la création forment une seule opération, d'où un seul losange (R03). L'indisponibilité mène à une impasse sans paiement (R02).

Une réservation créée est seulement `EN_ATTENTE` : elle est distincte de `CONFIRMEE`. Le seul arc qui mène au nœud « Affichage de la confirmation » part de la branche « Acceptée » du paiement, et le paiement n'est demandé qu'après la création. Il est donc impossible d'atteindre la confirmation depuis un refus, depuis des dates invalides ou depuis une indisponibilité (R04). Le refus passe l'état à `REFUSEE` et libère les dates (R05).

**Règles couvertes :** R01, R02, R03, R04, R05 (et R09 en partie, une seule tentative de paiement par réservation). Non couvertes ici : R06, R07, R08 (états) et R10 (séquence).

## Vérification

- **Chemins relus (4 clients) :**
  1. Dates invalides : B(Non) → C → retour à A. Pas de réservation, pas de paiement.
  2. Dates indisponibles : B(Oui) → D(Non) → E. Pas de paiement.
  3. Paiement accepté : … → F → G → H(Acceptée) → I → J.
  4. Paiement refusé : … → H(Refusée) → K → L. Aucun chemin vers « confirmation ».
- Toutes les sorties de décision sont légendées (Oui/Non, Acceptée/Refusée).
- Rendu : voir [05-verification.md](05-verification.md) (section environnement) et le [README](../README.md).
