# Projet 2 : Interroger un portefeuille de contrats d'assurance avec SQL

> **Projet de formation** (parcours Data Analyst, OpenClassrooms). L'entreprise et la situation sont fictives. Les données ont été fournies pour l'exercice.

<table>
<tr>
<td width="33%" align="center"><h3>30 335</h3>contrats en base</td>
<td width="33%" align="center"><h3>19,33 €</h3>cotisation mensuelle moyenne</td>
<td width="33%" align="center"><h3>36,40 €</h3>cotisation moyenne à Paris</td>
</tr>
</table>

## Le problème de gestion

Un assureur habitation dispose de ses contrats et d'un référentiel géographique dans deux fichiers séparés. Il ne peut pas répondre facilement à des questions de pilotage : où sont les contrats, à quel prix moyen, avec quelle formule ?

## Ce que j'ai fait

- Contrôle des deux fichiers : valeurs manquantes, formats, codes ambigus.
- Rédaction du dictionnaire de données et du schéma relationnel.
- Création de la base SQLite et import des données.
- Écriture des requêtes SQL qui répondent aux 12 questions posées, avec un document de méthode.

## Résultat

- Une base de 30 335 contrats reliés à leur commune, leur département et leur région.
- Cotisation mensuelle moyenne : 19,33 €. Paris est le département où elle est la plus élevée, avec 36,40 €.
- L'Île-de-France regroupe 14 177 contrats.
- Un piège évité : filtrer le département 71 sur le début du code postal renvoyait aussi des communes d'Ardèche. Je suis passé par le référentiel géographique.

**Limites.** 9 contrats n'ont pas de région rattachée, faute de correspondance dans le référentiel.

## Aperçu

<img src="./img1.png" alt="Schéma relationnel" width="800" />

*Schéma relationnel*

## Outils

SQL (SQLite), SQL Power Architect, Google Sheets, PowerPoint.

## Livrables

- [Requêtes SQL (PDF)](Bardey_Remi_2_liste_032025.pdf)
- [Document technique (PDF)](Bardey_Remi_1_document%20technique_032025.pdf)
- [Méthodologie (PDF)](Bardey_Remi_3_methodologie_032025.pdf)
- [Données](donn%C3%A9es%20P2/)

---

[← Projet 1](../01-analyse-ventes-ecommerce/README.md) · [Accueil](../../README.md) · [Projet 3 →](../03-etude-sante-publique-python/README.md)
