<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/ship42-wordmark-dark.svg">
    <img src="docs/assets/ship42-wordmark.svg" alt="Ship42" width="220">
  </picture>
</p>

<h1 align="center">Développement d'application back end : Ship42</h1>

Ce dépôt accompagne le module **DAB** (Développement d'application back end) de la formation **Développeur web back end** (X77) de l'IFAPME, classe 2026-27 du lundi soir.

Pendant tout le cours, vous construisez une seule application : **Ship42**, l'API d'un transporteur de colis fictif, en Java 25 et Spring Boot 4.2. Elle gère l'envoi, la tarification et le suivi de chaque colis, du dépôt à la livraison. Chaque chapitre ajoute une fonctionnalité et ses tests, du premier endpoint jusqu'au livrable et à l'intégration continue.

## Avant la première séance

Découvrez l'application finale avec le livret du chapitre 0 : [`docs/dab-ch-00-decouvrir.pdf`](docs/dab-ch-00-decouvrir.pdf). Il présente les écrans de Ship42, ses règles métier, son architecture et ce que chaque chapitre ajoute. Il ne contient aucun exercice.

Installez et vérifiez votre poste avec le livret Setup : [`docs/dab-setup.pdf`](docs/dab-setup.pdf). Il décrit l'installation sous macOS, Linux et Windows, et se termine par une check-list. Vous avez besoin :

- du JDK 25 ;
- d'IntelliJ IDEA (la version gratuite suffit) ou de VS Code avec l'Extension Pack for Java ;
- de Git et d'un compte GitHub, pour héberger et remettre votre code ;
- de [Postman](https://www.postman.com/downloads/) (application de bureau, offre gratuite), pour envoyer des requêtes à l'API et les tester ; [Bruno](https://www.usebruno.com/) est une alternative sans compte ;
- d'un compte sur [Skills42](https://skills42.app), pour les quiz et la remise des exercices.

## Organisation

Le contenu d'un chapitre est ajouté au dépôt au moment où il est abordé en cours.

```text
docs/        le Setup, les livrets des chapitres et les aide-mémoire (PDF)
slides/      les slides de chaque chapitre (PDF)
chapitres/
  ch-01-demarrer/   objectifs et énoncé des exercices du chapitre
    solutions/      ajouté après le chapitre
  ...
ship42/      l'application, dans l'état atteint à la fin du dernier chapitre vu
```

## Les chapitres

Le cours compte 16 chapitres. Une séance du lundi peut couvrir un chapitre, deux, ou un et demi : le rythme s'adapte au groupe.

| Chapitre | Sujet | Vu le | Tag |
|---|---|---|---|
| ch-01 | Démarrer Ship42 | | |

À la fin de chaque chapitre, un tag (`ch-01`, `ch-02`…) marque l'état de l'application.

## Récupérer le dépôt

Une seule fois, avec la clé SSH configurée dans le Setup :

```sh
git clone git@github.com:eloudsa/ifapme-x77-dab.git
```

Avant chaque séance, dans le dossier du clone :

```sh
git pull
```

## Travailler sur votre propre version

Vous construisez votre version de Ship42 **dans votre propre dépôt GitHub**, pas dans ce clone. Ce dépôt vous sert de référence : si vous êtes bloqué, comparez votre code avec le dossier `ship42/`.

Si vous avez pris du retard, repartez de l'état d'un chapitre terminé, par exemple le chapitre 3 :

```sh
git checkout ch-03
```

Copiez le dossier `ship42/` dans votre dépôt, puis revenez à la version la plus récente :

```sh
git checkout main
```

### Si `git pull` échoue

Si `git pull` affiche une erreur (modifications locales, historiques divergents…), remettez votre clone à l'identique du dépôt :

```sh
git fetch
git reset --hard origin/main
```

Attention : cette commande efface toutes les modifications faites dans les fichiers du clone. C'est pourquoi vous devez travailler dans votre propre dépôt, en dehors du clone.
