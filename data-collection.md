Nous souhaitons récupérer les informations (nombre de viewers au moment t, qualité, etc.) de stream sur une durée de 1 semaine, tous les quarts d'heures.
Ainsi nous aurons assez d'informations pour pouvoir comparer la consommation selon les heures et les jours de la semaine.

Pour récolter les données nous utilisons [l'API de Twitch](https://dev.twitch.tv/docs/api).

## Première étape, récupérer les 100 streamers les plus populaires

Nous avons manuellement récupéré les noms des streamers sur [ce site](https://www.twitchmetrics.net/channels/popularity?lang=fr&page=1).
Les noms sont disponibles sur [ce fichier](https://github.com/ThomasRanvier/twitch_consumption/data/most_popular_fr.txt).

## Seconde étape, corréler les noms de chaînes à leur id

Twitch attribue un identifiant unique à chaque chaîne et nous avons besoin de récupérer ce dernier pour nos futures requêtes.
Nous avons pour cela créé un [script python](https://github.com/ThomasRanvier/twitch_consumption/blob/master/scripts/extract_id.py) permettant de récupérer l'identifiant de chaque chaîne.
Les identifiants sont automatiquement corrélés au nom au sein de [ce fichier](https://github.com/ThomasRanvier/twitch_consumption/blob/master/data/name_id.csv).

## Dernière étape, récupérer les informations sur une semaine

Pour cette étape nous allons créer un script et le laisser tourner pour une semaine.