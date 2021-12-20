Voici la liste des modules inclus dans le Artibot, avec leur information 
et de l'aide sur la configuration.

---

## core
| Propriété | Information |
| --- | --- |
| Nom | Core |
| Types | commands, message-menus, slash-commands, triggers, user-menus |
| Configuration supplémentaire | ❎ |
| Token supplémentaire | ❎ |
| Développeur | Artivain |
| Ajouté | v0.1.0 |

Le module *Core* gère les fonctions de base du Artibot. Il est obligatoire pour le fonctionnement du bot et ne peut donc pas être désactivé dans la configuration.

**Commandes classiques:**
 - help
	 - Description: Donne une liste des commandes disponibles avec le bot
	 - Alias: commands, aide
	 - Syntaxe: help [nom de la commande]
	 - Cooldown: 5 secondes
 - info
	 - Description: Donne plein d'informations sur le bot
	 - Alias: infos, about
	 - Cooldown: 5 secondes
 - ping
	 - Description: Vérifie si le bot est en vie
	 - Alias: latence, latency
	 - Cooldown: 3 secondes
 - reload
	 - Description: Recharge une commande
	 - Syntaxe: reload \<nom de la commande>
	 - Ne peut être exécutée que par le propriétaire du bot

**Menus message:**
 - Réaction
	- Description: Le bot ajoute une réaction (✅) au message sur lequel l'intéraction a été exécutée

**Commandes slash**
 - embed
	 - Description: Crée un embed et l'envoie dans le salon
	 - Syntaxe: /embed \<titre> \<contenu> \<date> [footer] [couleur]
 - help
	 - Description: Donne une liste des commandes ou de l'information sur une commande spécifique
 - info
	 - Description: Obtenir de l'information sur ce bot
 - ping
	 - Description: Vérifie si le bot est en vie

**Triggers:**
 - 69
	 - Réponds "Nice"
 - sus
	 - Réponds ":sus:"

**Menus utilisateurs:**
 - Informations
	 - Donne des informations sur l'utilisateur
 - Avatar
	 - Donne l'image de profil de l'utilisateur

---

## twitch
| Propriété | Information |
| --- | --- |
| Nom | TwitchMonitor |
| Types | global |
| Configuration supplémentaire | ✅ |
| Token supplémentaire | ✅ |
| Développeur | GoudronViande24 |
| Ajouté | v0.2.0 |

Ce module permet d'avoir des notifications pour les streams Twitch dans un ou plusieur channel Discord. Une configuration avancée permet de tout personnaliser.

![](images/twitch-live.png)
![](images/twitch-offline.png)

**Configuration**

`config.json`

Exemple: 
```json
{
	"checkInterval": 60000,
	"notificationChannel": "notifs",
	"twitchChannels": [
		"goudronviande24",
		"zariaa2020",
		"venzy01"
	],
	"mentions": {
		"goudronviande24": "everyone"
	},
	"showGameIcon": true,
	"showGame": true,
	"showViews": true,
	"showUptime": true,
	"showThumbnail": true,
	"colors": {
		"live": "#9146ff",
		"offline": "GREY"
	},
	"debug": false
}
```

| Option | Type | Descriptions |
| --- | --- | --- |
| checkInterval | int | Temps entre chaque rafraichissements (en milisecondes). |
| notificationChannel | str | Nom du salon Discord dans lequel envoyer les notifications. Si plus d'un salon est trouvé, tous auront les notifications. |
| twitchChannels | arr | Liste des noms d'utilisateurs Twitch à surveiller pour les notifications. |
| mentions | obj | Mentions selon le streamer. Accepte "everyone", "here" et les ID de rôles. Peut être laissé vide, par défaut aucune mention ne sera mise.
| showGameIcon | bool | Montrer ou non l'icône du jeu. |
| showGame | bool | Montrer ou non le jeu. |
| showViews | bool | Montrer ou non les vues. |
| showUptime | bool | Montrer ou non la durée du stream. |
| showThumbnail | bool | Montrer ou non une miniature du stream. |
| colors | obj | Couleurs du embed. |
| debug | bool | Si activé, envoit plus d'information dans la console. |

`private.json`

Exemple: 
```json
{
	"token": "*******************",
	"clientId": "*******************"
}
```

| Option | Type | Descriptions |
| --- | --- | --- |
| token | str | Token oAuth de Twitch. Consulter la documentation de Twitch pour plus d'information. |
| clientId | str | Client ID de Twitch. Consulter la documentation de Twitch pour plus d'information. |

---

## clocks
| Propriété | Information |
| --- | --- |
| Nom | Clocks |
| Types | global |
| Configuration supplémentaire | ✅ |
| Token supplémentaire | ✅ |
| Développeur | GoudronViande24 |
| Ajouté | v1.0.0 |

Ce module permet de contrôler d'autres bots Discord pour s'en servir comme horloges. 

![](images/clocks.png)

**Configuration**

`config.json`

Exemple: 
```json
{
	"format": "HH:mm (z)",
	"updateinterval": 10000,
	"clocks": [
		{
			"botName": "Montréal",
			"timezone": "America/Montreal"
		},
		{
			"botName": "Paris",
			"timezone": "Europe/Paris"
		}
	]
}
```

| Option | Type | Descriptions |
| --- | --- | --- |
| format | str | Format d'heure qui sera affiché. |
| updateinterval | int | Temps entre chaque mise à jour de l'heure (en milisecondes). |
| clocks | obj | Liste des horloges. Doivent être dans le même ordre et en même nombre que les tokens dans `private.json`. Chacun doit avoir un attribut `botName` (son nom qui sera affiché sur Discord) et `timezone` (le fuseau horaire qu'il affichera). |

Liens utiles
 - [Formats d'heure](https://momentjs.com/docs/#/displaying/format/)
 - [Fuseaux horaires](https://en.wikipedia.org/wiki/List_of_tz_database_time_zones#List)

 `private.json`

Exemple: 
```json
[
	"***************************",
	"***************************"
]
```

Liste des tokens Discord pour les bots qui serviront d'horloges. **Ne pas utiliser le même token que celui utilisé pour le Artibot!**

---

## reactionRole
| Propriété | Information |
| --- | --- |
| Nom | ReactionRoles |
| Types | global |
| Configuration supplémentaire | ✅ |
| Token supplémentaire | ❎ |
| Développeur | Artivain |
| Ajouté | v0.2.0 |

Plus d'informations à venir...

---

## crypto
| Propriété | Information |
| --- | --- |
| Nom | Crypto |
| Types | slash-commands |
| Configuration supplémentaire | ✅ |
| Token supplémentaire | ❎ |
| Développeur | GoudronViande24 |
| Ajouté | v1.1.0 |

Ce module ajoute une commande slash qui permet de voir la valeure d'une cryptomonaie au taux de change actuel. Utilises l'API publique de Coinbase.

![](images/crypto.png)

**Configuration**

`config.json`

Exemple: 
```json
{
	"currencies": ["CAD", "EUR", "USD"]
}
```

| Option | Type | Descriptions |
| --- | --- | --- |
| currencies | arr | Liste des devises qui seront montrées dans le message. |