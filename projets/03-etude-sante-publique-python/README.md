# Projet 3 : Mesurer la sous-nutrition dans le monde

> **Projet de formation** (parcours Data Analyst, OpenClassrooms). La mission auprès de la FAO est une mise en situation. Les données viennent de FAOSTAT.

<table>
<tr>
<td width="33%" align="center"><h3>7,10 %</h3>de la population sous-alimentée en 2017</td>
<td width="33%" align="center"><h3>535,7 M</h3>de personnes touchées</td>
<td width="33%" align="center"><h3>9,3 Md</h3>de personnes pourraient être nourries en théorie</td>
</tr>
</table>

## Le problème de gestion

Une équipe de recherche doit savoir si la sous-nutrition vient d'un manque de production ou d'une mauvaise répartition des ressources, et quels pays traiter en priorité.

## Ce que j'ai fait

- Import et nettoyage de quatre fichiers : population, disponibilité alimentaire, sous-nutrition, aide alimentaire.
- Harmonisation des unités et des périodes, puis jointure des sources.
- Calcul des indicateurs et classement des pays.
- Présentation des résultats et des recommandations.

## Résultat

- En 2017, 535,7 millions de personnes sont sous-alimentées, soit 7,10 % de la population mondiale.
- Les calories disponibles suffiraient en théorie à nourrir 9,3 milliards de personnes : le problème tient surtout à la répartition.
- 49,5 % de la disponibilité intérieure sert à l'alimentation humaine, 13,2 % à l'alimentation animale et 4,6 % est perdue.
- Haïti (48,3 %) et la Corée du Nord (47,2 %) sont les pays les plus touchés en proportion.

**Limites.** La capacité à nourrir repose sur un besoin moyen de 2 250 kcal par personne et par jour.

## Aperçu

<img src="./img1.png" alt="Répartition des céréales disponibles en 2017" width="800" />

*Répartition des céréales disponibles en 2017*

<details>
<summary>Voir les autres visuels</summary>

<img src="./img2.png" alt="Part des céréales destinée à l'alimentation humaine et animale" width="800" />

*Part des céréales destinée à l'alimentation humaine et animale*

<img src="./img3.png" alt="Les 10 pays les plus touchés par la sous-nutrition" width="800" />

*Les 10 pays les plus touchés par la sous-nutrition*

<img src="./img4.png" alt="Pays où la disponibilité alimentaire est la plus faible" width="800" />

*Pays où la disponibilité alimentaire est la plus faible*

</details>

## Outils

Python (Pandas, NumPy, Matplotlib, Seaborn), PowerPoint.

## Livrables

- [Notebook](Bardey_Remi_1_notebook_042025.ipynb)
- [Présentation (PDF)](Bardey_Remi_3_presentation_042025.pptx.pdf)
- [Données](donn%C3%A9es/)

---

[← Projet 2](../02-requeter-base-donnees-sql/README.md) · [Accueil](../../README.md) · [Projet 4 →](../04-creation-utilisation-base-donnees-sql/README.md)
