# Rendu — Séance 8

**Nom et prénom :** HODIA Essotom
**Identifiant GitHub :** H4FullStackDev 
**Date de soumission :** 07/07/2026

## Résumé de la séance

Au cours de cette séance, j'ai séparé la logique métier du DAG Airflow dans un module Python indépendant afin de faciliter les tests unitaires. J'ai exécuté les tests avec Pytest et automatisé leur exécution à l'aide d'un pipeline CI/CD GitHub Actions. Enfin, j'ai démontré qu'un test en échec bloque automatiquement le déploiement et qu'après correction, le pipeline s'exécute entièrement avec succès.

## Étapes principales

1. Séparation de la logique métier (`anfa_logic.py`) du DAG Airflow.
2. Exécution et validation des 5 tests unitaires avec **Pytest**.
3. Vérification de la qualité du code avec **Flake8**.
4. Mise en place du workflow GitHub Actions exécutant automatiquement le lint, les tests et un déploiement simulé.
5. Introduction d'un bug volontaire afin d'observer l'échec du pipeline.
6. Correction du bug puis validation du pipeline avec succès.

## Captures d'écran

### Workflow réussi (2 jobs)

![CI succès](captures/ci-succes.png)

### Job en échec, déploiement non exécuté

![CI échec](captures/ci-echec.png)

## Réflexion personnelle

Cette séance m'a montré l'intérêt d'intégrer des tests automatiques avant chaque déploiement. Un pipeline comme celui-ci aurait permis d'éviter l'incident de Mawuli, car le bug aurait été détecté immédiatement par les tests unitaires et le déploiement aurait été bloqué. Le mot-clé `needs:` garantit que le job de déploiement ne peut démarrer que si le job de validation s'est terminé avec succès, ce qui ajoute une sécurité importante dans le processus de livraison.

## Difficultés rencontrées

Aucune difficulté majeure. La mise en œuvre des tests et du workflow GitHub Actions s'est déroulée correctement. Les différentes étapes du pipeline ont permis de comprendre le rôle de l'intégration continue dans la prévention des erreurs avant le déploiement.