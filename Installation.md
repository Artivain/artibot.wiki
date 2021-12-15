Ce bot est auto-hébergé. Vous devez donc avoir un serveur supportant Node.js.

## Infogéré
> Par nous (option la plus simple)

Besoin d'une solution toute-en-un? [Contactez-nous sur notre serveur Discord](https://discord.artivain.com), nous avons un service d'hébergement optimisé pour Artibot et sans gestion de votre part.

## Auto-hébergé
> Par vous (VPS, Ordinateur personnel, Raspberry Pi...)

Cette option s'adresse aux utilisateurs plus avancés.

### Prérequis

 - Ubuntu (20.04, 21.04 ou 21.10), Debian (11), Raspberry Pi OS, Windows (10 ou 11)...
 - Node.js ([version exacte ici](https://github.com/Artivain/artibot/blob/main/.node-version))
 - NPM (Version la plus récente possible)
 - FNM (Optionnel mais recommandé pour simplifier la gestion de différentes versions de Node.js)

### Installation

 - Télécharger la dernière version de Artibot (Stable ou unstable [^🛈^](lien à venir...))
 - Renommer le fichier private-example.json en private.json et remplir les informations requises
 - Personnaliser la configuration du bot dans config.json
 - Certains modules ont aussi besoin de clées privées dans un private.json et de configurations dans un config.json, plus d'information sur leur page respective
 - Exécuter les commandes suivantes:
	 - `fnm use` pour utiliser la bonne version de Node.js (si FNM est installé)
	 - `npm i` pour installer les dépendances
	 - `npm start` pour démarrer le bot
 - Et voilà, le bot devrait être fonctionnel!