# Hiver 2024
## Description du projet

Notre projet Market Sentiment Analyzer Tool sera un site Web utilisant le framework React pour le Front-end, différent API pour les différentes sources de sentiments dans les marché des investissements (selon les médias/réseaux sociaux). Une base de données (mySQL) sera nécessaire pour enregistrer les informations des utilisateurs. Nous souhaitons recueillir le sentiment du public venant de plusieurs sources différentes. Jusqu’à maintenant, nous visons tirer les sentiments du public venant de Twitter/X, de certaines parties de Reddit et de la section finance de Google News. Une fois les données recueillies, nous prévoyons utiliser un Language Model pour noter certains mot-clés et donner une note globale (négatif à positif) à un certain article ou commentaire.

## Contribution de chacun

| Tâche                         | Hugo | Jayden |
|-------------------------------|------|--------|
| Setup DB                      | 0h   |  45h   |
| Reddit Scraping               | 45h  |  0h    |
| Setup Language Model          | 65h  |  15h   |
| Connect Reddit data to DB     | 20h  |  35h   |
| Connect Language Model to DB  | 15h  |  40h   |
| Create UI                     | 15h  |  5h    |

## Problèmes rencontrés

Au cours de la première phase de notre projet, nous avons rencontré des plusieurs défi notamment lors de l'ajout de publications à la base de données. Cette difficulté est survenue en raison d'un problème avec la fonction qui ajoute les post a la base de donnée, où des résultats non lus ont été trouvés. Cela s'est produit car la requête qui vérifie si la publication est déjà présente dans la base de données peut retourner plus d'une ligne si des commentaires avec le même identifiant de publication sont également présents, ce qui entraîne des résultats non lus lors de la tentative de mise à jour des publications. Afin de résoudre ce problème nous modifier la requête afin de faire une recherche pour le post_id et que le comment_id soit NULL.

De plus, l'accès à l'API de Twitter nécessitait un paiement, et contourner cette restriction posait des problèmes techniques. Nous avons donc prise la décision stratégique de nous concentrer initialement sur Reddit pour la collecte de données, en réservant Twitter pour la seconde phase du projet.

Finalement, nous avons remarqué que lorsque nous ajoutions un grand nombre de publications à la base de données, notre outil de scrapping peut rencontrer des problèmes de délai d'expiration. Ce problème de performance nous a incités à envisager des améliorations pour optimiser la vitesse et la stabilité de notre outil au cours du prochain semestre.

# Automne 2024
## Description du projet

## Contribution de chacun

| Tâche                         | Hugo | Jayden |
|-------------------------------|------|--------|
| Modify Projet Architecture    | 20h  |  10h   |
| News Scraper                  | 25h  |  0h    |
| Automating DB                 | 20h  |  15h   |
| Quality Assurance             | 40h  |  15h   |
| UI Makeover                   | 0h   |  65h   |
| Improve API                   | 15h  |  5h    |
| Yahoo Scraper                 | 35h  |  0h    |
| Finalize Projet               | 15h  |  15h   |

## Problèmes rencontrés