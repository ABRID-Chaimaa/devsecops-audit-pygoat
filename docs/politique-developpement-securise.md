# Politique de développement sécurisé

| | |
| --- | --- |
| **Périmètre** | Dépôt `devsecops-audit-pygoat` et sa chaîne de construction et de livraison |
| **Version** | 1.0 |
| **Date** | 30 novembre 2026 |
| **Responsable** | ABRID Chaimaa |
| **Référentiels** | NIST SSDF (SP 800-218) — ISO/IEC 27001:2022, contrôles 8.25 à 8.31 |

## 1. Objet

Cette politique définit les règles de sécurité applicables tout au long du cycle de vie du
développement logiciel. Elle répond au contrôle ISO/IEC 27001:2022 8.25 (cycle de vie de
développement sécurisé) et au groupe de pratiques « Prepare the Organization » du NIST SSDF.

## 2. Rôles et responsabilités

| Rôle | Responsabilité | Titulaire |
| --- | --- | --- |
| Responsable du dépôt | Décide des remédiations, arbitre les risques acceptés, administre les droits | ABRID Chaimaa |
| Relecteur | Valide toute modification avant fusion | Désigné dans `CODEOWNERS` |
| Contributeur | Applique les règles de codage et corrige les écarts détectés | Toute personne contribuant |

Aucune personne ne peut valider sa propre modification.

## 3. Exigences de sécurité applicables

Toute évolution du code respecte les exigences suivantes.

**Aucun secret dans le code source.** Clés, mots de passe et jetons sont fournis par
variables d'environnement ou par le coffre de secrets de la forge. La détection est
automatisée et bloquante.

**Aucune dépendance présentant une vulnérabilité critique corrigeable** n'est introduite
sciemment. Les composants existants font l'objet du registre des risques acceptés.

**Les composants tiers sont appelés par identifiant immuable.** Les actions de la chaîne
sont épinglées par empreinte de commit, jamais par étiquette.

**Le principe du moindre privilège s'applique** aux jetons de la chaîne comme aux comptes
d'exécution des conteneurs, qui ne s'exécutent pas en root.

## 4. Règles de codage sécurisé

Les règles appliquées sont celles des jeux `p/python`, `p/django` et `p/secrets` de
l'analyseur statique, qui couvrent notamment :

- l'absence d'injection SQL, de commande et de chemin ;
- l'absence d'évaluation dynamique de données contrôlées par l'utilisateur ;
- l'absence de désérialisation de données non fiables ;
- l'usage d'algorithmes de hachage robustes, hors MD5 et SHA-1 ;
- la présence d'un jeton anti-CSRF sur tout formulaire ;
- la désactivation du mode debug hors environnement de développement.

Ces règles sont vérifiées automatiquement à chaque modification.

## 5. Contrôles intégrés à la chaîne

| Phase | Contrôle | Outil | Blocage |
| --- | --- | --- | --- |
| Code | Détection de secrets | Gitleaks | Oui |
| Code | Analyse statique | Semgrep | Oui |
| Build | Analyse des dépendances | Trivy | Oui |
| Build | Inventaire des composants (SBOM) | Trivy | Non, production d'un livrable |
| Release | Configuration d'infrastructure | Trivy config | Oui |
| Release | Analyse de l'image conteneur | Trivy image | Oui |
| Test | Analyse dynamique | OWASP ZAP | Non, rapport |
| Transverse | Posture du dépôt | OpenSSF Scorecard | Non, indicateur |

Les contrôles marqués comme bloquants sont déclarés obligatoires dans la règle de protection
de la branche `main`.

## 6. Gestion des modifications

Toute modification suit le même circuit : branche dédiée, proposition de modification
décrivant l'écart traité et le référentiel concerné, exécution des contrôles, revue par un
tiers, puis fusion. Le push direct sur `main` est interdit.

Toute dérogation à ce circuit est tracée et justifiée.

## 7. Traitement des vulnérabilités

Les délais de correction et le canal de signalement figurent dans `SECURITY.md`.

Une vulnérabilité non corrigée est inscrite au registre des risques acceptés, avec sa
justification, son niveau de risque résiduel et la personne qui a pris la décision.

## 8. Mesure et revue

La conformité est mesurée par deux indicateurs : la grille d'audit interne, notée selon
l'échelle de véracité à quatre niveaux, et le score OpenSSF Scorecard, calculé
automatiquement à chaque modification de la branche principale.

Cette politique est revue à chaque audit, et au minimum une fois par an.
