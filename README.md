# 📊 Dashboard Santé - Analyse des Données de Santé en Côte d'Ivoire

## 📋 Description du Projet
Ce projet consiste en la création d'un **Dashboard Interactif de Gestion de la Santé** conçu pour analyser, suivre et optimiser les indicateurs clés de performance (KPI) liés aux patients, aux coûts de traitement et à la couverture d'assurance.

Ce tableau de bord offre une vue d'ensemble consolidée permettant aux décideurs du secteur médical ou aux analystes de données de comprendre la répartition géographique des coûts, l'impact du statut d'assurance sur la prise en charge, ainsi que le comportement des dépenses par type de consultation et par diagnostic.

---

## 📸 Aperçu du Dashboard

![Dashboard Santé](image%20dashboard%20sante.jpg)

---

## 🔑 Indicateurs Clés de Performance (KPIs) Analysés

Le dashboard met en évidence quatre métriques fondamentales en tête de page :
* **Nombre de Patients :** `1 500` patients enregistrés au total.
* **Coût Total des Traitements :** `193 109 121,52 FCFA` injectés dans le système de soins.
* **Coût Moyen par Patient :** `128 739,41 FCFA`.
* **Âge Moyen des Patients :** `46 ans`.

---

## 📈 Fonctionnalités & Visualisations

### 1. Filtrage Dynamique et Interactif (Slicers)
Le panneau latéral gauche permet de segmenter l'ensemble des données selon plusieurs dimensions critiques :
* **Année** & **Consultation_date** (Analyse temporelle)
* **Région** (San Pedro, Yamoussoukro, Abidjan, Korhogo, Bouaké)
* **Gender** (Masculin / Féminin)
* **Diagnosis** (Pathologies spécifiques)
* **Insurance_status** (Assuré / Non Assuré)

### 2. Analyse Démographique et Répartition des Coûts
* **Répartition par Genre :** Un graphique de type jauge (Gauge Chart) montre la répartition sur la base des `1 500` patients, croisée avec les coûts associés :
    * **Féminin :** `98 859 853,32 FCFA` (Treatment Cost)
    * **Masculin :** `94 249 268,20 FCFA` (Treatment Cost)
* **Dépenses par Type de Consultation :** Un graphique à barres montre que les consultations d'**Urgence** génèrent le coût le plus élevé (`49,43M FCFA`), suivies de près par la **Routine** (`48,56M FCFA`), la **Téléconsultation** (`47,77M FCFA`) et le **Suivi** (`47,36M FCFA`).

### 3. Matrice de Couverture d'Assurance
Un tableau croisé dynamique segmente le nombre de consultations par type et statut d'assurance :
* **Équilibre global :** `746` patients assurés contre `754` non assurés.
* Les urgences comptabilisent le volume le plus important (`391` consultations).

### 4. Analyse Géographique et Pathologique
* **Treatment Cost par Région :** Un graphique en courbes met en évidence les disparités régionales. **San Pedro** enregistre le coût de traitement le plus élevé (`~41M FCFA`), suivi par **Yamoussoukro**, **Abidjan**, **Korhogo**, et enfin **Bouaké** avec le coût le plus bas (`~37M FCFA`).
* **Treatment Cost par Diagnosis & Insurance Status :** Un graphique à barres groupées compare l'impact du statut d'assurance (`Assuré` vs `Non Assuré`) sur les coûts pour diverses pathologies courantes : *Tuberculose, Diabète, Hypertension, COVID-19, Paludisme, Anémie, Asthme, Fièvre Typhoïde*.

---

## 🛠️ Technologies et Outils Utilisés
* **Outil de Restitution :** Power BI / Excel Advanced (Dashboard Design)
* **Langages de Requêtage (Recommandé pour le backend) :** SQL / Python (Pandas) pour le nettoyage et la préparation de la table source.
* **Modélisation :** Calculs de mesures et colonnes calculées (DAX / Formules avancées).

---

## 🚀 Comment Utiliser ce Repository
1.  **Cloner le projet :**
    ```bash
    git clone https://github.com/votre-utilisateur/dashboard-sante.git
    ```
2.  **Placer l'image :** Assurez-vous que le fichier `image dashboard sante.jpg` est placé à la racine de votre projet ou dans un dossier d'assets pour qu'il s'affiche correctement sur votre profil GitHub.
3.  **Consulter les données :** Ouvrir le fichier de données sources (si disponible) ou importer le template pour vos propres analyses de santé.

---

## ✍️ Auteur
* **Adingrakoffi95@gmail.com / ** - *Traceability Assistant & Data Analyst* - [Votre LinkedIn](www.linkedin.com/in/koffi-adingra) | [Votre GitHub](https://github.com/adingrakoffi)
