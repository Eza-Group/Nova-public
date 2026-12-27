<img src="../images/entetes/coulisses-voix.png" alt="La voix, de l'intérieur" width="100%">

# La voix, de l'intérieur

[![Groq](../images/badges/groq-3d59f7f778.svg)](https://groq.com) [![AssemblyAI](../images/badges/assemblyai-082944d846.svg)](https://www.assemblyai.com) [![Voix Microsoft](../images/badges/voix-microsoft-c79acb4db6.svg)](https://learn.microsoft.com/azure/ai-services/speech-service/) [![Google Traduction](../images/badges/google-traduction-3635e23770.svg)](https://translate.google.com) [![DAVE](../images/badges/dave-73303523d2.svg)](https://daveprotocol.com)

Parler à Nova dans un salon, c'est demander à cinq technologies de se relayer en quelques secondes. Pour l'utiliser : [le guide](../guides/ia-vocale.md).

```mermaid
flowchart TB
    A(["Tu parles"]) --> B["Déchiffrer<br/>le son"]
    B --> C["Attendre<br/>la fin de la phrase"]
    C --> D["Transformer<br/>en texte"]
    D --> E{{"Ça commence<br/>par son nom ?"}}
    E -->|non| F["Oublié<br/>tout de suite"]
    E -->|oui| G["L'IA prépare<br/>une réponse courte"]
    G --> H["Le texte<br/>devient une voix"]
    H --> I(["Nova parle"])
    classDef nova fill:#9b7bff,stroke:#35d7ee,color:#ffffff,stroke-width:3px
    classDef part fill:#15172a,stroke:#35d7ee,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#ea7df5,color:#ffffff
    class E nova
    class B,C,D,G,H part
    class I ok
    class F stop
```

## Étape par étape

| Étape | Qui s'en occupe | Si ça ne répond pas |
|---|---|---|
| **Déchiffrer** | DAVE, le chiffrement du vocal de Discord | |
| **Du son au texte** | Groq | AssemblyAI prend la suite |
| **Réfléchir** | La même IA qu'à l'écrit | Un second modèle |
| **Du texte à la voix** | Les voix de Microsoft | Google prend la suite |

## Savoir quand tu as fini

Le plus délicat n'est pas de comprendre les mots, c'est de savoir **quand répondre**. Trop tôt, elle te coupe. Trop tard, c'est lourd. Nova attend un court silence.

Si plusieurs personnes parlent, chacune est écoutée à part : les phrases ne se mélangent pas.

## Reconnaître son nom

Pour savoir qu'on lui parle, Nova doit transformer chaque phrase en texte. Mais :

- **ce qui ne s'adresse pas à elle est oublié aussitôt** ;
- **aucun son n'est enregistré** par Nova ;
- **elle annonce qu'elle écoute** en arrivant ;
- **elle repart toute seule** si le salon est vide, ou si personne ne lui parle pendant 20 minutes.

> [!TIP]
> Préviens les gens du salon avant de lancer l'IA vocale. C'est la moindre des politesses.

## Pourquoi pas la musique en même temps ?

Discord ne donne à un bot qu'**une seule connexion vocale par serveur**. Nova joue, ou elle écoute.

---

<div align="center">

[← L'IA, de l'intérieur](ia.md) · [Tout le dossier](README.md) · [Les données et les sauvegardes →](donnees.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
