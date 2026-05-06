# Objectif de la réunion

L’objectif de cet atelier n’est pas uniquement de définir une équipe cloud, mais de construire un modèle opérationnel permettant :

 * d’accélérer les projets AWS,
 * de sécuriser les usages cloud,
 * d’industrialiser les pratiques,
 * et de clarifier les responsabilités entre les équipes CCOE/DSI et projets.

## Vision claire sur :

* le rôle réel du CCoE,
* son périmètre,
* les responsabilités,
* les interactions avec les équipes projets et CCOE.

## Décisions structurantes :

* modèle organisationnel,
* gouvernance,
* ownership,
* niveau de centralisation,
* priorités court terme.

## Premières actions :

* quick wins,
* roadmap,
* équipes à mobiliser,
* sujets prioritaires.

# Structure de la réunion

| Partie | Sujet                                | 
| ------ | ------------------------------------ | 
| 1      | Alignement & enjeux                  | 
| 2      | Vision cible du CCoE                 | 
| 3      | Gouvernance & Operating Model        | 
| 4      | Organisation, responsabilités & RACI |
| 5      | Roadmap & plan d’action              |


## ALIGNEMENT & ENJEUX

### Objectif

* identifier les douleurs,
* comprendre la maturité,
* détecter les tensions organisationnelles,
* comprendre les attentes réelles.



### identifier les douleurs:

 * où nous en somme aujourd’hui,
 * ce qui fonctionne,
 * ce qui devient difficile à gérer,
 * et ce que nous attendons réellement d’un CCoE.”

# A. Contexte cloud actuel

## Questions

* Combien d’équipes utilisent AWS aujourd’hui ?
* Combien de comptes AWS existent ?
* Les projets cloud sont-ils centralisés ou dispersés ?
* Les équipes sont-elles autonomes ?
* Combien de workloads critiques en production ?

# B. Douleurs actuelles

* Qu’est-ce qui devient difficile aujourd’hui ?
* Où perdons-nous le plus de temps ?
* Où voyons-nous le plus de risques ?
* Quelles sont les principales frustrations des équipes ?

## Faites émerger les sujets suivants :

### Gouvernance

* absence de standards,
* manque de visibilité,
* incohérence entre projets.

### Sécurité

* IAM mal maîtrisé,
* manque de contrôle,
* audit difficile.

### Delivery

* dépendance aux équipes GPS,
* manque d’automatisation.

### FinOps

* absence de tagging,
* pas de responsabilité budgétaire.

### Organisation

* responsabilités floues,
* manque de compétences cloud.

## VISION CIBLE DU CCOE

* le rôle réel du CCoE,
* le niveau de gouvernance souhaité,
* le niveau d’autonomie des équipes.

![alt text](image.png)

“Quel type de CCoE souhaitons-nous construire ?”


| Élément                               | Modèle 1 — CCoE centralisé                                                           | Modèle 2 — CCoE Enablement                                                                     |
| ------------------------------------- | ------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------- |
| **Philosophie**                       | Contrôle centralisé des usages cloud                                                 | Accélération et autonomisation des équipes                                                     |
| **Rôle du CCoE**                      | Valide, contrôle, gouverne, décide                                                   | Construit la plateforme, définit les standards, automatise, accompagne                         |
| **Rôle des équipes projets**          | Dépendantes du CCoE pour les validations et décisions                                | Consomment la plateforme, développent, déploient et exploitent leurs workloads                 |
| **Avantages**                         | • Standardisation forte<br>• Maîtrise sécurité<br>• Cohérence globale                | • Scalable<br>• Adoption rapide<br>• Autonomie des équipes<br>• Accélération des projets       |
| **Risques**                           | • Goulot d’étranglement<br>• Ralentissement des projets<br>• Frustration des équipes | • Nécessite maturité cloud<br>• Nécessite standards solides<br>• Nécessite des Cloud Champions |
| **Scalabilité**                       | Limitée si le CCoE devient un point de passage obligatoire                           | Forte si les standards et l’automatisation sont bien définis                                   |


## les 5 piliers du CCoE

![alt text](image2.png)

## 1. Gouvernance & stratégie

### Questions

* Qui décide des standards ?
* Qui arbitre les priorités cloud ?
* Qui valide les architectures ?
* Existe-t-il déjà des règles cloud ?

## 2. Plateforme Cloud

### Questions

* Qui gère Terraform(IAC) + Gitlab(CICD)?
* Qui provisionne les comptes AWS ?
* Quel niveau de self-service voulez-vous ?

## 3. Sécurité & conformité

### Questions

* Quelle est l’implication du RSSI ?
* Quels contrôles doivent être automatisés ?
* Quelle posture Zero Trust souhaitons-nous ?
* Comment gérer les exceptions ?

## 4. Architecture & fiabilité

### Questions

* Qui définit les patterns cloud ?
* Qui fait la revue et la validaiton d’architecture (Comités PRE-TASC + TASC)?

## 5. Adoption & compétences

### Questions

* Comment former les équipes ?
* Existe-t-il des relais (Cloud Champions) métiers?
* Comment diffuser les bonnes pratiques ?
* Quel niveau de certification des équipes ?


# GOUVERNANCE & OPERATING MODEL 

Clarifier :

* qui fait quoi,
* qui décide,
* qui opère,
* comment les équipes interagissent.

> “Le CCoE ne doit pas devenir une équipe qui fait tout.”

![alt text](image3.png)

# Discussion à animer

# A. Ce qui doit être centralisé

## Généralement :

* gouvernance,
* IAM,
* sécurité,
* Landing Zone,
* réseau,
* observabilité,
* standards,
* guardrails.

---

# B. Ce qui doit être délégué

## Généralement :

* développement applicatif,
* exploitation applicative,
* delivery,
* pipelines projet,
* optimisation workload.

# modèle d’engagement

# Questions

* Comment une équipe projet demande un onboarding cloud ?
* Qui valide ?
* Qui accompagne ?
* Qui supporte ?
* Existe-t-il un workflow standard ?

# Faites émerger le besoin de :

## Processus standardisés

* onboarding,
* création comptes,
* revue sécurité,
* revue architecture,
* support.

---

## ORGANISATION & RACI

![alt text](image4.png)

# Cas 1 — Création compte AWS

## Questions

* Qui demande ?
* Qui valide ?
* Qui provisionne ?
* Qui contrôle sécurité ?

---

# Cas 2 — Validation architecture cloud

## Questions

* Qui valide ?
* Le CCoE bloque-t-il ?
* Comment gérer les exceptions ?

---

# Cas 3 — Dépassement budget cloud

## Questions

* Qui est responsable ?
* Qui surveille ?
* Qui arbitre ?

---

# Cas 4 — Incident sécurité

## Questions

* Qui pilote ?
* Qui escalade ?
* Qui décide ?


# ROADMAP & PLAN D’ACTION


# Phase 1 — Foundations (0–3 mois)

## Priorités

* sponsor exécutif,
* gouvernance,
* équipe cœur,
* IAM,
* tagging,
* standards minimum.

---

# Phase 2 — Industrialisation (3–6 mois)

## Priorités

* Terraform,
* CI/CD,
* onboarding projets,
* dashboards FinOps,
* patterns architecture.

---

# Phase 3 — Scale (6–12 mois)

## Priorités

* self-service,
* Cloud Champions,
* automatisation avancée,
* KPIs,
* optimisation continue.


# 5.2 Questions de clôture

## Gouvernance

* Quels sujets doivent rester centralisés ?

---

## Organisation

* Quel niveau d’autonomie souhaitons-nous donner aux équipes ?

---

## Transformation

* Quel serait pour vous un CCoE réussi dans 12 mois ?

---

## Priorités

* Quels sont les 3 sujets à traiter immédiatement ?
