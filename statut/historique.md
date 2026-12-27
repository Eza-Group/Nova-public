<img src="../images/entetes/statut-historique.png" alt="L'historique et les pourcentages" width="100%">

# L'historique et les pourcentages

![Remis à zéro le 23 décembre 2026](../images/badges/remis-a-zero-le-23-decembre-2026-9a9ac67c64.svg) ![Rien n'est peint en vert](../images/badges/rien-n-est-peint-en-vert-765c056e9e.svg)

« 99,9 % de disponibilité », ça sonne bien. Voici ce que ça veut dire, et comment on le calcule.

## Ce que cache un pourcentage

| Disponibilité | Sur 30 jours, ça fait |
|---|---|
| **99 %** | 7 h 12 d'arrêt |
| **99,9 %** | 43 minutes |
| **99,99 %** | 4 minutes |
| **100 %** | Aucune coupure mesurée |

« Aucune coupure **mesurée** », et pas « aucune coupure » : un arrêt très court peut passer entre deux contrôles.

## Ce qui compte, et ce qui ne compte pas

| Situation | Compte comme une panne ? |
|---|---|
| Le service ne répond plus | Oui |
| Un incident majeur ou critique est ouvert | Oui, pour le service touché |
| Un incident mineur : des ratés, sans coupure | Non, mais le jour est orange |
| Une maintenance annoncée | Non |
| Un jour sans mesure | Il n'entre pas dans le calcul |

## La remise à zéro du 23 décembre 2026

Ce soir-là, l'historique des pages de statut est **reparti de zéro**, à 20 h. Nova venait d'être presque entièrement refaite et un troisième serveur de musique arrivait : l'ancien historique parlait d'une Nova qui n'existe plus.

Il y avait eu des pannes avant, et on ne le cache pas :

- **les barres commencent au 23 décembre**, elles ne montrent pas de faux jours verts avant ;
- **la date de la remise à zéro est écrite** sur les pages ;
- **la ligne Discord n'a pas bougé** : cet historique est celui de Discord ;
- **les grandes étapes restent racontées** dans [l'histoire de Nova](../projet/histoire.md), même les moins glorieuses.

## Jusqu'où remontent les barres

| Page | Au maximum |
|---|---|
| [Statut de Nova](https://nova.ezagroup.fr/status) | 30 jours |
| [Serveurs de musique](https://status-lavalink.ezagroup.org) | 90 jours, et les 48 derniers tests |

---

<div align="center">

[← Qui surveille Nova ?](surveillance.md) · [Tout le dossier](README.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
