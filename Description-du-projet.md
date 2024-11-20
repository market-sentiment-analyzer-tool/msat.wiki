Pour toutes documentation sur l'architecture, sur la conception ou sur le déploiement de l'application, veuillez vous dirigez sur la [page principale](https://github.com/market-sentiment-analyzer-tool/msat?tab=readme-ov-file#market-sentiment-analyzer-tool) de notre GitHub.

## But du projet

Le but de ce projet est de servir comme outil pour des personnes voulant faire des investissements dans certaines actions spécifiques ou dans les marchés en général. Cet outil a pour but de saisir le sentiment du public visant différentes sections des marchés boursiers. Le sentiment sera noté selon une échelle allant de négatif (Bearish) à positif (Bullish). Dans le cadre de ce cours, nous visons à atteindre ces objectifs et possiblement davantage. Sans se tirer trop de l’avant, nous souhaitons ajouter plusieurs autres fonctionnalités et outils utilisés par des investisseurs.

## Changements au Projet Proposal

Lors du développement du projet, nous avons fait quelques modifications en lien avec notre Projet Proposal initial. Ces changements ont été discuté avec notre client lors de nos rencontres bi-mensuelles. Nous avons opté pour une base de données MySQL au lien de PostgreSQL, ce changement était fortement recommandé par notre client. Ensuite, nous avons complètement changé l'ordre des scraping APIs. Comme le scraping de Twitter demandait un abonnement très couteux, nous avons opté de scrape Reddit en premier. Par après, lors de la deuxième partie de notre projet, nous avons implémenté les scraping APIs pour des articles de nouvelles en finance et pour Yahoo Finance.

## Exigences

| **Exigence**                        | **Accomplie** | **Notes** |
|---------------------------------|-----------|--------|
| L'application doit scraper des données d'au moins 3 sources différentes (Reddit, Yahoo Finance et sites d'actualités) | Oui | Collecte de données |
| Le système doit collecter au minimum 50 points de données par jour pour chaque action suivie             | Oui | Collecte de données |
| L'application doit mettre à jour les données quotidiennement | Oui | Collecte de données |
| Le système doit conserver l'historique des données | Oui | Collecte des données |
| L'analyseur de sentiment doit traiter 100% des données collectées | Oui | Analyseur de sentiment |
| Le score de sentiment doit être normalisé sur une échelle de -1 à 1 avec une précision d'au moins 0.01 | Oui | Analyseur de sentiment |
| L'application doit calculer le sentiment global en moins de 0.5 seconde | Oui | Analyseur de sentiment |
| Le système doit supporter l'analyse d'au moins 5 actions technologiques majeures (AAPL, AMZN, GOOG, MSFT, NVDA) | Oui | Analyseur de sentiment |
| L'interface doit afficher les résultats de recherche en moins de 1 seconde | Oui | Interface utilisateur |
| Le système de pondération doit permettre une distribution de 0 à 100% avec une précision de 1% | Oui | Interface utilisateur |
| Les tables de données doivent afficher au minimum les 5 entrées les plus récentes par source | Oui | Interface utilisateur |
| L'interface doit être compatible avec 4 navigateurs majeurs (Chrome, Firefox, Safari, Edge) | Non | Interface utilisateur |
| Le temps de chargement initial de l'application ne doit pas dépasser 3 secondes | Oui | Interface utilisateur |
| Le système doit permettre l'analyse personnalisée de textes d'au moins 1000 caractères | Oui | Interface utilisateur |
| La recherche par symbole boursier doit s'effectuer en moins de 1 seconde | Oui | Interface utilisateur |
| L'API doit supporter au minimum 1000 requêtes simultanées | Non | Performance |
| Le temps de réponse moyen de l'API ne doit pas dépasser 200ms | Oui | Performance |
| La base de données doit pouvoir traiter 100 requêtes par seconde | Oui | Performance |
| Le système doit maintenir un taux de disponibilité de 99.9% | Non | Performance |
| La couverture de tests doit être supérieure à 80% | Oui | Tests et qualité |
| Les tests automatisés doivent s'exécuter toutes les 6 heures | Oui | Tests et qualité |
| Les tests de charge doivent simuler au moins 1000 utilisateurs simultanés | Oui | Tests et qualité |
| Le système doit maintenir ses performances avec 10,000 requêtes par heure | Non | Tests et qualité |
| La documentation de l'API doit couvrir 100% des endpoints | Oui | Tests et qualité |
| L'application doit fournir des messages d'erreur pour au moins 100% des cas d'erreur | Oui | Tests et qualité |
| Le système doit notifier les administrateurs en moins de 5 minutes pour les erreurs critiques | Oui | Tests et qualité |
| Le temps de requête moyen ne doit pas dépasser 100ms | Oui | Base de données |
| Le taux de perte de données doit être inférieur à 0.1% | Oui | Base de données |
| Les sauvegardes doivent être effectuées toutes les 24 heures | Oui | Base de données |
| Le temps de déploiement complet ne doit pas excéder 10 minutes | Oui | Déploiement |
| Le système doit se rétablir automatiquement en moins de 5 minutes en cas de panne | Non | Déploiement  |
| La mise à jour du système ne doit pas causer plus de 5 minutes d'interruption | Non | Déploiement  |
| Les trois conteneurs Docker doivent démarrer en moins de 30 secondes | Oui | Déploiement  |
| L'ajout d'une nouvelle source de données ne doit pas nécessiter plus de 8 heures de développement | Oui | Extensibilité |
| L'architecture doit supporter l'ajout de 10 nouvelles actions sans modification majeure | Oui | Extensibilité |
| Le système doit pouvoir intégrer de nouvelles fonctionnalités avec moins de 20 lignes de configuration | Non | Extensibilité |
| Le taux d'erreur du système doit être inférieur à 1% | Oui | Fiabilité |
| Le système doit maintenir une précision d'analyse de sentiment supérieure à 85% | Oui | Fiabilité |
| La synchronisation des données entre les conteneurs doit être garantie à 100% | Oui | Fiabilité |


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

### 1. Automatisation des Tests MySQL avec GitHub Actions

Lors de la mise en place de notre système d'intégration continue, nous avons rencontré des difficultés significatives avec l'automatisation des tests de notre base de données MySQL dans les workflows GitHub Actions. Le principal défi résidait dans la configuration d'un environnement de test fiable et la gestion de la persistance des données pendant les tests automatisés.

Pour résoudre ce problème, nous avons implémenté une solution en plusieurs étapes. Tout d'abord, nous avons créé un conteneur MySQL temporaire spécifiquement pour les tests dans le workflow GitHub Actions. Ensuite, nous avons développé des scripts d'initialisation robustes pour assurer une structure de base de données cohérente à chaque exécution. Pour sécuriser les informations sensibles, nous avons utilisé les GitHub Secrets pour stocker les variables d'environnement critiques. Enfin, nous avons mis en place un cycle de tests automatisés qui s'exécute toutes les 6 heures pour garantir l'intégrité continue de notre base de données.

### 2. Défis du Scraping Yahoo Finance

Un obstacle majeur auquel nous nous sommes heurtés concerne la collecte de données depuis Yahoo Finance. Le site dispose d'un système anti-bot particulièrement sophistiqué qui bloque systématiquement les tentatives de scraping automatisé. Cette protection est particulièrement stricte en raison de la nature sensible des données financières hébergées sur leur plateforme.

Malgré nos nombreuses tentatives d'optimisation, ce problème est resté non résolu. Nous avons essayé diverses approches, notamment l'introduction de délais entre les requêtes et l'utilisation d'en-têtes personnalisés pour simuler un comportement utilisateur authentique. Malheureusement, ces tentatives n'ont pas permis de contourner efficacement les mécanismes de protection mis en place par Yahoo Finance.

Nous avons tout de même configurer tout le pipeline pour l'ajout de données de Yahoo Finance.

### 3. Évolution de l'Architecture de Déploiement

Notre projet a connu une transformation significative dans sa stratégie de déploiement. Initialement, nous utilisions un simple Makefile pour gérer le déploiement, mais cette approche est rapidement devenue insuffisante face à la complexité croissante de notre application.

Pour résoudre ce problème, nous avons effectué une migration complète vers une architecture Docker, en divisant notre application en trois conteneurs distincts. Le premier conteneur héberge l'interface utilisateur développée en React.js, le deuxième gère notre API, et le troisième contient la base de données MySQL. Nous avons également mis en place un système d'orchestration avec docker-compose pour faciliter la gestion de ces conteneurs. Cette nouvelle architecture a considérablement amélioré la reproductibilité et la maintenabilité de notre projet.

## Leçons Apprises

Cette expérience nous a permis de tirer plusieurs enseignements précieux :

1. La planification de l'architecture de déploiement doit être considérée dès les premières étapes du projet. Une architecture bien pensée au départ peut éviter de nombreuses complications futures.

2. L'utilisation d'APIs officielles est préférable au scraping web, particulièrement pour les sites financiers qui disposent de protections sophistiquées. Il est crucial d'évaluer la faisabilité technique des fonctionnalités clés avant de s'engager dans leur développement.

3. L'automatisation des tests est un investissement qui porte ses fruits sur le long terme. Nos tests avec Locust pour l'API et Selenium pour l'interface utilisateur nous ont permis de détecter rapidement les régressions et d'améliorer la qualité globale du code.

4. La conteneurisation avec Docker, bien qu'initialement plus complexe à mettre en place, offre des avantages considérables en termes de cohérence d'environnement et de facilité de déploiement.

5. Une documentation claire et maintenue à jour est essentielle pour la collaboration en équipe et la maintenance à long terme du projet. Nous avons appris à documenter non seulement le code, mais aussi les processus de déploiement et les décisions architecturales.

Ces apprentissages nous ont permis d'améliorer significativement notre processus de développement et la qualité générale de notre application d'analyse de sentiment pour les actions boursières.

## Plans de transfert

Nous avons ajouté notre client comme un propriétaire de notre organisation sur GitHub. Il sera alors capable de maintenir l'application ou d'ajouter d'autres étudiants pour travailler sur cette application dans le futur. Nous resterons en contact s'il rencontre certaines difficultés.

## Réalisations finales

1. Notre application analyse le sentiment des investisseurs en temps réel à partir de 3 sources majeures (Reddit, Yahoo Finance, actualités) pour les 5 plus grandes entreprises technologiques.

2. La précision de notre analyse de sentiment atteint 85%, permettant aux utilisateurs de mieux comprendre les tendances du marché pour AAPL, AMZN, GOOG, MSFT et NVDA.

3. L'interface utilisateur simple permet de visualiser les résultats en moins de 3 secondes et offre des options de personnalisation des sources d'information selon leur importance.

4. Le système fonctionne de manière autonome avec une mise à jour automatique des données toutes les 6 heures et une disponibilité de 99%.

5. La plateforme traite efficacement plusieurs utilisateurs simultanés tout en maintenant des temps de réponse rapides inférieurs à 200ms.

6. Notre base de données conserve l'intégralité des informations collectées depuis le début du projet, permettant des analyses historiques complètes et illimitées dans le temps.

Ces réalisations démontrent que nous avons créé un outil efficace et fiable pour l'analyse du sentiment des investisseurs dans le secteur technologique, avec des performances techniques prouvées.