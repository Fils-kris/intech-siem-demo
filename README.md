# INTECH SIEM

**Plateforme de cybersécurité pour les PME**

[**Essayer la démo**](https://fils-kris.github.io/intech-siem-demo/) · [Portfolio](https://portfolio-kris-memiaghe.onrender.com)

![INTECH SIEM](screenshots/siem.webp)

## Le besoin

Une PME reçoit des alertes de sécurité sans équipe dédiée pour les lire. Il lui faut un outil qui dise quoi traiter en premier.

## Fonctionnalités

- Collecte des alertes d'un réseau segmenté
- Moteur qui note le risque de chaque alerte
- Réponses : isoler une machine, bloquer une adresse IP
- Tableau de bord des alertes et de l'état des machines

## Contexte

Projet de fin d'études.

## Architecture du projet complet

```mermaid
flowchart LR
  W[Wazuh] --> A[API Node.js / Express]
  A <--> I[Analyse FastAPI / scikit-learn]
  A --> D[(PostgreSQL)]
  A --> U[Tableau de bord React]
  A --> F[pfSense : blocage]
```

**Technologies :** Wazuh, pfSense, OpenVPN, React, Node.js, Express, PostgreSQL, Python, FastAPI, scikit-learn.

## Ce que contient ce dépôt

La version de démonstration de l'interface, déjà compilée. L'interface est réelle, les événements sont fictifs et aucune machine n'est connectée. À ouvrir de préférence sur ordinateur.

Le code source est dans le dépôt [intech-siem](https://github.com/Fils-kris/intech-siem). Ce dépôt ne contient ni base de données, ni clé, ni donnée d'utilisateur.

## Lancer en local

Avec Node.js installé :

```bash
git clone https://github.com/Fils-kris/intech-siem-demo.git
cd intech-siem-demo
npx serve .
```

## Droits

Contenu présenté à titre de démonstration. Tous droits réservés à ses auteurs.
