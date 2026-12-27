<img src="../images/entetes/beta-apres-le-test.png" alt="Après le test" width="100%">

# Après le test

![Rien ne sort tout seul](../images/badges/rien-ne-sort-tout-seul-f8115f395e.svg) ![Une personne décide](../images/badges/une-personne-decide-9e281933fe.svg) ![Google Gemini](../images/badges/google-gemini-fd23f7a044.svg) ![Un nouveau test si besoin](../images/badges/un-nouveau-test-si-besoin-b1d6431647.svg)

```mermaid
flowchart LR
    A(["Le test<br/>se termine"]) --> B["Nova rassemble<br/>les réponses"]
    B --> C{{"L'équipe<br/>décide"}}
    C -->|"C'est bon"| D(["Ça sort pour<br/>tout le monde"])
    C -->|"À corriger"| E["Correction, puis<br/>un nouveau test"]
    E --> B
    classDef nova fill:#f3f3f1,stroke:#17181c,color:#17181c,stroke-width:3px
    classDef part fill:#24262c,stroke:#8d9097,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#e08a8a,color:#ffffff
    class C nova
    class B,E part
    class D ok
```

## Le bilan

Nova compte les réponses et regroupe les bugs qui parlent du même problème, avec l'aide de Google Gemini. Si l'IA ne répond pas, chaque bug est simplement montré à part : aucun n'est perdu.

L'équipe voit combien de testeurs ont répondu, chaque problème avec le nombre de personnes touchées, et les idées.

## La décision

**L'IA ne décide de rien.** Elle range, et une personne de l'équipe choisit :

- **Sortir la nouveauté** pour tous les serveurs.
- **La corriger, puis refaire un test.** La nouvelle carte dit ce qui a changé.

## Et toi ?

La carte du test est mise à jour dans le salon des testeurs. Quand la nouveauté sort, Nova l'annonce là-bas en premier : c'est aussi ton travail.

---

<div align="center">

[← Ce qui est testé en premier](en-test.md) · [Tout le dossier](README.md) · [Le badge et ta place →](badge-et-place.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
