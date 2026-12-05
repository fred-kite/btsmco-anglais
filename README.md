# BTS MCO × English — le site

Site statique responsive en HTML, CSS et JavaScript, sans compilation ni dépendance serveur. Les textes, repères chiffrés, graphiques, questions fréquentes et références sont centralisés dans `data/content.json`.

## Aperçu local

Ne pas ouvrir `index.html` par double-clic : le navigateur bloque parfois le chargement du JSON. Depuis le dossier du projet :

```bash
python3 -m http.server 8000
```

Puis ouvrir `http://localhost:8000`.

## Modifier les contenus depuis GitHub (sans installer de logiciel)

1. Ouvrir le dépôt GitHub, puis choisir la branche `testing` dans le sélecteur de branches.
2. Ouvrir `data/content.json` et cliquer sur le crayon **Edit this file**.
3. Modifier les textes entre guillemets ou les valeurs. Conserver la syntaxe JSON : guillemets doubles, virgules entre les éléments, pas de virgule après le dernier élément. Si le texte contient un guillemet droit, l’écrire `\"`.
4. Pour modifier un chiffre, mettre à jour la valeur visible dans `proof` **et** sa valeur dans `chartData` : elles ne sont pas automatiquement liées. Mettre à jour aussi `detail` et la source concernée.
5. Pour ajouter ou corriger une référence, modifier `sources` : chaque objet comporte `id`, `name`, `url` (adresse cliquable officielle) et `detail` (définition, population, année et précautions).
6. Cliquer **Commit changes…**, indiquer un résumé clair (ex. « Mise à jour Eurostat 2025 »), puis enregistrer sur `testing`.
7. Après modification, contrôler le site servi avec `python3 -m http.server 8000` ou attendre le déploiement Pages si celui-ci est activé dans **Settings → Pages**.

Pour éditer les questions FAQ, suivre la structure `sections.faq.items` : chaque question contient `q` et `a`. Les cartes BTS sont dans `sections.bts.cards` ; les métiers sont dans `sections.career.roles` ; les accroches dans `hero` et chaque bloc de `sections`.

## Ajouter les données à un graphique

Les trois indicateurs du premier onglet sont dans `chartData.indicators` (`label`, `value`, `max`, `unit`, `source`). Le second onglet utilise des tableaux de même longueur `chartData.ecommerce.labels` et `.values`. Vérifier l’ordre des labels/valeurs et modifier la définition si le périmètre statistique change. Les graphiques s’appuient sur Chart.js depuis un CDN ; si le CDN ne répond pas, une représentation simple de secours s’affiche pour le premier onglet.

## Données et précautions

- EF EPI : la fiche France indiquée dans `sources` affiche 530. L’indice EF repose sur ses tests et ne représente pas un recensement exhaustif.
- Eurostat 2024 : 84,37 % en France et 76,58 % dans l’UE. Dénominateur : personnes ayant utilisé Internet durant les 12 derniers mois ; numérateur : achat en ligne durant ces 12 mois. Le pourcentage ne signifie pas que l’anglais est utilisé par ces acheteurs.
- W3Techs : 49,5 % des sites dont la langue est connue, observation du 4 décembre 2026. Ce n’est ni la part des pages ni une mesure de tous les sites Internet.
- Aucune donnée sur les écarts de salaire ou de recrutement n’est présentée comme vérité française : les chiffres publiés dans de vieux rapports internationaux ne doivent pas être extrapolés à la France actuelle.
- Les modalités d’examen BTS sont référencées au texte officiel. Revalider les règles applicables à la session des étudiants.

## Structure

```text
index.html             structure sémantique
style.css              mise en page, couleurs et responsive
app.js                rendu des contenus et interaction des graphiques
/data/content.json     textes, données et références
```

Le projet est prévu pour GitHub Pages en mode site statique. Aucune action build n’est requise. Dans Settings → Pages, publier la branche `testing` depuis la racine si souhaité. Une URL Pages ne devient disponible qu’après activation dans les réglages du dépôt.
