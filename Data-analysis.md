Avant de décider du genre de visualisation que l'on souhaite effectuer il est nécessaire d'analyser les données extraites.

Voici les champs que l'on peut extraire pour chaque stream :
* **user_id :** Correspond à l'ID de Twitch que nous connaissons déjà.
* **user_name :** Le nom du streamer.
* **game_id :** L'ID du jeu auquel le streamer est en train de jouer. Nous pourrons potentiellement utiliser cette donnée pour le faire correspondre au jeu correspondant pour nos visualisation.
* **type :** Dans notre cas, correspondra toujours à 'live'.
* **title :** Le titre du stream.
* **viewer_count :** Le nombre de viewers sur le stream au moment de la requête.
* **started_at :** L'heure exacte à laquelle le stream à débuté.
* **language :** Dans notre cas, sera toujours 'fr'.
* **thumbnail_url :** L'adresse URL de la miniature du stream.
* **tag_ids :** Correspond à une liste d'id de tag, par exemple l'id '6f655045-9989-4ef7-8f85-1edcec42d648' correspond au tag 'Français'.

Si un stream n'est pas en cours, notre script indique juste le nom du streamer suivi d'une liste vide, nous pouvons ainsi suivre très facilement le moment où un streamer éteint son stream.