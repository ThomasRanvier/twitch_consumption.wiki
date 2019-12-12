# Data Visualisation 2019-2020
### Université Lyon1

Projet de Thomas Bourg, Valentin Comas, Nicolas Désillets & Thomas Ranvier

--------------------------------------------------------

## Visualisation de la consommation de données sur Twitch (plateforme de diffusion en direct)

La diffusion en direct génère d'important flux de données, aussi bien du créateur vers le serveur que du serveur vers les spectateurs.Notre projet est de visualiser de manière intéressante la consommation énergétique engendrée par les 100 créateurs français les plus populaires (ayant le plus de spectateurs en moyenne) sur la plateforme [Twitch](https://www.twitch.tv).

Les différentes visualisation permettront de savoir:
* qui diffuse du contenu.
* qui est le plus regardé.

## À qui s’adresse la visualisation, quelles tâches seront effectuées au travers de votre projet ?

Il existe de nombreuses visualisations des données de Twitch à une échelle mondiale.

Avec ce projet nous souhaitons obtenir une visualisation du nombre de viewers regardant des streamers français sur au moins une semaine.
Notre visualisation s'adresse donc principalement à des consommateurs de contenu Twitch français.
Notre projet se découpe en différentes étapes, accessibles [ici](https://github.com/ThomasRanvier/twitch_consumption/wiki).

## Sources de données choisies

Nous récupérons nos données avec l'API de Twitch, pour plus de détail sur notre collecte de données : [notre page de collecte de données](https://github.com/ThomasRanvier/twitch_consumption/wiki/1.-Data-collection).

Nous avons aussi procédé à une [analyse de ces données](https://github.com/ThomasRanvier/twitch_consumption/wiki/2.-Data-analysis).

## Travaux important liés au projet

Il existe différents sites permettant de visualiser des données extraites à partir de l'API de Twitch.

* Le site [Twitch tracker](https://twitchtracker.com/) offre de nombreuses visualisation très intéressantes. On peut globalement y trouver n'importe quelle visualisation voulue. Une critique négative que l'on pourrait faire est l'absence d'historique, on doit se contenter des graphes existants et on ne peut pas accéder à des visualisations sur des données passées.
* Le site [Sully gnome](https://sullygnome.com/) offre également de nombreuses visualisations. Le site dans on ensemble est moins attrayant mais permet de visualiser n'importe quel graphe sur la plage de temps choisie.
* Le site [Twitch stats](https://twitchstats.net/) est beaucoup moins attrayant que les deux sites du dessus et offre peu de possibilités de visualisations.

## Organisation

Pour notre organisation nous avons mis en place un groupe Discord qui nous permet de communiquer et de nous coordonner dans notre travail sur le projet.

Pour ce début de projet nous avons réparti les rôles de cette manière :
* Thomas Ranvier : Gestion du github, de la collecte et de l'analyse des données
* Nicolas Désilets : Ébauches de visualisations avec d3js
* Thomas Bourg : Mise en forme des données collectée pour l'exploitation
* Valentin Comas : Ébauches de visualisations sur papier

## Scan des esquisses finales

Nous avons créé différentes visualisations sur papier que vous pouvez trouver [ici](https://github.com/ThomasRanvier/twitch_consumption/wiki/3.-Sketches).

Nous avons aussi commencer le travail de conception de notre visualisation [ici](https://github.com/ThomasRanvier/twitch_consumption/wiki/4.-Conception).