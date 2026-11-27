SDD I module 5 : Démographie en Belgique
================

<!--DO NOT EDIT README.md -->

Ce projet nécessite d’avoir assimilé l’ensemble des notions des
quatrième et cinquième modules du cours de Science des Données
biologiques I. Ce projet requiert également de maîtriser le deuxième et
le troisième modules de ce cours afin de reproduire les graphiques
demandés. Il correspond au dépôt GitHub
<https://github.com/BioDataScience-Course/A05Ia_belgium_demo>. Il est
distribué sous licence [CC BY-NC-SA
4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/).

## Objectif

Ce projet est **individuel**, **court** et **cadré**. Il permet de
vérifier que vous avez acquis les compétences suivantes :

- Comprendre des données à l’aide de métadonnées
- Maîtriser l’importation de données dans différents formats
- Être capable de remodeler des tableaux de données
- Maîtriser la transformation des variables
- Gérer les types de variables
- Pouvoir combiner différents tableaux de données

## Consignes

Reproduisez à l’identique les trois graphiques ci-dessous en complétant
le document `belgium_notebook.qmd`. Les données à utiliser ne sont
malheureusement pas proposées sous la forme d’un tableau unique. Vous
avez à votre disposition six tableaux de données que vous allez devoir
combiner et retravailler pour obtenir un tableau unique vous permettant
de réaliser les graphiques demandés.

<img src="figures/plot1.png" alt="" width="2400" /><img src="figures/plot2.png" alt="" width="2400" /><img src="figures/plot3.png" alt="" width="2400" />

Compilez la version finale au format HTML à l’aide du bouton “Rendu”.
Vous avez une batterie de tests à votre disposition (onglet “Construire”
-\> bouton “Construire tout”) pour vérifier l’état de votre travail.
Note : utilisez ces tests à la fin. Concentrez-vous d’abord sur vos
analyses, puis faites un rendu final du document lorsque tout est
complété, et seulement après, utilisez les tests. Il est
contre-productif d’activer les tests à chaque nouvelle ligne de code
ajoutée dans votre document ! **Afin d’éviter tout abus d’utilisation
des tests, vous ne pouvez les utiliser que dix fois dans ce projet.**

## Évaluation : un document qui compile, sur GitHub

**Un projet dont le(s) document(s) ne compile(nt) pas à partir de la
version présente sur GitHub obtient la note de zéro pour ce travail.**
Un document qui compile sur votre ordinateur, mais pas depuis GitHub
(fichier oublié dans le commit, push non effectué…), est considéré comme
ne compilant pas.

Vérifiez donc à la fin de votre travail que le carnet de notes
`belgium_notebook.qmd` produit sa version HTML sans erreur et que vos
derniers commits ont bien été pushés sur GitHub.

## Informations sur les données

L’office belge de statistique Statbel
(<https://statbel.fgov.be/fr/propos-de-statbel>) diffuse des données sur
l’économie, la société et le territoire belge. Dans ce projet, vous avez
à votre disposition des données de recensement de la population belge
entre 1992 et 2023 issues de ce site (exportées le 3 décembre 2023) dans
le dossier `data` et dans six fichiers distincts avec des formats
variés :

- `bxl_1992-2009.xlsx` : Région de Bruxelles capitale de 1992 à 2009
- `bxl_2010-2023.xlsx` : Région de Bruxelles capitale à partir de 2010
- `flamand_1992-2009.tsv.gz` : Région flamande de 1992 à 2009
- `flamand_2010-2023.tsv.gz` : Région flamande à partir de 2010
- `wallon_1992-2009.csv` : Région wallonne de 1992 à 2009
- `wallon_2010-2023.csv` : Région wallonne à partir de 2010

Un dictionnaire des données est également mis à votre disposition :

``` r
knitr::kable(data.io::read$csv2("data/region_meta.csv"))
```

| variable | label | unites | type | niveaux | val. manquantes | commentaire |
|:---|:---|:---|:---|:---|:---|:---|
| groupe_d_ages | Catégorie d’âges | \- | facteur | “Moins de 18 ans” “De 18 à 64 ans” “65 ans et plus” | NA | Variable à trois niveaux |
| region | Région | \- | facteur | dépend du fichier (voir commentaire) | NA | Attention : variable à un niveau. Exemple : “Région de Bruxelles-Capitale” |
| sexe | Sexe | \- | facteur | “Femmes” “Hommes” | NA | Variable à deux niveaux |
| nationalite | Nationalité | \- | facteur | “Belges” “non-Belges” | NA | Variable à deux niveaux |
| population_au_1_janvier_XXXX | Nombre d’individus | \- | numérique | \- | NA | Dénombre la densité de population en l’an XXXX. |

Les termes de la licence relative à ces données sont accessibles ici :
<https://statbel.fgov.be/sites/default/files/files/opendata/Licence%20open%20data_FR.pdf>.

## Utilisation de l’IA : conseillée, à déclarer

> **En résumé**
>
> - Ne pas utiliser l’IA : **c’est OK.**
> - Utiliser l’IA : **c’est conseillé.**
> - Utiliser l’IA sans le déclarer : **c’est une faute grave.**

Nous vous conseillons d’utiliser l’intelligence artificielle dans ce
projet. Bien utilisée, elle vous aide à comprendre une erreur dans votre
code R, à revoir une notion statistique ou à vérifier votre
raisonnement. Apprendre à travailler avec l’IA de manière critique fait
partie des compétences d’un biologiste aujourd’hui.

Le **chatbot SciViews** est à votre disposition dans RStudio sur Saturn
Cloud, via l’addin **Help**. Il répond à vos questions sur le langage R,
les statistiques et la science des données.

Quelques bonnes pratiques :

- Servez-vous de l’IA pour **comprendre**, pas seulement pour obtenir
  une réponse : demandez-lui d’expliquer le code ou le résultat qu’elle
  propose.
- Vous pouvez utiliser l’IA pour **vous aider à écrire votre code**,
  mais celui-ci doit respecter la **syntaxe SciViews::R** vue au cours.
  Adaptez le code proposé s’il utilise une autre syntaxe.
- **Vérifiez** toujours le code et les interprétations proposés. **Vous
  restez responsable** de tout ce que contient votre document et devez
  pouvoir l’expliquer.

### Déclarer votre utilisation

Déclarer votre usage de l’IA est **normal et attendu** : une utilisation
déclarée ne vous pénalise pas. En revanche, une utilisation **non
déclarée** est considérée comme une faute grave.

Dans la sous-section **Déclaration sur l’utilisation de l’IA** de la
partie Matériel et méthodes du carnet de notes et/ou du rapport :

1.  Cochez la case qui correspond à votre situation dans le chunk
    `ai_comment` (remplacez `[]` par `[X]`).
2.  Précisez en dessous l’utilisation que vous avez faite de l’IA.
3.  Citez le ou les modèles employés.
