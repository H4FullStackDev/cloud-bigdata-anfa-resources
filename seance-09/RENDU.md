# Rendu — Séance 9

**Nom et prénom :** HODIA Essotom
**Identifiant GitHub :** H4FullStackDev
**Date de soumission :** 09/07/2026

## Résumé de la séance

Au cours de cette séance, j'ai déployé une stack de supervision composée de Prometheus, Grafana, Node Exporter, cAdvisor et d'un exportateur métier dédié à la fraîcheur des données Anfa. J'ai ensuite exploré les métriques avec PromQL, créé un tableau de bord, configuré une alerte et validé son fonctionnement en simulant une panne silencieuse.

## Étapes principales

1. Déploiement de Prometheus, Node Exporter, cAdvisor, Grafana et d'un exportateur métier custom (fraîcheur des données Anfa).
2. Exploration des cibles Prometheus et premières requêtes PromQL.
3. Import du dashboard "Node Exporter Full" et construction d'un panneau custom.
4. Configuration d'une alerte Grafana sur la fraîcheur des données.
5. Simulation d'une panne silencieuse et observation du déclenchement de l'alerte.

## Captures d'écran

### Les 4 cibles Prometheus à l'état UP

![Targets](captures/prometheus-targets.png)

### Dashboard "Node Exporter Full" importé

![Node Exporter Dashboard](captures/grafana-node-exporter.png)

### Alerte à l'état Firing après panne simulée

![Alerte Firing](captures/grafana-alerte-firing.png)

## Réflexion personnelle

Cette séance répond directement à la problématique d'Awa, car elle montre qu'une application peut sembler fonctionner normalement alors que les données qu'elle exploite ne sont plus mises à jour. Les métriques classiques comme le CPU, la mémoire ou l'état des conteneurs indiquent uniquement la santé technique de l'infrastructure. En revanche, la métrique de fraîcheur permet de détecter une panne métier invisible, où les services restent opérationnels mais les données deviennent obsolètes. Cette approche améliore considérablement la capacité à détecter rapidement les incidents ayant un impact réel sur les utilisateurs.

## Difficultés rencontrées

Aucune difficulté majeure. La configuration des différents services et des tableaux de bord s'est déroulée correctement en suivant les différentes étapes du TP.
