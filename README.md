# 📊 Projet de prédiction du risque de crédit — BANCAM

## 📌 Contexte
BANCAM est une banque fictive camerounaise souhaitant anticiper le **risque de défaut de remboursement** de ses clients.  
L’objectif de ce projet est de mettre en place un **modèle de scoring crédit** afin de prédire si un client est susceptible de ne pas rembourser son prêt.

---

## 📂 Structure du dataset
- **Taille :** 2000 lignes × 13 colonnes  
- **Variable cible :** `defaut_remboursement` (booléen)  
- **Variables :**
  - **Textuelles :** 5 (ex. situation_familiale, niveau_etude, statut_emploi…)
  - **Numériques :** 7 (4 entières, 3 flottantes)
  - **Booléenne :** 1 (retard_paiement_30j)
- **Valeurs manquantes :** 100 valeurs réparties dans :
  - `revenu_mensuel`
  - `niveau_etude`
  - `anciennete_emploi`
  - `score_interne`

---

## 🔍 Analyse exploratoire

### **Univariée**
- Majorité des clients : **31 à 56 ans**
- Principalement **mariés** ou **célibataires**
- Niveau d'étude : **secondaire** dominant
- Type d’emploi : **salarié**
- Type de crédit : **consommation**
- La plupart remboursent correctement

### **Bivariée** (Hypothèses testées et validées)
1. Le revenu impacte la capacité à rembourser ✅
2. Un retard de paiement de 30 jours augmente le risque de défaut ✅
3. Le statut d’emploi influence la capacité à rembourser ✅

---

## ⚙️ Préparation des données
- **Encodage** des variables catégorielles via un dictionnaire de mapping
- **Imputation** : suppression des lignes avec valeurs manquantes
- **Séparation** des données : `train_test_split` (80% train, 20% test)
- **Normalisation** et **sélection de variables** via un pipeline

---

## 🤖 Modélisation
Modèles testés :
- RandomForestClassifier 🌲
- AdaBoostClassifier ⚡
- SVC (Support Vector Machine)
- KNeighborsClassifier
- LogisticRegression (class_weight = 'balanced')

📈 **Meilleur modèle :** **Régression Logistique**  
➡ Bon compromis entre précision et interprétabilité

---

## 📊 Métriques utilisées
- **Matrice de confusion**
- **Classification report** (précision, rappel, F1-score)
- **Courbes d’apprentissage** (Learning Curves)

---

## 🚀 Exemple de prédiction
```python
exemple = pd.DataFrame([{
    'age': 54,
    'revenu_mensuel': 335371,
    'anciennete_emploi': 100,
    'statut_emploi': 2,
    'situation_familiale': 1,
    'niveau_etude': 0,
    'montant_credit': 733098,
    'duree_credit': 36,
    'score_interne': 48,
    'retard_paiement_30j': 1,
    'type_contrat': 2
}])

prediction = LR.predict(exemple)
proba = LR.predict_proba(exemple)
print("Prédiction :", prediction[0])
print("Probabilités :", proba[0])
