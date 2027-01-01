# Projet 8 : Analyser les ventes en ligne d'une librairie

> **Projet de formation** (parcours Data Analyst, OpenClassrooms). L'entreprise, Lapage, et la situation sont fictives.

<table>
<tr>
<td width="33%" align="center"><h3>12,0 M€</h3>de chiffre d'affaires</td>
<td width="33%" align="center"><h3>7,4 %</h3>réalisés avec 4 clients</td>
<td width="33%" align="center"><h3>687 534</h3>lignes de vente analysées</td>
</tr>
</table>

## Le problème de gestion

Lapage a ouvert un site de vente en ligne il y a deux ans. Son comité de direction veut savoir où se fait le chiffre d'affaires, de quels clients il dépend et où agir.

## Ce que j'ai fait

- Contrôle et rapprochement de trois fichiers : ventes, clients, produits (687 534 lignes de vente).
- Suivi du chiffre d'affaires par mois et par catégorie, avec moyennes mobiles.
- Mesure de la concentration du chiffre d'affaires (courbe de Lorenz, indice de Gini).
- Tests statistiques sur le lien entre l'âge, le genre et les achats.
- Présentation au comité de direction, pour un public non technique.

## Résultat

- 12,0 M€ de chiffre d'affaires entre mars 2021 et février 2023.
- 4 clients, probablement professionnels, pèsent 7,4 % du chiffre d'affaires : une dépendance à surveiller.
- Le panier moyen baisse nettement avec l'âge (corrélation de -0,70), alors que les clients plus âgés achètent un peu plus souvent.
- Recommandations : une offre dédiée aux clients professionnels et des actions de fidélisation par profil.

**Limites.** 2021 commence en mars et 2023 s'arrête en février : les totaux annuels ne se comparent pas directement.

## Aperçu

<img src="./img1.png" alt="Chiffre d'affaires journalier et moyennes mobiles" width="800" />

*Chiffre d'affaires journalier et moyennes mobiles*

<details>
<summary>Voir les autres visuels</summary>

<img src="./img2.png" alt="Concentration du chiffre d'affaires par client" width="800" />

*Concentration du chiffre d'affaires par client*

</details>

## Outils

Python (Pandas, NumPy, SciPy, Matplotlib, Seaborn), PowerPoint.

## Livrables

- [Notebook](Bardey_R%C3%A9mi_1_notebook_ipynb_092025.ipynb)
- [Présentation (PDF)](Bardey_R%C3%A9mi_2_support_092025.pdf)
- [Brief fourni (PDF)](Brief%2Bde%2Bl_analyse.pdf)
- [Demande complémentaire fournie (PDF)](conversation%2Bavec%2BJulie%2B.pdf)

---

[← Projet 7](../07-evolution-profils-sociodemographiques/README.md) · [Accueil](../../README.md) · [Projet 9 →](../09-etude-eau-potable/README.md)
