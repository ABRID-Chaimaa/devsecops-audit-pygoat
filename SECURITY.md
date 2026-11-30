# Politique de sécurité

Ce dépôt héberge une application volontairement vulnérable (OWASP PyGoat), utilisée comme
objet d'étude pour un audit de conformité d'une chaîne DevSecOps. Les vulnérabilités de
l'application elle-même sont intentionnelles et documentées : elles ne font pas l'objet de
correctifs. En revanche, toute faiblesse de la **chaîne de construction et de livraison**
doit être signalée.

## Signaler une vulnérabilité

N'ouvrez pas d'issue publique.

Utilisez l'onglet **Security → Report a vulnerability** du dépôt, qui ouvre un canal de
signalement privé entre vous et les responsables.

Merci d'indiquer : le composant concerné, les étapes de reproduction, l'impact estimé et,
si possible, une proposition de correction.

## Délais de traitement

| Gravité | Accusé de réception | Correction cible |
| --- | --- | --- |
| Critique | 48 heures | 7 jours |
| Élevée | 72 heures | 30 jours |
| Moyenne | 5 jours ouvrés | Prochaine version |
| Faible | 5 jours ouvrés | Selon planification |

La gravité est évaluée selon le score CVSS v3.1 du composant concerné, pondéré par
l'exposition réelle dans la chaîne.

## Périmètre

**Dans le périmètre** : les fichiers de workflow, la configuration du conteneur, la gestion
des secrets, les droits d'accès au dépôt, les dépendances de la chaîne d'outils.

**Hors périmètre** : les vulnérabilités applicatives de PyGoat, qui constituent la raison
d'être du projet.

## Versions supportées

Seule la branche `main` reçoit des correctifs.

## Responsabilités

Le traitement des signalements et la décision de correction relèvent des personnes
désignées dans le fichier `CODEOWNERS`.
