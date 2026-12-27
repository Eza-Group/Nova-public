<img src="../images/entetes/securite-bots.png" alt="Quand un bot est piraté" width="100%">

# Quand un bot est piraté

![Anti-destruction](../images/badges/anti-destruction-c8c880e23e.svg) ![Nova prévient et met en pause](../images/badges/nova-previent-et-met-en-pause-34a472ee39.svg) ![Même les bots de confiance](../images/badges/meme-les-bots-de-confiance-eff3122aee.svg) ![Une personne décide](../images/badges/une-personne-decide-e936515189.svg) ![Journal d’audit en direct](../images/badges/journal-daudit-en-direct-24905a69f9.svg) ![/securite](../images/badges/securite-ec6508c472.svg) ![Discord](../images/badges/discord-87b4b77871.svg)

Un bot a souvent plus de droits qu'un modérateur, et il ne dort jamais. Si son créateur se fait pirater, il peut vider un serveur en quelques instants.

## Un bot qui bannit en masse

```mermaid
flowchart LR
    A(["Un bot bannit<br/>beaucoup de monde"]) --> B{{"Combien,<br/>et en combien<br/>de temps ?"}}
    B -->|"Trop, trop vite"| C["Alerte à l'équipe<br/>du serveur"]
    B -->|"Un ménage normal"| O(["Rien"])
    C --> E["Bot exclu<br/>une heure"]
    E --> D(["Une personne<br/>décide"])
    classDef nova fill:#f3f3f1,stroke:#17181c,color:#17181c,stroke-width:3px
    classDef part fill:#24262c,stroke:#8d9097,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#e08a8a,color:#ffffff
    class B nova
    class C,E part
    class D,O ok
```

L'alerte dit quel bot agit, combien de personnes il a bannies, en combien de temps, et la raison qu'il a donnée. Des boutons permettent de lever l'exclusion, de l'expulser ou de le bannir. Tout reste écrit dans l'historique.

<img src="../images/captures/alerte-bot.png" alt="Deux alertes de Nova : un bot inconnu, en rouge, et un bot de confiance, en orange" width="760">

<sub>Un exemple : le bot et les chiffres sont inventés.</sub>

## Pourquoi seulement une heure

Bannir est le travail normal de beaucoup de bots. Nova ne peut pas deviner si c'est voulu. Elle met le bot en pause, prévient, et une personne décide. Si c'était une erreur, un bouton lève l'exclusion tout de suite.

- **Pendant un raid**, Nova prévient sans exclure : ce bot défend peut-être le serveur.
- **Un bot administrateur** ne peut pas être exclu, Discord l'interdit. Nova prévient, et une option permet de l'expulser.
- **On peut couper l'exclusion** dans les options, et garder seulement l'alerte.

## De confiance ne veut pas dire invisible

| Ce que fait le bot | Pas de confiance | De confiance |
|---|---|---|
| **Il supprime des salons en série** | Nova l'arrête et prévient | Nova le laisse travailler |
| **Il bannit en masse** | Nova prévient et l'exclut une heure | Nova prévient seulement |

- **Un administrateur choisit chaque bot.** Nova n'a pas de liste automatique, et ne décide jamais seule qu'un bot est fiable.
- **Un rôle ne suffit pas.** Un bot qui reçoit un rôle de confiance ne devient pas un bot de confiance.
- **L'équipe est prévenue** quand un bot est ajouté à la liste.

## Ce qu'il faut pour que ça marche

- L'**Anti-destruction** activée dans `/securite`.
- La permission **Voir les logs du serveur** pour Nova. Sans elle, elle ne sait pas qui a banni.
- Pour l'exclusion : la permission **Exclure temporairement des membres**, et le rôle de Nova au-dessus de celui du bot.
- Un **salon d'alertes** que ton équipe lit vraiment.

> [!NOTE]
> Quand un modérateur bannit avec la commande d'un bot, Discord indique le bot. La raison affichée dans l'alerte aide souvent à retrouver la personne.

Le seuil se règle dans `/securite`. Celui de départ n'est pas écrit ici : ça aiderait surtout ceux qui attaquent.

## Si ça t'arrive

1. Expulse le bot depuis l'alerte, avant la fin de l'heure.
2. Lève les bannissements : `/unban`, ou la liste des bannis dans les paramètres de Discord.
3. Regarde dans [les logs](../guides/logs.md) qui a ajouté ce bot, et quand.
4. Préviens son créateur, et attends sa réponse avant de le réinviter.

## Avant d'ajouter un bot

- Regarde s'il a le badge **Application vérifiée** de Discord, un site et un serveur d'aide.
- Ne lui donne pas **Administrateur** par habitude. Un bot de musique n'a pas besoin de bannir.
- Enlève les bots que tu n'utilises plus.

[Essayer avec un faux bot, sur le site](https://nova.ezagroup.fr/nouveautes/Bots25Dec)

---

<div align="center">

[← Quand un admin est piraté](compte-pirate.md) · [Tout le dossier](README.md) · [Les messages dangereux →](messages.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
