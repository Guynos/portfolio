# Projet 11 : Détecter les faux billets avec le machine learning

> **Projet de formation** (parcours Data Analyst, OpenClassrooms). L'organisme, l'ONCFM, et la mission sont fictifs.

<table>
<tr>
<td width="33%" align="center"><h3>1 500</h3>billets analysés</td>
<td width="33%" align="center"><h3>4</h3>modèles comparés</td>
<td width="33%" align="center"><h3>297 / 300</h3>billets bien classés</td>
</tr>
</table>

## Le problème de gestion

L'ONCFM veut repérer les faux billets à partir de leurs dimensions. L'erreur la plus coûteuse est un faux billet accepté comme vrai : le choix du modèle doit en tenir compte.

## Ce que j'ai fait

- Analyse de 1 500 billets (1 000 vrais, 500 faux) décrits par six mesures.
- Estimation des 37 valeurs manquantes par régression linéaire.
- Comparaison de quatre modèles : régression logistique, KNN, Random Forest et K-means.
- Choix du modèle selon le nombre de faux billets acceptés, et pas seulement le taux de réussite.
- Notebook de prédiction qui lit un fichier CSV et exporte le résultat avec une probabilité.

## Résultat

- Modèle retenu : la régression logistique, avec 297 billets bien classés sur 300 billets de test.
- 2 faux billets sur 100 sont acceptés à tort et 1 vrai billet sur 200 est rejeté.
- Le Random Forest fait les mêmes scores. J'ai préféré la régression logistique, plus simple à expliquer et dont le seuil se règle selon le risque accepté.

## Aperçu

<img src="./img1.png" alt="Dimensions des vrais et des faux billets" width="800" />

*Dimensions des vrais et des faux billets*

<details>
<summary>Voir les autres visuels</summary>

<img src="./img2.png" alt="Mesures avant et après standardisation" width="800" />

*Mesures avant et après standardisation*

<img src="./img3.png" alt="Comparaison des quatre modèles" width="800" />

*Comparaison des quatre modèles*

</details>

## Outils

Python (Pandas, scikit-learn, statsmodels, SciPy, Joblib, Matplotlib, Seaborn), PowerPoint.

## Livrables

- [Notebook d'analyse](Bardey_R%C3%A9mi_1_Notebook_analyse_012026.ipynb)
- [Notebook de prédiction](Bardey_R%C3%A9mi_2_Notebook_script_012026.ipynb)
- [Présentation (PDF)](Bardey_R%C3%A9mi_3_pr%C3%A9sentation_012026.pdf)
- [Cahier des charges fourni (PDF)](Cahier%2Bdes%2Bcharges%2Bd%C3%A9tection%2Bfaux%2Bbillets_P12_DAS.pdf)

---

[← Projet 10](../10-etude-marche-python/README.md) · [Accueil](../../README.md) · [Projet 12 →](../12-AeroWorld/README.md)
