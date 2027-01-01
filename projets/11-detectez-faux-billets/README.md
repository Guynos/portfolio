Projet 11 : ONCFM — Détection automatique de faux billets (Machine Learning)

📋 Scénario  
Votre entreprise a décroché un contrat avec l’ONCFM (Organisation nationale de lutte contre le faux-monnayage).  
L’objectif est de fournir une solution de machine learning qui, à partir des mesures d’un billet scanné, prédit automatiquement s’il est **vrai** ou **faux**. 

🎯 Objectifs  
- Réaliser une analyse descriptive du dataset (répartition des dimensions, proportion vrais/faux).  
- Construire un algorithme utilisant 6 variables géométriques (length, height_left, height_right, margin_up, margin_low, diagonal).  
- Tester et comparer 4 modèles recommandés : **Régression logistique**, **K-Means** (centroïdes), **KNN**, **Random Forest**.   
- Évaluer avec une **matrice de confusion** (faux positifs / faux négatifs) et choisir le modèle final en priorisant la détection des faux billets.  
- Livrer un **script** de prédiction utilisable : entrée par valeurs unitaires ou par fichier CSV (type `billets_production.csv`), sortie binaire.  
- Présenter la démarche et les résultats dans un support. 

🔧 Outils utilisés  
- Python : préparation des données, entraînement et évaluation des modèles.   
- Notebook : analyse descriptive + comparaison des algorithmes.   
- Script Python : application “production” de prédiction (valeurs ou CSV → vrai/faux).  
- PowerPoint (ou équivalent) : restitution des traitements, résultats, choix du modèle et démonstration du script. 

🎓 Compétences acquises  
- Réaliser une analyse descriptive et contrôler la qualité d’un dataset.  
- Mettre en concurrence plusieurs modèles de classification (supervisés et non supervisé).  
- Interpréter une matrice de confusion (FP/FN) selon un critère métier.  
- Industrialiser une prédiction via un script (entrée CSV / valeurs, sortie binaire).  
- Présenter des résultats de data science à un public métier. 

<img src="./img1.png" width="800px" />
<img src="./img2.png" width="800px" />
<img src="./img3.png" width="800px" />