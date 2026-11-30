# Modèle de menaces de la chaîne DevSecOps

| | |
| --- | --- |
| **Objet** | Chaîne de construction et de livraison du dépôt `devsecops-audit-pygoat` |
| **Méthode** | STRIDE, appliquée aux étapes du cycle de vie |
| **Date** | 30 novembre 2026 |
| **Référentiels** | NIST SSDF PW.1.1 — ISO/IEC 27001:2022 8.27 |

## 1. Périmètre et limites

L'analyse porte sur la **chaîne**, non sur l'application. Les vulnérabilités applicatives
de PyGoat sont intentionnelles et constituent le matériau d'étude ; elles ne sont pas
traitées ici.

## 2. Actifs à protéger

| Actif | Pourquoi il compte |
| --- | --- |
| Code source sur `main` | Ce qui est construit et déployé |
| Jeton d'exécution de la chaîne | Donne des droits sur le dépôt |
| Secrets applicatifs | Donnent accès aux données et aux services |
| Image conteneur produite | Artefact livré en production |
| Rapports de contrôle | Preuves d'audit ; leur altération fausse le jugement |
| Configuration des contrôles | Leur désactivation rend la chaîne aveugle |

## 3. Diagramme de flux, en mots

Un contributeur pousse du code vers une branche. Une proposition de modification déclenche
la chaîne, qui récupère le code, exécute les contrôles, construit l'image, démarre
l'application et la teste. Après revue humaine et contrôles verts, le code entre sur `main`.

Les frontières de confiance se situent à trois endroits : entre le contributeur et le dépôt,
entre le dépôt et les actions tierces exécutées dans la chaîne, et entre la chaîne et les
registres externes dont elle tire ses images et ses paquets.

## 4. Analyse STRIDE

| Menace | Scénario sur cette chaîne | Mesure en place | Risque résiduel |
| --- | --- | --- | --- |
| **S** — Usurpation | Un tiers pousse du code en se faisant passer pour un contributeur | Authentification de la forge, accès restreint, revue obligatoire | Faible. Les commits ne sont pas signés |
| **T** — Altération | Une action tierce est modifiée à son origine et exécute du code arbitraire | Actions épinglées par empreinte, liste blanche d'actions autorisées | Faible |
| **T** — Altération | Le `Dockerfile` tire une image de base modifiée | Image appelée par étiquette, non par empreinte | **Moyen. Non traité** |
| **R** — Répudiation | Une modification est introduite sans trace de son auteur | Historique Git, journaux de la chaîne conservés 90 jours, propositions de modification documentées | Faible |
| **I** — Divulgation | Un secret est publié dans le code ou l'historique | Détection automatisée et bloquante, règles adaptées au contexte applicatif | **Moyen. Les secrets présents dans l'historique ne sont pas révocables sans réécriture** |
| **D** — Déni de service | La chaîne est saturée par des exécutions répétées | Dépôt à accès restreint, approbation requise pour les contributeurs externes | Faible |
| **E** — Élévation de privilèges | Le jeton de la chaîne dispose de droits d'écriture et est détourné | Permissions en lecture seule par défaut, déclarées explicitement | Faible |
| **E** — Élévation de privilèges | Le conteneur s'exécute en root et permet une évasion | Aucune directive `USER` dans le `Dockerfile` | **Élevé avant remédiation** |

## 5. Menaces retenues comme prioritaires

**Secrets exposés dans le code et l'historique.** Quinze secrets détectés, dont la clé de
signature de l'application. Traité pour le code actuel ; l'historique reste porteur, ce qui
est documenté comme risque accepté : la réécriture de l'historique invaliderait les preuves
d'audit déjà collectées.

**Conteneur exécuté avec les privilèges d'administrateur.** Une évasion de conteneur
donnerait les droits sur l'hôte. Traité par l'ajout d'un utilisateur non privilégié.

**Socle technique sans support.** Debian 10 et une version bêta de Python ne reçoivent plus
de correctifs. Non traité : la migration casse l'application, comme l'ont démontré les
propositions automatiques de mise à jour. Inscrit au registre des risques acceptés.

## 6. Limites de cette analyse

Elle porte sur un projet académique à un seul contributeur, sans environnement de
production réel ni données personnelles. Une chaîne d'entreprise exigerait d'étendre
l'analyse aux environnements d'exécution, à la gestion des identités et à la continuité
d'activité.
