### Analyse de backgroundpage.js

Je me considère comme un programmeur très "classique et procédural", et c'est vrai qu'au début j'avais eu beaucoup de mal à me repérer dans ce fouillis sans `main()` apparent. Depuis, nous avons ajouté quelques commentaires (et beaucoup simplifié certaines fonctions), et le code a tout de suite une allure plus accueillante. 

Tout commence en bas de page, à côté du commentaire "Funtion declarations over".

### chrome.alarms.onAlarm.addListener

On utilise les alarmes de chrome pour autojoin les concours à intervalle régulière. Une alarme appelée "routine" déclenchée toutes les 30 minutes. On peut observer dans le code qu'un petit bloc de code est exécuté à son déclenchement.

Dans ce bloc, il se passe deux choses:
* On crée une nouvelle alarme pour dans 30 minutes
* checkVersionAndFormat() est appelée

### Pour résumer, il n'y a qu'un appel de fonction toutes les 30 minutes?

C'est ça. Cette fonction va appeler une autre fonction, qui en appelera une autre, qui en appellera une autre, etc.

### C'est parti pour la fonction-ception

1. **checkVersionAndFormat()** Comme son nom l'indique, check de la version et chargement de settings par défaut au cas où.
2. **loadsettings()** Enregistre tous les settings dans un objet appelé settings
3. **settingsloaded()** Cette fonction est bien commentée. Elle check principalement si des concours ont été gagnés.
4. **scanpage(wholeHTMLPage)** Tous les concours à entrer sont mis dans le tableau "arr"
5. **pagesloaded()** Une fois que c'est fait, on envoie les requêtes à steamgifts. Une. par. une.

C'est à peu près tout, j'espère que j'ai pu aider à vous indiquer la partie en question. Dans le cas contraire, n'hésitez pas à contribuer au wiki pour ajouter des précisions 😃 