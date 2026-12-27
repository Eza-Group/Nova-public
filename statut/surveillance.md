<img src="../images/entetes/statut-surveillance.png" alt="Qui surveille Nova ?" width="100%">

# Qui surveille Nova ?

[![Better Stack](../images/badges/better-stack-0665f3156c.svg)](https://betterstack.com) [![Render](../images/badges/render-1a8b02e740.svg)](https://render.com) [![Cloudflare](../images/badges/cloudflare-ea181259d3.svg)](https://www.cloudflare.com/fr-fr/) ![Toutes les 3 minutes](../images/badges/toutes-les-3-minutes-7ec41290e0.svg)

Un bot en panne ne peut pas dire qu'il est en panne. Il faut donc **deux regards** : un dedans, un dehors.

```mermaid
flowchart TB
    N{{"Nova"}} -->|"se surveille"| I["Ses fonctions,<br/>sa base, sa musique"]
    B["Better Stack<br/>de l'extérieur"] -->|"toutes les<br/>3 minutes"| N
    B --> L["Les trois serveurs<br/>de musique"]
    L -->|"se testent<br/>toutes les 10 min"| L
    I --> S(["La page<br/>de statut"])
    B --> S
    classDef nova fill:#9b7bff,stroke:#35d7ee,color:#ffffff,stroke-width:3px
    classDef part fill:#15172a,stroke:#35d7ee,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#ea7df5,color:#ffffff
    class N nova
    class I,B,L part
    class S ok
```

## De l'intérieur

Nova connaît des choses que personne d'autre ne voit :

- **les commandes** : combien de temps elles mettent à répondre ;
- **l'IA** : la part de réponses qui échouent ;
- **la musique** : un titre refusé, un salon qui ne reçoit plus de son ;
- **la base de données** : le temps d'une lecture.

Quand la musique ou l'IA tombe, elle ouvre un incident sans attendre un humain.

## De l'extérieur

[Better Stack](https://betterstack.com) est un service indépendant. Depuis plusieurs endroits du monde, il demande régulièrement à Nova : « tu es là ? »

| Ce qu'il contrôle | La question posée |
|---|---|
| **Nova** | Est-ce que le site et le bot répondent ? |
| **La base de données** | Est-ce que Nova arrive à la lire ? |
| **Discord** | Est-ce que Nova est bien connectée ? |
| **Chaque serveur de musique** | Est-il en ligne ? |
| **La musique complète** | Connexion, recherche et lecture : est-ce que tout va ? |

Si une réponse ne vient pas, l'équipe est prévenue, **même si Nova est complètement arrêtée**.

## Éviter les fausses alertes

Un redémarrage dure moins d'une minute. Pour les serveurs de musique, Better Stack attend donc quelques minutes avant de déclarer une panne. À l'inverse, un service qui revient doit rester stable un moment avant d'être de nouveau vert.

## Ce que la surveillance ne voit pas

- **Ton serveur à toi.** Une permission manquante chez toi n'apparaît sur aucune page de statut : regarde [le dépannage](../guides/depannage-musique.md) ou [les questions fréquentes](../guides/faq.md).
- **La qualité du son.** Un contrôle dit que ça joue, pas que c'est beau.
- **Une panne très courte**, entre deux contrôles.

---

<div align="center">

[← Pendant un incident](incidents.md) · [Tout le dossier](README.md) · [L'historique →](historique.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
