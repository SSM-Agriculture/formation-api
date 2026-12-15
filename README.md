<!-- badges: start -->
[![render](https://github.com/SSM-Agriculture/formation-api/actions/workflows/publish.yaml/badge.svg)](https://github.com/SSM-Agriculture/formation-api/actions)
<!-- badges: end -->

# Formation R - Module Interagir avec les API avec R

Support de présentation pour la formation dispensée au [SSM Agriculture](https://agriculture.gouv.fr/).

- Diaporama : <https://ssm-agriculture.github.io/formation-api/>
- Version PDF : <https://ssm-agriculture.github.io/formation-api/Diaporama_modules_API.pdf>

> Pour un affichage optimisé de la présentation il est conseillé d'utiliser un navigateur basé sur Chromium (par exemple les navigateurs Edge, Chrome, Brave...).

## Pré-requis

- R récent ;
- Quarto ;
- les packages R `{httr2}`, `{jsonlite}`, `{dplyr}`, `{purrr}`, `{tibble}`, `{plumber2}` et `{testthat}` ;
- une connexion Internet pour les exemples faisant appel à des API externes ;
- pour le chapitre sur l'API Métadonnées de l'Insee : un compte sur [portail-api.insee.fr](https://portail-api.insee.fr/) et une clé d'API, à stocker dans la variable d'environnement `INSEE_API_KEY` (jamais dans le code).

## Exercices et corrections

Les exercices et leurs corrigés (repliés par défaut) sont intégrés au diaporama, à la fin de chaque chapitre. Le chapitre 15 propose un travail pratique de synthèse.

## Générer le support en local

```bash
quarto render        # produit _site/index.html
```

## Déploiement sur GitHub Pages

Le workflow `.github/workflows/publish.yaml` rend le diaporama, génère le PDF puis publie le tout sur GitHub Pages à chaque push sur `main`.

Réglage à faire une seule fois : dans **Settings > Pages**, choisir **Build and deployment > Source : GitHub Actions**.

## Contribution

Si vous souhaitez contribuer, n'hésitez pas à nous transmettre des informations. Pour cela, vous pouvez faire [une issue](https://github.com/SSM-Agriculture/formation-api/issues) dans ce dépôt.

## L'export au format Pdf

Le PDF est généré automatiquement par le workflow. Pour l'obtenir manuellement :

- **Ouvrez votre diaporama avec votre navigateur basé sur Chromium.**
- Passer en mode export pdf : icône de menu, sous-menu "Tools", "PDF Export mode", ou touche "e".
- Dans la barre d'outils du navigateur : Fichier puis Imprimer...
  - destination "Enregistrer au format PDF" ;
  - cocher "Imprimer les arrières plans" ;
  - format paysage, marges "aucune".
