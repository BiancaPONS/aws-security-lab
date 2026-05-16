# AWS Security Lab

## Objectif :
*Créer et sécuriser une infrastructure cloud AWS avec gestion des accès IAM, 
stockage privé S3, serveur EC2 Linux et journalisation CloudTrail.*

## Contexte :
Ce labo fait partie de mon cursus en cybersécurité et me permet de pratiquer 
la gestion des accès cloud, le durcissement d'un serveur Linux sur AWS et la 
mise en place d'une infrastructure sécurisée sur Amazon Web Services.

## Ce que j'ai fait :
- Création d'un utilisateur IAM avec permissions limitées
- Déploiement d'un serveur EC2 Ubuntu sécurisé
- Configuration d'un Security Group (firewall réseau)
- Création d'un bucket S3 privé
- Activation des logs CloudTrail
- Connexion SSH et durcissement du serveur

## Détails des étapes :
Créé un utilisateur IAM `devsecops-user` avec des permissions restreintes 
(EC2 et S3 en lecture seule) pour appliquer le principe du moindre privilège.

Déployé un serveur EC2 Ubuntu (`security-lab-server`) en t3.micro et configuré 
le Security Group pour autoriser SSH (port 22) uniquement depuis mon IP.

Créé un bucket S3 privé (`secure-storage-lab-2026`) avec blocage total de 
l'accès public et upload d'un fichier de test.

Activé le firewall UFW sur le serveur EC2 et vérifié les services actifs.

Configuré CloudTrail (`security-lab-trail`) pour journaliser toutes les actions 
AWS du compte (connexions, créations, modifications).

## Technologies utilisées :
- AWS IAM
- AWS EC2 (Ubuntu Server)
- AWS S3
- AWS CloudTrail
- Security Groups
- UFW Firewall
- SSH

## Résultats :
Voir dossier screenshots et architecture.png.