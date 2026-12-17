# Les centrales électriques du monde : taille, âge et combustible

**Équipe :** Chaima Abaoub · Statistiques exploratoires · décembre 2026

**Jeu de données :** centrales ([fiche](catalogue/centrales/FICHE.md))

## Question

J’ai voulu savoir si la taille des centrales change selon leur combustible et leur année de mise en service. Je me suis aussi demandé si les combustibles sont les mêmes dans toutes les régions du monde.

## Jeu de données

Les données viennent de la Global Power Plant Database du World Resources Institute (licence CC BY 4.0), où une ligne représente une centrale électrique. Après la préparation, j’ai gardé les 34 936 lignes.

## Reproduire l'analyse

```
git clone https://github.com/chaima810/stats-exploratoires-modele.git
cd stats-exploratoires-modele
pip install -r requirements.txt
jupyter lab notebooks/analyse.ipynb
```

Puis, dans Jupyter : Noyau → Redémarrer et tout exécuter.

## Résultats clés

1. La puissance dépend fortement du combustible : médiane de 600 MW pour le charbon contre 5,8 MW pour le solaire (η² = 0,34).
2. Les centrales récentes sont un peu plus petites (ρ = -0,26), mais le lien disparaît presque pour le solaire seul (ρ = 0,02).
3. La répartition des combustibles change selon la région, avec un lien modéré (V de Cramér = 0,20).

![Puissance selon le combustible](figures/puissance_par_combustible.png)

*En échelle logarithmique, les centrales à charbon sont nettement plus grandes que les centrales solaires.*

## Limites

* La base ne contient que les centrales recensées, à partir de 1 MW, avec une couverture différente selon les pays.
* L’année de mise en service manque pour la moitié des centrales.
* Ce sont des données observées, les liens ne prouvent pas de causalité.

## Répartition du travail

J’ai travaillé seule.

## Usage de l'IA

J’ai utilisé Claude (Anthropic) pour m’aider légèrement à optimiser certaines parties du code. Son aide s’est limitée à quelques suggestions d’amélioration et d’optimisation du code.

## Sources

* Données : Global Energy Observatory, Google, KTH Royal Institute of Technology in Stockholm, Enipedia, World Resources Institute. *Global Power Plant Database*, 2021. https://github.com/wri/global-power-plant-database. Licence CC BY 4.0.
* Code repris d'un site ou d'un tutoriel : aucun. Modèle de notebook fourni pour le cours.
