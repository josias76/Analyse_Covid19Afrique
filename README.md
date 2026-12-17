# COVID-19 Africa Dashboard

## Présentation du projet

**COVID-19 Africa Dashboard** est un tableau de bord interactif réalisé avec **Microsoft Power BI**. Il permet d'explorer et de comparer les principaux indicateurs liés à la pandémie de COVID-19 dans les pays africains.

Le rapport propose une vue synthétique de la situation sanitaire ainsi que des visualisations permettant d'examiner la répartition des cas confirmés, des cas actifs, des guérisons et des décès par pays.

## Objectifs

- Présenter les principaux indicateurs de la pandémie de COVID-19 en Afrique.
- Comparer la situation entre les pays.
- Visualiser la répartition géographique des cas.
- Faciliter l'exploration des données grâce à un filtre par pays.
- Mettre en évidence les décès et les guérisons à l'aide d'indicateurs et de graphiques.

## Indicateurs suivis

Le rapport contient notamment les indicateurs suivants :

| Indicateur | Description |
|---|---|
| Nombre de pays | Nombre de pays représentés dans le jeu de données |
| Total confirmé | Total des cas confirmés |
| Total cas actifs | Nombre de cas actifs |
| Total décès | Nombre de décès recensés |
| Total rétablis | Nombre de personnes rétablies |
| Moyenne décès | Moyenne des décès selon le calcul défini dans le modèle |
| Moyenne rétablis | Moyenne des personnes rétablies selon le calcul défini dans le modèle |

## Visualisations et interactions

Le fichier Power BI comprend plusieurs types de visualisations :

- **Cartes KPI** : affichage des indicateurs synthétiques.
- **Segment (filtre) par pays** : sélection d'un pays pour explorer les données correspondantes.
- **Graphiques en barres** : comparaison des cas confirmés et des cas actifs par pays.
- **Carte géographique** : représentation géographique des données.
- **Arbre de décomposition** : exploration des décès par pays.
- **Graphique linéaire** : visualisation de l'indicateur de moyenne des décès par pays.
- **Carte de pays sélectionné** : affichage de l'information relative au pays choisi.

## Source des données

Les données utilisées dans ce projet proviennent de l'article Wikipédia suivant :

[**Pandémie de Covid-19 en Afrique — Wikipédia**](https://fr.wikipedia.org/wiki/Pand%C3%A9mie_de_Covid-19_en_Afrique)

L'article présente des informations statistiques sur les pays et territoires africains touchés par la pandémie, notamment les cas confirmés, les cas actifs, les personnes rétablies et les décès.

> **Important :** Wikipédia est une source évolutive. Les chiffres et tableaux peuvent être modifiés au fil du temps. Les résultats affichés dans le rapport dépendent du jeu de données utilisé lors de sa conception et ne doivent pas être considérés comme des statistiques sanitaires en temps réel.

## Outil utilisé

- **Microsoft Power BI Desktop** : préparation du rapport, modélisation et visualisation des données.

## Structure du dépôt

```text
.
├── Covid19_BI.pbix
└── README.md
```

## Utilisation

1. Téléchargez ou clonez ce dépôt GitHub.
2. Ouvrez le fichier `Covid19_BI.pbix` avec Microsoft Power BI Desktop.
3. Explorez les indicateurs et les visualisations.
4. Utilisez le filtre par pays pour examiner les données d'un pays donné.

## Limites et précautions d'interprétation

- Le tableau de bord présente les données intégrées au fichier Power BI ; il ne garantit pas une actualisation automatique depuis Wikipédia.
- Les résultats dépendent de la période de référence, de la qualité et de l'exhaustivité des données collectées.
- Les moyennes affichées doivent être interprétées selon les calculs définis dans le modèle Power BI.
- Ce projet est destiné à l'exploration et à la visualisation de données à des fins pédagogiques et analytiques. Il ne constitue pas un outil de surveillance épidémiologique officiel.

## Auteur

Projet de Business Intelligence réalisé avec **Microsoft Power BI**.

---

*COVID-19 Africa Dashboard — Data Analysis & Business Intelligence.*
