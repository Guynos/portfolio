# Projet 5 : Fiabiliser les ventes, les stocks et les marges d'un marchand de vin

> **Projet de formation** (parcours Data Analyst, OpenClassrooms). L'entreprise, BottleNeck, et la mission sont fictives.

<table>
<tr>
<td width="33%" align="center"><h3>143 680 €</h3>de chiffre d'affaires en ligne</td>
<td width="33%" align="center"><h3>277 350 €</h3>de stock au prix d'achat</td>
<td width="33%" align="center"><h3>714</h3>produits rapprochés</td>
</tr>
</table>

## Le problème de gestion

BottleNeck gère ses stocks et ses prix d'achat dans un ERP, et ses ventes dans son site web. Les deux outils ne communiquent pas. Le dirigeant ne connaît donc ni ses marges par produit, ni l'argent immobilisé dans son stock.

## Ce que j'ai fait

- Nettoyage des fichiers : valeurs négatives, doublons, références manquantes, statuts de stock incohérents.
- Rapprochement de l'ERP et du site web grâce à une table de correspondance.
- Calcul du chiffre d'affaires, de la valeur du stock et du taux de marge par produit.
- Recherche des prix aberrants et analyse des corrélations entre prix, ventes et stock.

## Résultat

- 714 produits rapprochés entre l'ERP et le site web.
- Chiffre d'affaires en ligne d'octobre : 143 680 €, aux prix de vente du site.
- Stock valorisé à 277 350 € au prix d'achat, soit 16 741 unités pour 5 751 vendues dans le mois.
- 80 % du chiffre d'affaires vient de 434 produits sur 714 : les ventes sont peu concentrées.
- Une anomalie de prix détectée : un champagne acheté 77,48 € et affiché 12,65 €.
- Recommandations : contrôler automatiquement les prix et les marges, tenir à jour la table de correspondance, suivre les produits à faible rotation.

**Limites.** Les marges supposent que les prix du site sont TTC avec une TVA à 20 %. Les valeurs négatives ont été traitées comme des erreurs de signe.

## Aperçu

<img src="./img1.png" alt="Chiffre d'affaires et 20 premiers articles" width="800" />

*Chiffre d'affaires et 20 premiers articles*

## Outils

Python (Pandas, NumPy, Matplotlib, Seaborn, Plotly), PowerPoint.

## Livrables

- [Notebook](Bardey_Remi_1_notebook_062025.ipynb)
- [Présentation (PDF)](Bardey_R%C3%A9mi_2_presentation_062025.pptx.pdf)

---

[← Projet 4](../04-creation-utilisation-base-donnees-sql/README.md) · [Accueil](../../README.md) · [Projet 6 →](../06-tableau-bord-dynamique-power-bi/README.md)
