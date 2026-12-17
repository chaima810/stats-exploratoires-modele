# Les centrales électriques dans le monde

**Équipe :** Chaima Abaoub · Statistiques exploratoires · décembre 2026

**Jeu de données :** centrales ([fiche](catalogue/centrales/FICHE.md))

## Question

J’ai voulu décrire les centrales électriques du monde à partir de leurs variables, surtout numériques. Comment la puissance installée est-elle répartie ? Est-elle liée à la production d’électricité ?

## Jeu de données

Les données viennent de la Global Power Plant Database du World Resources Institute (licence CC BY 4.0), où une ligne représente une centrale électrique. J’ai gardé les 34 936 lignes et construit 8 variables à partir de la base.

## Reproduire l'analyse

```bash
git clone https://github.com/chaima810/stats-exploratoires-modele.git
cd stats-exploratoires-modele
pip install -r requirements.txt
jupyter lab notebooks/Statistiques_exploratoires_centrales.ipynb
```

Puis, dans Jupyter : *Noyau → Redémarrer et tout exécuter*. Une connexion internet est nécessaire, car le notebook lit les données sur le GitHub du WRI.

## Résultats clés

1. La puissance est très asymétrique : moyenne de 163 MW contre une médiane de 16,7 MW.
2. La puissance et la production 2019 sont fortement corrélées aux États-Unis (r = 0,85).
3. La production 2019 n’est connue que pour 9 659 centrales, toutes aux États-Unis.

![Distribution de la puissance installée](figures/distribution_puissance.png)

*En échelle logarithmique, on voit que la plupart des centrales sont petites et que quelques-unes atteignent plusieurs milliers de MW.*

## Limites

- Les conclusions sur la production ne concernent que les États-Unis.
- La base ne recense que les centrales d’au moins 1 MW, avec une couverture inégale selon les pays, et n’est plus mise à jour depuis début 2022.

## Répartition du travail

J’ai travaillé seule.

## Usage de l'IA

J’ai utilisé Claude (Anthropic). Je lui ai demandé d’adapter le notebook de séance à ce jeu de données (code, graphiques et réponses rédigées), de réécrire les réponses dans un style plus simple, de rédiger l’introduction et de préparer ce README et sa figure.

## Sources

- Données : Global Energy Observatory, Google, KTH Royal Institute of Technology in Stockholm, Enipedia, World Resources Institute. *Global Power Plant Database*, 2021. https://github.com/wri/global-power-plant-database. Licence CC BY 4.0.
- Code repris d'un site ou d'un tutoriel : aucun. Pour le code écrit avec Claude, voir la partie « Usage de l'IA ».
