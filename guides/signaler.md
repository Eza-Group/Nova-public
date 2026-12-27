<img src="../images/entetes/signaler.png" alt="Signaler, et faire appel" width="100%">

# Signaler, et faire appel

![Pour tout le monde](../images/badges/pour-tout-le-monde-015fe2862e.svg) ![/report](../images/badges/report-4171b1f3ef.svg) ![/sos](../images/badges/sos-5ee9df8eab.svg) [![Documentation](../images/badges/documentation-2b4fa86271.svg)](https://nova.ezagroup.fr/docs/signaler)

Le bon endroit, c'est une réponse plus rapide.

```mermaid
flowchart TB
    A{{"Quel est<br/>le problème ?"}}
    A -->|"Un membre du serveur"| B["/report"] --> C(["Les modérateurs<br/>de ce serveur"])
    A -->|"Un bug de Nova"| D["/report"] --> E(["L'équipe Nova"])
    A -->|"Urgent ou faille"| F["/sos"] --> G(["L'équipe Nova,<br/>en priorité"])
    classDef nova fill:#9b7bff,stroke:#35d7ee,color:#ffffff,stroke-width:3px
    classDef part fill:#15172a,stroke:#35d7ee,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#ea7df5,color:#ffffff
    class A nova
    class B,D,F part
    class C,E,G ok
```

| Tu veux… | Utilise |
|---|---|
| Signaler un membre ou un message | `/report`, ou clic droit sur le message → **Applications** |
| Signaler un bug | `/report` → **Un problème avec Nova** |
| Prévenir d'une urgence ou d'une faille | `/sos` |
| Signaler un abus de l'équipe Nova | `/sos` → **Abus d'un membre de l'équipe** |
| Poser une question à l'équipe | `/dmdev`, ou le [serveur support](https://discord.gg/rjuRmGbFrP) |
| Proposer une idée | `/suggestbot`, ou [la page Idées](https://nova.ezagroup.fr/idees) |

La personne signalée **ne sait pas** qui l'a signalée. Pour l'équipe Nova, tu reçois un numéro, puis une réponse en message privé.

> [!TIP]
> Donne la commande, l'heure et le message d'erreur exact. Une capture d'écran aide beaucoup.

## Tu as été sanctionné par Nova

En cas d'abus, l'IA peut être coupée pour un temps, ou l'accès à Nova suspendu. Tu reçois toujours la raison.

1. Clique sur **Faire appel**, dans le message de Nova.
2. Explique calmement ce qui s'est passé.
3. La réponse arrive en message privé.

Une demande à la fois, et une par 24 heures au plus. Une suspension est toujours décidée par une personne, jamais automatiquement.

Pour une faille de sécurité, lis d'abord [la marche à suivre](../SECURITY.md).

---

<div align="center">

[← Questions fréquentes](faq.md) · [Tous les guides](README.md) · [Reconnaître la vraie équipe →](arnaques.md)

<sub><a href="https://nova.ezagroup.fr/docs/signaler">Documentation complète</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
