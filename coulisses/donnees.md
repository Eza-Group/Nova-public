<img src="../images/entetes/coulisses-donnees.png" alt="Les données et les sauvegardes" width="100%">

# Les données et les sauvegardes

[![PostgreSQL](../images/badges/postgresql-48f5df652b.svg)](https://www.postgresql.org) [![Neon](../images/badges/neon-41214bdf42.svg)](https://neon.tech) ![Jamais vendues](../images/badges/jamais-vendues-a692878d42.svg) [![Politique complète](../images/badges/politique-complete-e0f9f1dfd0.svg)](https://nova.ezagroup.fr/confidentialite)

Tes réglages, tes coins et tes playlists doivent survivre à un redémarrage, à une panne et à une erreur. Voici comment.

## Une base séparée

```mermaid
flowchart LR
    N{{"Nova"}} <-->|"lit et écrit"| B[("Base<br/>PostgreSQL")]
    B --> S["Une copie<br/>chaque nuit"]
    B --> R["Retour en arrière<br/>jusqu'à 7 jours"]
    classDef nova fill:#9b7bff,stroke:#35d7ee,color:#ffffff,stroke-width:3px
    classDef part fill:#15172a,stroke:#35d7ee,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#ea7df5,color:#ffffff
    class N nova
    class B part
    class S,R ok
```

La base n'est pas dans Nova : elle est hébergée à part. **Redémarrer Nova n'y touche pas.** Un changement est enregistré en entier, ou pas du tout : jamais à moitié.

## Les sauvegardes

| Protection | Contre quoi |
|---|---|
| **Copie complète chaque nuit**, gardée 14 jours | Une grosse perte |
| **Retour à n'importe quel moment** des 7 derniers jours | Une fausse manipulation |
| **Restauration essayée pour de vrai** | Une sauvegarde qui ne marcherait pas |

Une sauvegarde jamais testée n'en est pas une. Celle de Nova a été restaurée sur une copie en décembre 2026, et toutes les tables étaient là. [L'audit](../audits/securite-2026-12/README.md#sauvegardes)

## Combien de temps ?

| Donnée | Durée |
|---|---|
| **Conversation avec l'IA** | 7 jours |
| **Voix dans un salon** | Pas gardée par Nova |
| **Alertes de sécurité d'un serveur** | 30 jours |
| **Activité pour les coins** (des minutes, jamais le contenu) | 35 jours |
| **Coins, réglages, tickets d'un serveur** | Tant que Nova y est, puis 30 jours |
| **Playlists et favoris** | Tant que tu utilises Nova |
| **Achats** | 10 ans, c'est une obligation comptable |
| **Numéro de carte bancaire** | Jamais : il va directement chez Stripe |

La liste complète et officielle est dans la [politique de confidentialité](https://nova.ezagroup.fr/confidentialite). En cas de différence, c'est elle qui compte.

## Si tu retires Nova de ton serveur

Rien n'est effacé tout de suite. Tu as **30 jours** pour changer d'avis et tout retrouver. Ensuite, les données du serveur sont supprimées automatiquement.

## Reprendre la main

| Tu veux | Fais ça |
|---|---|
| **Effacer la mémoire de l'IA** | `/ia` |
| **Supprimer ton profil** | `/profil` |
| **Rester anonyme sur la page Musique** | Rien à faire, c'est le réglage de départ |
| **Une copie ou une suppression complète** | Un ticket sur le [serveur support](https://discord.gg/rjuRmGbFrP) |

---

<div align="center">

[← La voix, de l'intérieur](voix.md) · [Tout le dossier](README.md) · [Les cartes et les boutons →](panneaux.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
