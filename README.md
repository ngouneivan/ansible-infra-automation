# 🚀 Automatisation d'Infrastructure Linux avec Ansible

Ce projet de lab démontre la mise en place d'une infrastructure complète sur Ubuntu via **Ansible**, déployée sur un environnement virtualisé **VMware Workstation**.

## 🏗️ Architecture du Projet
L'infrastructure se compose de 4 serveurs :
- **Ansible Controller** : Nœud de contrôle pour la gestion centralisée.
- **Srv-Web** : Serveur Apache2 avec monitoring local.
- **Srv-BDD** : Serveur MariaDB avec gestion des bases et utilisateurs.
- **Srv-FTP** : Serveur de transfert de fichiers ProFTPD.

## 🛠️ Fonctionnalités Clés
- **Déploiement Automatisé** : Installation et configuration d'Apache, MariaDB et ProFTPD sans intervention manuelle.
- **Auto-remédiation** : Script Bash de "Health Check" déployé via Ansible et planifié par **Cron** pour relancer Apache en cas de panne.
- **Sécurité** : Configuration automatisée du firewall **UFW** pour n'ouvrir que les ports nécessaires (80, 21).
- **Idempotence** : Le playbook peut être lancé plusieurs fois sans altérer le système si l'état souhaité est déjà atteint.
- **Traçabilité** : Logging automatisé dans syslog à chaque déploiement.

## 🚀 Comment utiliser ce projet ?
1. Cloner le repository : `git clone https://github.com/VOTRE_NOM/ansible-lab.git`
2. Configurer votre inventaire dans le fichier `hosts`.
3. Lancer le déploiement :
   ```bash
   ansible-playbook -i hosts site.yml