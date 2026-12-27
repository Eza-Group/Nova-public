<img src="../images/entetes/technologies.png" alt="Les technologies" width="100%">

# Les technologies

Ce que chaque partie de Nova utilise, et **pourquoi**. 31 outils et services, rangés par système. Clique sur un logo pour ouvrir son site.

[Le bot](#le-bot) · [La musique](#la-musique) · [L'intelligence artificielle](#lintelligence-artificielle) · [Les données](#les-données) · [Le site](#le-site) · [Les paiements et les votes](#les-paiements-et-les-votes) · [La mise en ligne et la surveillance](#la-mise-en-ligne-et-la-surveillance)

## Le bot

Le cœur : il reçoit les commandes, répond et retient les réglages.

| Outil | À quoi il sert | Pourquoi lui |
|---|---|---|
| [![Python](../images/badges/python-b55fee837b.svg)](https://www.python.org) | Écrire tout Nova | Simple à lire, et très riche pour Discord comme pour l'IA |
| [![discord.py](../images/badges/discord-py-ff16ad47b4.svg)](https://discordpy.readthedocs.io) | Parler avec Discord | La bibliothèque la plus connue pour faire un bot en Python, et elle gère aussi le vocal |
| [![aiohttp](../images/badges/aiohttp-d04b15404f.svg)](https://docs.aiohttp.org) | Faire tourner le site et appeler les autres services | Il traite plein de demandes en même temps, dans le même programme que le bot |
| [![Pillow](../images/badges/pillow-37db662ba0.svg)](https://python-pillow.org) | Dessiner les images | Cartes de bienvenue et grilles d'avatars, fabriquées à la demande |

## La musique

[![Nova Lavalink](../images/badges/nova-lavalink-0913042a59.svg)](https://status-lavalink.ezagroup.org)

Le son est préparé en dehors de Nova, pour qu'il reste fluide.

| Outil | À quoi il sert | Pourquoi lui |
|---|---|---|
| [![Lavalink](../images/badges/lavalink-9b5b832176.svg)](https://lavalink.dev) | Préparer et envoyer le son | Fait seulement pour ça. Nova en a trois, qui se remplacent |
| [![Wavelink](../images/badges/wavelink-c26f84c680.svg)](https://wavelink.dev) | Relier Nova à Lavalink | Il gère les lecteurs, les files et les filtres audio |
| [![DAVE](../images/badges/dave-73303523d2.svg)](https://daveprotocol.com) | Chiffrer le vocal | Le chiffrement de bout en bout de Discord, que Nova sait utiliser |
| [![Spotify](../images/badges/spotify-64accd228c.svg)](https://developer.spotify.com) | Lire le titre et l'artiste d'un lien | Spotify ne laisse pas les bots diffuser sa musique : seules les informations servent |
| [![LRCLIB](../images/badges/lrclib-74f65ae0c9.svg)](https://lrclib.net) | Trouver les paroles | Elles arrivent avec l'heure de chaque ligne, donc elles suivent la chanson |
| [![Radio Browser](../images/badges/radio-browser-c83a00c4bb.svg)](https://www.radio-browser.info) | Chercher une radio | Un annuaire libre, avec plus de 50 000 radios du monde entier |
| [![FFmpeg](../images/badges/ffmpeg-8b330d5328.svg)](https://ffmpeg.org) | Lire les radios et la voix de Nova | La référence pour lire presque tous les formats de son |

## L'intelligence artificielle

Plusieurs services, pour ne jamais dépendre d'un seul.

| Outil | À quoi il sert | Pourquoi lui |
|---|---|---|
| [![Google Gemini](../images/badges/google-gemini-fd23f7a044.svg)](https://ai.google.dev) | Répondre, agir, lire les images, modérer | Rapide, à l'aise en français, et capable d'utiliser des outils |
| [![Groq](../images/badges/groq-3d59f7f778.svg)](https://groq.com) | Transcrire la voix, et remplacer Gemini s'il est surchargé | Très rapide : en vocal, chaque seconde d'attente se sent |
| [![Voix Microsoft](../images/badges/voix-microsoft-c79acb4db6.svg)](https://learn.microsoft.com/azure/ai-services/speech-service/) | Donner sa voix à Nova | Des voix françaises naturelles |
| [![Google Traduction](../images/badges/google-traduction-3635e23770.svg)](https://translate.google.com) | Voix de secours | Elle prend la suite si celle de Microsoft ne répond pas |
| [![AssemblyAI](../images/badges/assemblyai-082944d846.svg)](https://www.assemblyai.com) | Transcription de secours | Elle prend la suite si Groq ne répond pas |

## Les données

Ce qui doit survivre à un redémarrage.

| Outil | À quoi il sert | Pourquoi lui |
|---|---|---|
| [![PostgreSQL](../images/badges/postgresql-48f5df652b.svg)](https://www.postgresql.org) | Garder réglages, coins, playlists et tickets | Très solide : un changement est enregistré en entier, ou pas du tout |
| [![Neon](../images/badges/neon-41214bdf42.svg)](https://neon.tech) | Héberger cette base | Elle est séparée de Nova : redémarrer Nova n'y touche pas |

## Le site

Affiché par Nova elle-même, sans site à part, derrière Cloudflare.

| Outil | À quoi il sert | Pourquoi lui |
|---|---|---|
| [![HTML](../images/badges/html-a10156139e.svg)](https://developer.mozilla.org/fr/docs/Web/HTML) | La structure des pages | Fabriquées par Nova, avec les vraies données du moment |
| [![CSS](../images/badges/css-d5d0fbe67d.svg)](https://developer.mozilla.org/fr/docs/Web/CSS) | L'apparence | Écrite à la main, avec un thème clair et un thème sombre |
| [![JavaScript](../images/badges/javascript-93b280942c.svg)](https://developer.mozilla.org/fr/docs/Web/JavaScript) | Les parties qui bougent | Le strict nécessaire, pour que les pages restent légères |
| [![GSAP](../images/badges/gsap-814e156090.svg)](https://gsap.com) | Les animations | Fluides, même sur téléphone |
| [![Lucide](../images/badges/lucide-9b83896770.svg)](https://lucide.dev) | Les icônes | Libres, et toutes dans le même style |
| [![Cloudflare](../images/badges/cloudflare-ea181259d3.svg)](https://www.cloudflare.com/fr-fr/) | Protéger le site | Il passe avant Nova : il filtre les robots connus, freine les attaques et refuse les connexions trop anciennes |

## Les paiements et les votes

L'argent ne passe jamais par Nova.

| Outil | À quoi il sert | Pourquoi lui |
|---|---|---|
| [![Stripe](../images/badges/stripe-eb1c097cbe.svg)](https://stripe.com/fr) | Encaisser, gérer les abonnements, rembourser | Le numéro de carte va directement chez eux : Nova ne le voit jamais |
| [![top.gg](../images/badges/top-gg-b54b0bce72.svg)](https://top.gg) | Voter pour Nova | L'annuaire de bots le plus connu. Le vote rapporte des coins |
| [![Discord Bot List](../images/badges/discord-bot-list-8304499173.svg)](https://discordbotlist.com) | Voter pour Nova | Un second annuaire : un vote de plus, donc des coins en plus |

## La mise en ligne et la surveillance

Pour avancer vite sans rien casser.

| Outil | À quoi il sert | Pourquoi lui |
|---|---|---|
| [![GitHub](../images/badges/github-4268881833.svg)](https://github.com) | Garder chaque version du projet | On peut voir chaque changement, et revenir en arrière |
| [![Render](../images/badges/render-1a8b02e740.svg)](https://render.com) | Héberger Nova | La nouvelle version démarre à côté de l'ancienne, donc presque sans coupure |
| [![pytest](../images/badges/pytest-7da19bd946.svg)](https://docs.pytest.org) | Vérifier Nova avant chaque mise en ligne | Plus de 900 vérifications en une minute |
| [![Better Stack](../images/badges/better-stack-0665f3156c.svg)](https://betterstack.com) | Surveiller de l'extérieur | Il prévient l'équipe, même si Nova ne répond plus du tout |

## Comment on choisit

1. **Il fait une seule chose, et bien.** La musique, c'est Lavalink. L'argent, c'est Stripe.
2. **Il a un remplaçant** quand c'est important : [trois serveurs de musique](../coulisses/serveurs-lavalink.md), une IA de secours, une voix de secours. Si le premier traîne, Nova passe au suivant sans attendre qu'il tombe : [les mesures](../audits/vitesse-2026-12/README.md).
3. **Il reçoit le moins de données possible.** Ce que chaque service reçoit est écrit dans la [politique de confidentialité](https://nova.ezagroup.fr/confidentialite).

> [!NOTE]
> Les numéros de version exacts ne sont pas publiés, pour ne pas aider quelqu'un qui chercherait une faille. Les logos appartiennent à leurs propriétaires, et leur présence ne veut pas dire que ces entreprises sont partenaires de Nova.

---

<div align="center">

[← L'arborescence](arborescence.md) · [Tout le dossier](README.md) · [Des mises à jour en continu →](mises-a-jour.md)

<sub><a href="https://nova.ezagroup.fr">Site</a> · <a href="https://nova.ezagroup.fr/status">Statut en direct</a> · <a href="https://discord.gg/rjuRmGbFrP">Serveur support</a></sub>

</div>
