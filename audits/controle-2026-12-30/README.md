<img src="../../images/entetes/audits.png" alt="Les audits de Nova" width="100%">

# Contrôle de sécurité du 30 décembre 2026

**3 failles trouvées, corrigées et en ligne.** Aucune n'était grave. Ce contrôle porte sur ce qui a été ajouté à Nova depuis [l'audit du 23 décembre](../securite-2026-12/README.md).

| | |
|---|---|
| **Date** | 30 décembre 2026 |
| **Type** | Relecture interne, avec accès complet au code |
| **Mené par** | EZA Group, avec l'aide de Claude, une IA d'Anthropic |
| **Environnement** | Le code et une copie locale de Nova. Aucun serveur ni membre réel touché |
| **Vérification** | Les corrections ont leurs propres tests, qui rejoignent les plus de 2 000 tests automatiques de Nova |

Ce contrôle est **plus léger** que l'audit du 23 décembre : le code a été relu, mais les 3 271 essais d'attaque n'ont pas été refaits.

## Pourquoi maintenant

En une semaine, Nova a reçu beaucoup de nouveautés : recrutement, commandes personnalisées, modèles de serveur, absences, jeux, objets, lives, playlists. Une nouveauté peut apporter ses propres failles, même quand le reste est solide.

## Les 3 failles et leur correction

La colonne « Type » suit le [classement CWE](https://cwe.mitre.org/). Les niveaux de gravité sont ceux de [l'audit complet](../securite-2026-12/README.md#résultats).

| N° | Gravité | Faille | Type |
|---|---|---|---|
| 1 | Moyenne | L'assistant des tickets pouvait donner un rôle choisi quand il était sans danger, mais qui avait reçu des pouvoirs depuis<br><sub>Les pouvoirs du rôle sont vérifiés de nouveau juste avant de le donner</sub> | CWE-269 |
| 2 | Faible | D'anciens rôles automatiques avaient le même défaut<br><sub>Même contrôle. Aucun serveur n'utilisait encore cette partie</sub> | CWE-269 |
| 3 | Faible | Avec `/absence`, on pouvait déclarer et annuler sans fin, et remplir le salon des responsables<br><sub>Une limite par jour, et le rôle de l'équipe est vérifié à l'envoi</sub> | CWE-770 |

**Exploitation de la première faille :** aucune. D'après le journal des tickets, l'assistant n'avait encore jamais donné de rôle.

**Ce que ça nous apprend :** vérifier un rôle quand on le choisit ne suffit pas. Un rôle change avec le temps, donc il faut aussi le vérifier au moment de le donner.

## Ce qui a tenu

| Partie | Ce qui a été relu | Résultat |
|---|---|---|
| Modèles de serveur | Un modèle piégé, partagé par quelqu'un | Il ne peut pas créer un rôle administrateur |
| Commandes personnalisées | Rôles, coins, mentions, textes des membres, aide de l'IA | L'IA n'ajoute ni rôle ni coins, et @everyone demande la permission |
| Coins | Jeux, objets, duels, double clic | Aucun moyen trouvé d'en gagner sans fin |
| Recrutement et cartes d'identité | Qui peut lire et répondre | Réservé aux rôles choisis |
| Site | Formulaires et textes des membres sur les nouvelles pages | Jetons vérifiés, textes neutralisés |
| Mots de passe et clés | Le code ajouté depuis le 24 décembre, et tout l'historique de ce dépôt | Aucun trouvé |

## Limites

- **Une relecture n'est pas une attaque.** Elle peut laisser passer ce qu'un essai aurait montré.
- **Seules les nouveautés sensibles ont été relues**, pas tout Nova.
- **Dépendances :** certaines ont des failles connues qui ne peuvent pas encore être corrigées. Elles sont suivies.
- **Contrôle interne :** un regard extérieur pourrait trouver autre chose.

## Signaler une faille

La marche à suivre est dans [SECURITY.md](../../SECURITY.md). Merci de ne pas ouvrir de signalement public.

---

<div align="center">

[Tous les audits](../README.md) · [L'audit complet du 23 décembre](../securite-2026-12/README.md) · [La sécurité, vue de l'intérieur](../../coulisses/securite.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

<img src="../../images/pied.png" alt="Un service EZA Group, créé par Harven" width="100%">

</div>
