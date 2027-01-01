# Projet 6 : Piloter les coûts et les retards d'un portefeuille de projets

> **Projet de formation** (parcours Data Analyst, OpenClassrooms). L'entreprise, Sanitoral, et la mission sont fictives.

<table>
<tr>
<td width="33%" align="center"><h3>60 M€</h3>de coûts réels, pour 56 M€ prévus</td>
<td width="33%" align="center"><h3>102</h3>projets en alerte</td>
<td width="33%" align="center"><h3>15 %</h3>d'écart déclenche l'alerte</td>
</tr>
</table>

## Le problème de gestion

Sanitoral mène des projets informatiques et marketing dans quatre régions du monde. Les directeurs ont beaucoup de données, mais aucune vue commune pour repérer les projets qui dépassent leur budget ou leur délai.

## Ce que j'ai fait

- Préparation des données avec Power Query, pour une mise à jour sans retouche manuelle du fichier source.
- Modèle de données et mesures DAX qui comparent le prévu et le réel sur trois axes : coûts, délais, livrables.
- Alerte dès que l'écart atteint 15 % sur l'un des trois axes.
- Accès adapté à trois niveaux : direction générale, région, pays.
- Deux pages : une synthèse avec carte et jauges, et un suivi détaillé avec diagramme de Gantt.

## Résultat

- Un tableau de bord qui montre 60 M€ de coûts réels pour 56 M€ prévus.
- 102 projets en alerte sur au moins un indicateur, pour 471 phases concernées.
- Les coûts sont la première cause d'alerte : 214 phases, contre 159 pour les délais et 98 pour les livrables.

## Aperçu

<img src="./1.png" alt="Synthèse : coûts, délais, livrables et alertes" width="800" />

*Synthèse : coûts, délais, livrables et alertes*

<details>
<summary>Voir les autres visuels</summary>

<img src="./2.png" alt="Suivi détaillé et diagramme de Gantt" width="800" />

*Suivi détaillé et diagramme de Gantt*

</details>

## Outils

Power BI (DAX, rôles d'accès, visuel Gantt), Power Query.

## Livrables

- [Tableau de bord (Power BI)](Bardey_Remi_1_tableau_de_bord_072025.pbix)
- [Note de cadrage fournie (PDF)](Note%2Bde%2Bcadrage%2BSanitoral.pdf)
- [Procédure de création et de mise à jour (PDF)](../12-AeroWorld/Proc%C3%A9dure_de_cr%C3%A9ation_d%27un_graphique_d%27analyse_data.pdf)

---

[← Projet 5](../05-optimiser-gestion-donnees-boutique-python/README.md) · [Accueil](../../README.md) · [Projet 7 →](../07-evolution-profils-sociodemographiques/README.md)
