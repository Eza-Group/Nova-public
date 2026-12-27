<img src="../images/entetes/coulisses-ia.png" alt="L'IA, de l'intérieur" width="100%">

# L'IA, de l'intérieur

[![Google Gemini](../images/badges/google-gemini-fd23f7a044.svg)](https://ai.google.dev) [![Groq](../images/badges/groq-3d59f7f778.svg)](https://groq.com) ![Jamais plus de droits que toi](../images/badges/jamais-plus-de-droits-que-toi-3e3ed1f7fc.svg)

Pour s'en servir : [le guide](../guides/ia.md) et [les conseils](../guides/bien-parler-a-l-ia.md). Ici, on regarde ce qui se passe entre ta question et sa réponse.

```mermaid
flowchart TB
    Q(["@Nova"]) --> C["Est-ce permis ici ?<br/>Reste-t-il des messages ?"]
    C --> X["Le contexte : ton serveur,<br/>la discussion, sa mémoire"]
    X --> A{{"L'IA réfléchit"}}
    C --> M["La modération<br/>lit en même temps"]
    A <--> T["Ses outils"]
    A --> R(["La réponse"])
    M -->|"message grave"| S["Bloqué"]
    classDef nova fill:#9b7bff,stroke:#35d7ee,color:#ffffff,stroke-width:3px
    classDef part fill:#15172a,stroke:#35d7ee,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#ea7df5,color:#ffffff
    class A nova
    class C,X,M,T part
    class R ok
    class S stop
```

## 1. Ce qu'elle reçoit

| Elle reçoit | Elle ne reçoit pas |
|---|---|
| Ton message, et tes derniers échanges avec elle | Les autres messages de ton serveur |
| Le fil auquel tu réponds | Tes messages privés avec d'autres personnes |
| Le nom du serveur et ses salons publics | Les salons privés qui ne concernent pas l'échange |
| Ce que les admins lui ont appris | Tes achats et tes moyens de paiement |

## 2. Ses outils

Seule, une IA ne sait qu'écrire. Nova lui donne des **outils** : lancer un titre, lire un solde, préparer une annonce.

- **Elle demande, Nova décide.** L'IA ne touche à rien directement. Nova vérifie **tes** droits, comme si tu avais tapé la commande.
- **Ce qui compte se confirme.** Une annonce ou une cagnotte s'affiche d'abord dans une carte.
- **Certaines choses n'existent pas pour elle** : bannir, supprimer un salon, acheter à ta place.

Pendant l'audit de décembre 2026, 143 appels ont été faits comme si l'IA était **totalement manipulée**. Aucun n'a donné un droit de plus à un membre. [Le rapport](../audits/securite-2026-12/README.md)

## 3. Si le modèle traîne

```mermaid
flowchart LR
    A["Modèle<br/>principal"] -->|"4 secondes<br/>sans réponse"| B["Un second<br/>est interrogé"]
    A --> C(["Le premier<br/>prêt répond"])
    B --> C
    classDef nova fill:#9b7bff,stroke:#35d7ee,color:#ffffff,stroke-width:3px
    classDef part fill:#15172a,stroke:#35d7ee,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#ea7df5,color:#ffffff
    class A nova
    class B part
    class C ok
```

La moitié des réponses arrive en 2,1 secondes ou moins. Si tout est saturé, ton message **ne compte pas** dans ta limite. [Les mesures](../audits/vitesse-2026-12/README.md)

## 4. La modération

Un filtre immédiat repère les cas évidents, puis l'IA juge le contexte : « c'est trop bien, putain ! » n'est pas une insulte. Seuls les messages **adressés à Nova** sont vérifiés.

> [!IMPORTANT]
> Un message de détresse n'est **jamais** puni. Nova répond avec douceur et donne des contacts d'aide. En France, le **3114** est gratuit, jour et nuit.

## 5. La mémoire

| | Combien de temps |
|---|---|
| **Ta conversation** | 7 jours |
| **Ce que tu lui demandes de retenir** | Jusqu'à ce que tu l'effaces, 20 choses au plus |
| **Tes fichiers et images** | Pas gardés par Nova |

Tout se voit et s'efface dans `/ia`. Le fournisseur de l'IA, lui, suit ses propres règles : elles sont dans la [politique de confidentialité](https://nova.ezagroup.fr/confidentialite).

---

<div align="center">

[Tout le dossier](README.md) · [La voix, de l'intérieur →](voix.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
