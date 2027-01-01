# Projet 10 : Choisir les premiers pays d'export d'un producteur de volailles

> **Projet de formation** (parcours Data Analyst, OpenClassrooms). L'entreprise, La Poule qui Chante, et la situation sont fictives. Les données de disponibilité alimentaire viennent de la FAO.

<table>
<tr>
<td width="33%" align="center"><h3>141</h3>pays étudiés</td>
<td width="33%" align="center"><h3>7</h3>pays dans le groupe retenu</td>
<td width="33%" align="center"><h3>3</h3>pays recommandés</td>
</tr>
</table>

## Le problème de gestion

La Poule qui Chante vend des poulets biologiques en France et veut se lancer à l'export. Aucun pays n'est ciblé au départ : il faut réduire la liste à quelques marchés crédibles avant d'investir.

## Ce que j'ai fait

- J'ai réuni quatre sources (alimentation, population, PIB, stabilité politique) et calculé la distance depuis la France.
- J'ai constitué un jeu de 141 pays décrits par 12 variables, qui couvre plus de 60 % de la population mondiale.
- J'ai regroupé les pays aux profils proches, avec une analyse en composantes principales et deux méthodes de classification (CAH et K-means).
- J'ai classé les pays du groupe le plus attractif selon leurs importations, leur production, leur richesse, leur stabilité et leur proximité.

## Résultat

- Un groupe de 7 pays ressort : Allemagne, Arabie saoudite, Émirats arabes unis, Japon, Mexique, Pays-Bas et Royaume-Uni.
- Recommandation pour une première phase : Royaume-Uni, Pays-Bas et Allemagne, pour leurs importations, leur stabilité et leur proximité.

**Limites.** L'étude ne porte ni sur les prix, ni sur la réglementation, ni sur la demande de produits biologiques. Ces points restent à vérifier avant une décision.

## Aperçu

<img src="./img1.png" alt="Cercles de corrélation" width="800" />

*Cercles de corrélation*

<details>
<summary>Voir les autres visuels</summary>

<img src="./img2.png" alt="Profils des groupes de pays (CAH)" width="800" />

*Profils des groupes de pays (CAH)*

<img src="./img3.png" alt="Groupes de pays (K-means)" width="800" />

*Groupes de pays (K-means)*

</details>

## Outils

Python (Pandas, NumPy, SciPy, scikit-learn, Matplotlib, Seaborn), PowerPoint.

## Livrables

- [Notebook 1 : préparation et exploration](Bardey_R%C3%A9mi_1_preparation_nettoyage_analyse_exploratoire_112025.ipynb)
- [Notebook 2 : classification](Bardey_Remi_2_clustering_visualisations_112025.ipynb)
- [Présentation (PDF)](Bardey_R%C3%A9mi_3_presentation_112025.pdf)
- [Données](donn%C3%A9es/)

---

[← Projet 9](../09-etude-eau-potable/README.md) · [Accueil](../../README.md) · [Projet 11 →](../11-detectez-faux-billets/README.md)
