Ici, on va surtout se pencher sur autoentry.js. Le nom des fonctions et variables est assez clair, on devrait pouvoir s'y retrouver assez facilement. Le point d'entrée du code est vers le début de la page à $(document).ready.

### Bouton "Join" à côté des concours

Ctrl+F `value="Join"` devrait mener à cette section du code

### Overlay des settings

C'est là que beaucoup se joue à mes yeux. Le HTML de l'overlay est dans settings.html, et son CSS, ce qui inclut ses animations, est dans general.css.
Ces fichiers sont utilisés à deux reprises:
* Sur steamgifts.com, settings.html est ajouté à la fin de la page, mais il est caché
* Dans les options dans chrome. Pour les ouvrir: Clic droit sur l'icone de l'extension > Options

Les settings sont chargés grâce à la fonction loadsettings déclarée dans settings.js. Ce dernier contient également toutes les fonctions ayant pour but de charger et enregistrer les settings sur l'overlay.

### La fonction d'autojoin

Ctrl+F `fireautojoin`

### Bouton Autojoin, et rouage d'options

Ctrl+F `"autojoin"`

Merci d'avoir lu ce mini-wiki, j'espère que vous savez désormais quel fichier ouvrir en premier 😉 