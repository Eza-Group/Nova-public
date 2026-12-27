<img src="../images/entetes/support-vocal.png" alt="Support vocal" width="100%">

# Support vocal

![Gratuit](../images/badges/gratuit-c6d703776d.svg) ![Pour les admins](../images/badges/pour-les-admins-b3c05bbe2e.svg) ![/voc-support](../images/badges/voc-support-c0cc145909.svg) [![Documentation](../images/badges/documentation-2b4fa86271.svg)](https://nova.ezagroup.fr/docs/support-vocal)

Une salle d'attente vocale. Le membre rejoint le salon, ton équipe est prévenue, et un clic suffit pour l'accueillir.

```mermaid
flowchart TB
    A(["Un membre rejoint<br/>la salle d'attente"]) --> B{{"Nova prévient<br/>l'équipe"}}
    B -->|Accepter| C(["Il est déplacé<br/>dans ton salon"])
    B -->|Refuser| D(["La demande<br/>est fermée"])
    classDef nova fill:#9b7bff,stroke:#35d7ee,color:#ffffff,stroke-width:3px
    classDef part fill:#15172a,stroke:#35d7ee,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#ea7df5,color:#ffffff
    class B nova
    class C ok
    class D stop
```

## L'installer

1. Crée un salon vocal, par exemple « Attente support ».
2. Tape `/voc-support config`, et choisis la salle d'attente, le salon où prévenir l'équipe et le rôle support.
3. Tape `/voc-support on`.

`/voc-support status` montre les réglages, et `/voc-support off` met en pause.

## Bon à savoir

- Pour accepter, il faut **déjà être dans un salon vocal** : c'est là que le membre te rejoint.
- Si le membre s'en va, la demande se met à jour toute seule.
- Nova a besoin de la permission **Déplacer des membres**.

> [!NOTE]
> Garde le salon des demandes caché aux membres, et choisis un rôle support : lui seul pourra accepter ou refuser.

---

<div align="center">

[← Tickets](tickets.md) · [Tous les guides](README.md) · [Accueil et messages →](accueil.md)

<sub><a href="https://nova.ezagroup.fr/docs/support-vocal">Documentation complète</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
