# Projet 7 : Automatiser le calcul de l'index égalité femmes-hommes

> **Projet de formation** (parcours Data Analyst, OpenClassrooms). Le cabinet et ses salariés sont fictifs.

<table>
<tr>
<td width="33%" align="center"><h3>256</h3>salariés</td>
<td width="33%" align="center"><h3>5</h3>indicateurs calculés</td>
<td width="33%" align="center"><h3>1,6 %</h3>d'écart de rémunération</td>
</tr>
</table>

## Le problème de gestion

Un cabinet de conseil de 256 salariés doit publier chaque année son index d'égalité professionnelle. Le calcul part de plusieurs fichiers RH qui contiennent des données personnelles.

## Ce que j'ai fait

- Construction d'un workflow KNIME qui importe, contrôle et réunit trois fichiers RH.
- Pseudonymisation des salariés et suppression des données inutiles, pour respecter le RGPD.
- Calcul des cinq indicateurs de l'index et création automatique des graphiques.
- Présentation des écarts et des actions à mener.

## Résultat

- Un calcul rejouable d'une année sur l'autre, des fichiers RH jusqu'aux graphiques.
- Écart de rémunération de 1,6 % en faveur des hommes, soit 38 points sur 40.
- 3 femmes parmi les 10 plus hautes rémunérations, soit 5 points sur 10.
- Taux de promotion proches : 18,03 % des femmes et 16,92 % des hommes.
- Recommandations : suivre la répartition des augmentations et la place des femmes dans les plus hauts salaires.

**Limites.** Faute de catégories professionnelles dans les données, tous les salariés sont traités comme un seul groupe.

## Aperçu

<img src="./img1.png" alt="Workflow KNIME : de l'import à l'export anonymisé" width="800" />

*Workflow KNIME : de l'import à l'export anonymisé*

## Outils

KNIME, PowerPoint.

## Livrables

- [Workflow KNIME](Bardey_Remi_1_workflow_KNIME_082025.knwf)
- [Présentation (PDF)](Bardey_Remi_3_Pr%C3%A9sentation_082025.pdf)

---

[← Projet 6](../06-tableau-bord-dynamique-power-bi/README.md) · [Accueil](../../README.md) · [Projet 8 →](../08%20-%20Analyse%20des%20ventes%20d%27une%20librairie/README.md)
