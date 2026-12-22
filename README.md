# ChangeStreet

La carte du monde se dessine en direct : chaque contribution à OpenStreetMap devient une impulsion lumineuse à l'endroit modifié.

En ligne : <https://changestreet.iooner.io/>

![Carte du monde sombre parsemée de points lumineux, un par envoi à OpenStreetMap](og-image.png)

## Ce que fait la page

- Affiche sur une carte les derniers envois (« changesets ») faits à OpenStreetMap : plus le point est gros, plus l'envoi contient de modifications.
- Donne pour chaque envoi l'auteur, le commentaire, l'outil utilisé et le lien vers OpenStreetMap, dans une liste et au survol des points.
- Compte les envois et les modifications par minute dans le monde, et les contributeurs vus depuis l'arrivée du visiteur.
- Classe en direct les outils (iD, JOSM, StreetComplete, etc.) et les 8 pays les plus modifiés.
- Ombre la partie du monde où il fait nuit.
- Joue une note par envoi, si le visiteur active le son.
- S'affiche en anglais, ou en français si le navigateur est en français, avec un choix manuel de la langue et du thème clair ou sombre.

## Fonctionnement

```
index.html              la page : carte, son, calculs et affichage, en un seul fichier
land-110m.json          contour des terres, pour le fond de carte
countries-110m.json     frontières simplifiées, pour le classement des pays
og-image.png            image d'aperçu des liens partagés
robots.txt              autorise tous les robots
```

Le navigateur interroge directement l'API publique d'OpenStreetMap toutes les 60 secondes, puis étale les envois reçus sur la minute. Il n'y a ni serveur, ni clé d'API, ni traceur.

Si l'API ne répond pas, la page passe en démo : les données sont simulées, un badge le signale, et un nouvel essai a lieu chaque minute.

## Installation

Il suffit d'un hébergement de fichiers statiques.

1. Copiez les fichiers à la racine du site.
2. Remplacez `https://changestreet.iooner.io/` par votre adresse dans les balises `<head>` d'`index.html`.

Pour essayer en local :

```
python3 -m http.server 8000
```

Puis ouvrez <http://localhost:8000/>. Si les deux fichiers de carte manquent, la page les charge depuis jsDelivr.

## Options d'adresse

- `?demo` : force les données simulées.
- `?son=notes` : une note simple par envoi, dont la hauteur suit la latitude.
- `?son=coeur` : un battement de cœur au rythme des envois mondiaux.

## Méthode et limites

- Le point est placé au centre du rectangle qui englobe l'envoi, pas à l'endroit exact. Un envoi très étalé est dessiné comme un cadre.
- L'API renvoie au plus 100 envois clôturés par relevé : la carte et les classements portent sur cet échantillon, pas sur la totalité.
- Les envois par minute sont calculés d'après les numéros et les horodatages des envois. Les modifications par minute sont une estimation.
- Les frontières sont simplifiées : les très petits pays n'y figurent pas, et leurs envois peuvent être attribués à un voisin ou ignorés.
- Les points restent affichés de 20 secondes à 3 minutes selon l'activité, pour en garder environ 60 à l'écran.

## Données et dépendances

- Envois : © les contributeurs d'[OpenStreetMap](https://www.openstreetmap.org/copyright), licence ODbL.
- Fond de carte et frontières : [Natural Earth](https://www.naturalearthdata.com/), via [world-atlas](https://github.com/topojson/world-atlas).
- Aucune bibliothèque JavaScript : la carte et le son utilisent Canvas et Web Audio.

## Crédits

Crafted with ❤️ in 🇧🇪 by [iooner](https://iooner.io/). Librement inspiré de [Listen to Wikipedia](https://listen.hatnote.com/) et de [BitListen](https://www.bitlisten.com/). Le moteur sonore est repris de [WikiPhonie](https://github.com/iooner/WikiPhonie).
