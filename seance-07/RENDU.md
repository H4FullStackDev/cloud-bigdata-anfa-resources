# Rendu — Séance 7

**Nom et prénom :** HODIA Essotom  
**Identifiant GitHub :** H4FullStackDev  
**Date de soumission :** 06/07/2026

## Résumé de la séance

Au cours de cette séance, j'ai déployé un cluster Kafka composé de trois brokers en mode KRaft avec Kafka UI pour son administration. J'ai ensuite créé un topic partitionné, produit et consommé des messages avec Python, simulé une flotte de 100 bus envoyant leurs positions en continu et vérifié la tolérance aux pannes du cluster. Enfin, j'ai utilisé Spark Structured Streaming pour consommer le flux Kafka, réaliser des agrégations temporelles et enregistrer les résultats dans MinIO.

## Étapes principales

1. Déploiement du cluster Kafka (3 brokers, mode KRaft) avec Kafka UI.
2. Création du topic `anfa-positions-bus` avec 3 partitions et un facteur de réplication de 3.
3. Utilisation d'un producer et d'un consumer Python pour comprendre le fonctionnement de Kafka.
4. Simulation d'une flotte de 100 bus publiant leurs positions GPS en continu.
5. Validation de la tolérance aux pannes en arrêtant un broker puis en observant la continuité du service.
6. Consommation du flux avec Spark Structured Streaming, agrégation des données par fenêtre de temps et stockage des résultats dans MinIO.

## Captures d'écran

### 3 brokers actifs dans Kafka UI
![Brokers actifs](captures/kafka-ui-brokers.png)

### Débit de messages en augmentation
![Débit messages](captures/kafka-ui-debit.png)

### Cluster avec 2 brokers sur 3 (après arrêt volontaire)
![2 brokers sur 3](captures/kafka-ui-2-brokers.png)

### Micro-batchs affichés en console par Spark
![Console Spark Streaming](captures/spark-streaming-console.png)

### Résultats agrégés dans MinIO
![MinIO agregats](captures/minio-agregats.png)

## Réflexion personnelle

Kafka et Spark Structured Streaming sont particulièrement adaptés aux applications nécessitant un traitement des données en temps réel, comme le suivi de véhicules, les systèmes de surveillance, les plateformes financières ou les objets connectés. Contrairement au pipeline batch utilisant Airflow et Spark, qui traite les données de manière planifiée, cette architecture permet d'obtenir des résultats quasi instantanément. La réplication sur trois brokers m'a montré qu'un cluster Kafka peut continuer à fonctionner même lorsqu'un broker devient indisponible, sans perte de données ni interruption du flux, grâce au basculement automatique du leadership des partitions.

## Réponses aux exercices d'application

À compléter selon les exercices demandés par l'enseignant.

## Difficultés rencontrées

Lors de la séance, l'interface Kafka UI n'était pas accessible via `http://localhost:8085` sous Windows. Le problème a été résolu en utilisant `http://127.0.0.1:8085`. Les autres étapes se sont déroulées conformément au TP.