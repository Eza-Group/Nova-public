<img src="../images/entetes/arnaques.png" alt="Reconnaître la vraie équipe" width="100%">

# Reconnaître la vraie équipe

![/verifier](../images/badges/verifier-56b8b82aa5.svg) ![/sos](../images/badges/sos-8f23a9b5e9.svg) ![Badge officiel](../images/badges/badge-officiel-108121da7d.svg) [![Documentation](../images/badges/documentation-2b4fa86271.svg)](https://nova.ezagroup.fr/docs/verifier-equipe)

Des arnaqueurs se font parfois passer pour l'équipe d'un bot. Avec Nova, tu n'as jamais besoin de croire quelqu'un sur parole.

## Vérifier quelqu'un

Tape `/verifier` et choisis la personne. Ou fais un clic droit sur elle → **Applications** → **Vérifier avec Nova**. La réponse n'est visible que par toi.

```mermaid
flowchart TB
    A{{"/verifier"}} --> B(["Oui, c'est<br/>l'équipe Nova"])
    A --> C["Pas dans<br/>l'équipe"]
    A --> D(["Attention,<br/>faux compte ?"])
    B --> E["Son grade et<br/>sa page"]
    D --> F["Ce qui cloche,<br/>et la signaler"]
    classDef nova fill:#9b7bff,stroke:#35d7ee,color:#ffffff,stroke-width:3px
    classDef part fill:#15172a,stroke:#35d7ee,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#ea7df5,color:#ffffff
    class A nova
    class B ok
    class D stop
    class C,E,F part
```

Ensuite, dis à Nova **ce que la personne te demande** : un code, de l'argent, un accès admin… Elle te donne la bonne réponse.

> [!WARNING]
> Un pseudo ou un rôle « Staff Nova » ne prouve rien : n'importe qui peut se les donner. Nova regarde l'identifiant Discord, qui ne se copie pas.

## Vérifier un lien

Dans la même carte, touche **Vérifier un lien** et colle l'adresse, ou tout le message. Nova la lit **sans l'ouvrir**, et te dit si elle est officielle. Elle vérifie aussi où mène une invitation Discord.

## Ce que l'équipe ne te demandera jamais

- Ton mot de passe, ton token Discord ou un code reçu par mail ou SMS.
- De l'argent ailleurs que sur le site officiel et dans les commandes de Nova.
- De cliquer sur un lien pour « récupérer du Nitro » ou « vérifier ton compte ».
- D'ajouter un bot inconnu ou de lancer un programme.

## Les seules adresses officielles

| | |
|---|---|
| **Site** | https://nova.ezagroup.fr |
| **Serveur support** | https://discord.gg/rjuRmGbFrP |
| **Ce dépôt** | https://github.com/Eza-Group/Nova-public |
| **Serveurs de musique** | https://status-lavalink.ezagroup.org ([page officielle](../marque/nova-lavalink.md)) |

## Si on te demande un accès admin

Une vraie demande arrive **par Nova**, en privé au propriétaire du serveur, avec la raison et la durée. Lui seul peut l'accepter, et il peut toujours refuser. Toute autre demande est suspecte.

## Tu as été piégé ?

Change ton mot de passe Discord, active la double authentification, puis préviens l'équipe avec `/sos`.

---

<div align="center">

[← Signaler, et faire appel](signaler.md) · [Tous les guides](README.md) · [Comment fonctionne Nova →](fonctionnement.md)

<sub><a href="https://nova.ezagroup.fr/docs/verifier-equipe">Documentation complète</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
