Je me connais, quand le wiki est un peu long, ça finit en tl;dr. Je vais garder les choses claires, nettes, et précises (enfin au moins essayer ^^)

### A quoi ressemble une extension chrome?

C'est un dossier avec du code et d'autres trucs à l'intérieur.

### Comment je me prépare pour bosser sur une extension?

Il faut aller sur chrome://extensions et activer le mode développeur. Glisser-déposer le dossier dans l'onglet suffit à chrome pour reconnaître l'extension.

### Comment chrome reconnaît-il une extension?

Chaque extension a un fichier manifest.json à sa racine. Pour faire court, il contient les métadonnées de l'extensions comme:
* Son ID (clef unique à une extension)
* Son nom, sa description, et ses icônes
* Ses permissions
* Sa page de settings
* Les pages sur lesquelles l'extension s'active

Doc officielle:
[Manifest](https://developer.chrome.com/extensions/manifest)

### Quels langages sont utilisés, et quelle différence avec le js "web"?

Les extensions utilisent du javascript. Quand le navigateur est sur une page qui "déclenche" l'extension, les ressources associées dans le manifest vont être injectées dans la page automatiquement. Pour plus d'infos, voilà des renseignements sur [content_scripts](https://developer.chrome.com/extensions/content_scripts)

### Comment s'occupe-t-on d'enregistrer les settings?

chrome.storage.sync.set et chrome.storage.sync.get sont à la rescousse! Ces méthodes vont nous aider à enregister des infos "dans chrome". On accède à ces données à peu près comme un fichier .ini. Une valeur est associée à une clef.
Ces valeurs peuvent avoir un type de variable quelconque (string, int, bool..).

### Bon, c'est tout?

Oui! Alors, c'était pas trop dur :p

[Prochaine partie](https://github.com/ge-ku/AutoJoin-for-SteamGifts/wiki/%5BFR%5D-Autojoin-en-arri%C3%A8re-et-premier-plan)