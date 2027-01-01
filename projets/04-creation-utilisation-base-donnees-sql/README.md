# Projet 4 : Construire une base de données immobilière

> **Projet de formation** (parcours Data Analyst, OpenClassrooms). L'entreprise, Laplace Immo, est fictive. Les données viennent de sources publiques (DVF, INSEE, data.gouv).

<table>
<tr>
<td width="33%" align="center"><h3>31 377</h3>ventes d'appartements</td>
<td width="33%" align="center"><h3>5</h3>tables reliées</td>
<td width="33%" align="center"><h3>12</h3>requêtes métier</td>
</tr>
</table>

## Le problème de gestion

Laplace Immo, un réseau d'agences, veut mieux estimer le prix de vente des biens. Ses données de transactions doivent d'abord être réunies dans une base fiable et conforme au RGPD.

## Ce que j'ai fait

- Rédaction du dictionnaire de données et d'un schéma relationnel normalisé en 5 tables.
- Exclusion des noms et prénoms dès la création des tables.
- Préparation des fichiers, création de la base SQLite et chargement des données.
- Écriture de 12 requêtes SQL à partir des demandes du directeur général.

## Résultat

- 31 377 ventes d'appartements recensées au 1er semestre 2020, dont 13 995 en Île-de-France.
- Paris est le département le plus cher, avec 12 045 € du m² en moyenne.
- Le nombre de ventes augmente de 3,68 % entre le 1er et le 2e trimestre 2020.
- Un 3 pièces se vend 12,31 % moins cher au m² qu'un 2 pièces.

**Limites.** Certaines valeurs paraissent anormales, comme un appartement de 9,1 m² vendu 9 millions d'euros. Elles tirent les prix moyens au m² vers le haut et seraient à contrôler avant tout modèle de prix.

## Aperçu

<img src="./img1.png" alt="Schéma relationnel" width="800" />

*Schéma relationnel*

<details>
<summary>Voir les autres visuels</summary>

<img src="./img2.png" alt="Ventes d'appartements par région" width="800" />

*Ventes d'appartements par région*

<img src="./img3.png" alt="Écart de prix entre 2 et 3 pièces" width="800" />

*Écart de prix entre 2 et 3 pièces*

</details>

## Outils

SQL (SQLiteStudio), SQL Power Architect, draw.io, Excel, Power Query, PowerPoint.

## Livrables

- [Requêtes SQL (notebook)](DATAImmo.ipynb)
- [Dictionnaire de données (Excel)](Bardey_R%C3%A9mi_1_dictionnaire_de_donn%C3%A9es_062025.xlsx)
- [Présentation (PDF)](Bardey_R%C3%A9mi_2_support_presentation_062025.pptx.pdf)
- [Compte rendu de réunion fourni (PDF)](CR_re%CC%81union.pdf)

---

[← Projet 3](../03-etude-sante-publique-python/README.md) · [Accueil](../../README.md) · [Projet 5 →](../05-optimiser-gestion-donnees-boutique-python/README.md)
