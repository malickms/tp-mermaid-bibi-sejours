# Échanges entre composants

## Question traitée et périmètre

Qui fait quoi, et dans quel ordre, entre le client, le navigateur, l'API, le stockage et le prestataire de paiement ? Le diagramme suppose une réponse de paiement **immédiate**, sans panne ni réponse tardive.

## Diagramme

```mermaid
sequenceDiagram
    participant C as Client
    participant N as Navigateur
    participant A as API
    participant S as Stockage
    participant P as Paiement

    C->>N: saisit logement et dates
    N->>A: demande de réservation (logement, dates)
    A->>A: contrôle départ > arrivée
    alt dates invalides
        A-->>N: erreur : corriger les dates
        N-->>C: affiche le message de correction
    else dates valides
        A->>S: creerSiDisponible(logement, dates)
        alt logement indisponible
            S-->>A: indisponible
            A-->>N: demande refusée
            N-->>C: affiche l'indisponibilité
        else logement disponible
            S-->>A: réservation EN_ATTENTE créée, dates bloquées
            A->>P: demande de paiement (montant en centimes)
            alt paiement accepté
                P-->>A: accepté
                A->>S: enregistrer CONFIRMEE (si encore EN_ATTENTE)
                S-->>A: état persisté
                A-->>N: confirmation
                N-->>C: affiche la confirmation
            else paiement refusé
                P-->>A: refusé
                A->>S: enregistrer REFUSEE (si encore EN_ATTENTE) et libérer les dates
                S-->>A: état persisté, dates libérées
                A-->>N: refus
                N-->>C: affiche le refus
            end
        end
    end
```

## Responsabilités et justification

- **Client** : exprime le besoin et lit le résultat. Il ne parle qu'au navigateur.
- **Navigateur** : interface, transmet les saisies à l'API et affiche les réponses. Il n'a aucun accès direct au stockage ni au prestataire (R10).
- **API** : orchestre. Elle contrôle les dates, appelle le stockage, ne demande le paiement qu'après la création de la réservation, puis fait persister l'état avant de répondre.
- **Stockage** : service de persistance abstrait qui conserve les données et exécute `creerSiDisponible` de façon atomique (contrôle final + création + blocage). Aucune requête SQL n'est modélisée ; une vraie API devra garantir cette atomicité par son implémentation.
- **Paiement** : accepte ou refuse, rien d'autre. Il ne connaît pas l'état de la réservation.

**Différence avec le flowchart :** le flowchart montre *le parcours et les décisions* du point de vue du client, sans dire qui agit. La séquence montre *les responsabilités et l'ordre des messages* entre composants. Elle précise en plus la persistance avant la réponse, et le fait que seul l'API parle au prestataire.

Sur les branches « dates invalides » et « indisponible », rien n'a été créé : il n'y a donc aucun état à persister, et le prestataire n'est jamais sollicité. Les mentions « si encore EN_ATTENTE » traduisent R04/R05 ; dans le tronc commun les événements sont traités un par un, la concurrence est hors périmètre.

## Vérification

- Cinq participants exactement ; chaque `alt` est fermé par `end` (trois `alt`, trois `end`).
- Aucune flèche Navigateur → Stockage ni Navigateur → Paiement.
- Aucun message vers Paiement sur les branches invalide / indisponible.
- Règles couvertes : R01, R02, R03, R04, R05, R09 (en partie), R10. Rendu : voir [05-verification.md](05-verification.md).
