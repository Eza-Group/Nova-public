<img src="../images/entetes/guide-paroles.png" alt="Les paroles en direct" width="100%">

# Les paroles en direct

![Gratuit](../images/badges/gratuit-c6d703776d.svg) [![LRCLIB](../images/badges/lrclib-74f65ae0c9.svg)](https://lrclib.net) ![/lyrics](../images/badges/lyrics-043aac5474.svg)

`/lyrics` affiche les paroles du titre en cours, et la carte **avance toute seule** avec la musique. De quoi improviser un karaoké.

<img src="../images/captures/paroles.png" alt="Les paroles qui suivent la chanson" width="760">

## Deux façons de les ouvrir

| Tu utilises | Qui les voit |
|---|---|
| `/lyrics` | Tout le salon. Un seul karaoké à la fois par serveur |
| Le bouton **Paroles** du panneau | Toi seulement |

Pour un autre titre que celui en cours : `/lyrics titre:`.

## Ce qui se passe pendant la chanson

```mermaid
flowchart LR
    A["Le titre<br/>démarre"] --> B{{"Paroles avec<br/>les heures ?"}}
    B -->|oui| C["Elles suivent<br/>la chanson"]
    B -->|"sans heures"| D["Le texte,<br/>page par page"]
    B -->|introuvables| E["Nova le dit, et<br/>attend le suivant"]
    classDef nova fill:#9b7bff,stroke:#35d7ee,color:#ffffff,stroke-width:3px
    classDef part fill:#15172a,stroke:#35d7ee,color:#ffffff
    classDef ok fill:#1f6f4a,stroke:#4ade80,color:#ffffff
    classDef stop fill:#5b2333,stroke:#ea7df5,color:#ffffff
    class B nova
    class A,D part
    class C ok
    class E stop
```

- **Tu mets en pause** : les paroles s'arrêtent aussi.
- **Le titre change** : la carte passe au suivant toute seule.
- **Nova redémarre** : les boutons marchent encore.

## Pourquoi c'est parfois décalé, ou absent ?

Les paroles viennent de [LRCLIB](https://lrclib.net), une base libre remplie par des passionnés. Elles sont calées sur **une** version de la chanson. Une version live, accélérée ou remixée ne tombera donc pas juste.

Un titre récent ou peu connu peut manquer. Tu peux l'ajouter toi-même sur LRCLIB : tout le monde en profitera.

---

<div align="center">

[← Les playlists](playlists.md) · [Tous les guides](README.md) · [La musique ne marche pas ? →](depannage-musique.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
