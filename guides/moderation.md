<img src="../images/entetes/moderation.png" alt="Modération" width="100%">

# Modération

![Gratuit](../images/badges/gratuit-c6d703776d.svg) ![Pour les admins](../images/badges/pour-les-admins-b3c05bbe2e.svg) ![Historique complet](../images/badges/historique-complet-3417280f81.svg) [![Documentation](../images/badges/documentation-2b4fa86271.svg)](https://nova.ezagroup.fr/docs/moderation)

Des sanctions claires, un message au membre, et un historique que toute ton équipe peut relire.

## Sanctionner

| Commande | Ce qu'elle fait |
|---|---|
| `/warn` | Avertit un membre |
| `/mute` · `/unmute` | L'empêche d'écrire et de parler pour un temps, ou lève l'exclusion |
| `/kick` | L'expulse |
| `/ban` · `/unban` | Le bannit, ou le débannit |

Le membre reçoit la raison en message privé, si ses messages sont ouverts. Nova respecte la hiérarchie : personne ne peut sanctionner quelqu'un de plus haut placé.

## Garder l'historique

`/sanctions` montre le passé d'un membre. Nova note **toutes** les sanctions qu'elle voit, d'où qu'elles viennent :

```mermaid
flowchart LR
    A(["Commande Nova"]) --> H{{"Historique"}}
    B(["Clic droit<br/>sur Discord"]) --> H
    C(["Autre bot"]) --> H
    D(["Protection<br/>automatique"]) --> H
    H --> E(["/sanctions"])
    classDef nova fill:#9b7bff,stroke:#35d7ee,color:#ffffff,stroke-width:3px
    classDef part fill:#15172a,stroke:#35d7ee,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#ea7df5,color:#ffffff
    class H nova
    class E ok
```

Chaque ligne garde le type, le modérateur, la raison et la durée. Il faut à Nova la permission **Voir les logs du serveur**.

## Reprendre le contrôle d'un salon

| Commande | Ce qu'elle fait |
|---|---|
| `/lock` · `/unlock` | Ferme ou rouvre le salon |
| `/slowmode` | Impose un délai entre deux messages, jusqu'à 6 heures |
| `/clear` | Supprime jusqu'à 100 messages récents (moins de 14 jours) |

> [!TIP]
> Commence petit : un avertissement, puis une exclusion temporaire. Et écris toujours une raison, elle servira au prochain modérateur.

Pour arrêter le spam et les raids sans rien faire : [la sécurité](securite.md).

---

<div align="center">

[← Sécurité](securite.md) · [Tous les guides](README.md) · [Rôles →](roles.md)

<sub><a href="https://nova.ezagroup.fr/docs/moderation">Documentation complète</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
