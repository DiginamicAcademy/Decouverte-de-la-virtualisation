# Syllabus : Découverte de la virtualisation

## 1. Fiche signalétique

| | |
|---|---|
| **Intitulé du module** | Découverte de la virtualisation |
| **Titres professionnels visés** | **TSSR**, "Technicien supérieur systèmes et réseaux", RNCP42463, niveau 5, délivré par le ministère du Travail et des Solidarités<br>**AIS**, "Administrateur d'infrastructures sécurisées", RNCP37680, niveau 6, délivré par le ministère du Travail et des Solidarités |
| **Blocs visés** | RNCP42463BC02 "Exploiter les éléments de l'infrastructure"<br>RNCP42463BC03 "Maintenir en conditions opérationnelles l'infrastructure"<br>RNCP37680BC01 "Administrer et sécuriser les infrastructures" |
| **Durée** | 1 jour (7 h) |
| **Mode de déroulement** | présentiel, distanciel ou mixte |
| **Encadrement** | formation animée par un formateur ou une formatrice |
| **Dépôt du cours** | https://github.com/DiginamicAcademy/Decouverte-de-la-virtualisation |

## 2. Public visé

Le module s'adresse aux personnes qui préparent :

- le titre professionnel **TSSR**, "Technicien supérieur systèmes et réseaux" (RNCP42463, niveau 5), pour les blocs BC02 "Exploiter les éléments de l'infrastructure" et BC03 "Maintenir en conditions opérationnelles l'infrastructure" ;
- le titre professionnel **AIS**, "Administrateur d'infrastructures sécurisées" (RNCP37680, niveau 6), pour le bloc BC01 "Administrer et sécuriser les infrastructures".

## 3. Prérequis

Le module est conçu comme une découverte : la virtualisation, l'hyperviseur, la machine virtuelle et les principaux sigles sont définis dans le support avant d'être employés. Aucune connaissance préalable de la virtualisation n'est nécessaire.

Les chapitres se suivent dans l'ordre, chacun s'appuyant sur le précédent.

## 4. Objectifs pédagogiques et contribution au bloc

### Objectifs pédagogiques

À la fin du module, les apprenants savent :

1. Définir la virtualisation et en citer les avantages, les inconvénients et les critères de choix.
2. Distinguer un hyperviseur de type 1 d'un hyperviseur de type 2, et citer des solutions de chaque type.
3. Employer le vocabulaire de la virtualisation de serveurs : hôte, VM, vCPU, datastore, cluster, HA, FT, vMotion.
4. Expliquer les objectifs de la virtualisation du stockage et du réseau, et différencier SAN et NAS.
5. Présenter la VDI et les trois grands modèles de cloud computing : IaaS, PaaS, SaaS.

### Contribution aux blocs visés

Le module travaille les compétences suivantes :

- **RNCP42463, BC02 "Exploiter les éléments de l'infrastructure"** : exploiter des serveurs dans une infrastructure virtualisée.
- **RNCP42463, BC03 "Maintenir en conditions opérationnelles l'infrastructure"** : assurer la continuité et la reprise de l'infrastructure.
- **RNCP37680, BC01 "Administrer et sécuriser les infrastructures"** : administrer et sécuriser les infrastructures virtualisées.

## 5. Programme minuté

Le module se déroule sur une journée de 7 heures, de 9h00 à 12h30 et de 13h30 à 17h00, avec une pause déjeuner de 12h30 à 13h30. Le contenu du support représente 6 h 30 ; les 30 minutes restantes sont consacrées à l'accueil, à la présentation du module et à une pause.

### Journée 1

| Début | Fin | Séquence | Contenu |
|---|---|---|---|
| 9h00 | 9h15 | Accueil et présentation du module | Objectifs, parcours et modalités du module. |
| 9h15 | 10h45 | Chapitre 1, La virtualisation : généralités | Définition ; avantages, inconvénients et critères de choix ; types de virtualisation ; hyperviseurs de type 1 et 2 ; clusters. |
| 10h45 | 11h00 | Pause | |
| 11h00 | 12h30 | Chapitre 2, Virtualisation de serveurs (première partie) | Terminologie (hôte, VM, VMM, vCPU, vRAM, datastore) ; concentration, consolidation, rationalisation, hyperconvergence ; provisionnement dynamique et surallocation. |
| 12h30 | 13h30 | Pause déjeuner | |
| 13h30 | 14h00 | Chapitre 2, Virtualisation de serveurs (seconde partie) | Contextes de gestion ; load-balancing, failover, HA, FT, vMotion et DRS. |
| 14h00 | 15h30 | Chapitre 3, Virtualisation du stockage et du réseau | Objectifs du Software-Defined Storage ; Fibre Channel, iSCSI et SAS ; SAN et NAS ; virtualisation du réseau (vSwitch, routeur virtuel, VLAN). |
| 15h30 | 17h00 | Chapitre 4, VDI et cloud computing | VDI : objectifs, avantages et limites ; cloud computing : définition, avantages et inconvénients ; IaaS, PaaS et SaaS. |

## 6. Méthodes pédagogiques

- Progression linéaire et cumulative : chaque chapitre s'appuie sur le précédent.
- Apports notionnels accompagnés de schémas explicatifs.
- À la fin de chaque chapitre, une série de questions "Vérifier ses acquis" avec correction commentée permet de contrôler la compréhension.
- Un glossaire récapitule les sigles du cours.
- La formation est animée par un formateur ou une formatrice, qui peut intervenir en présentiel ou à distance.
- Le module est une découverte : il ne comporte pas de travaux pratiques sur infrastructure, les vérifications d'acquis étant des questions écrites.

## 7. Moyens

- Support de cours numérique au format Markdown : une page de présentation, quatre chapitres et un glossaire.
- Schémas fournis en Mermaid.
- Ressources documentaires complémentaires en ligne.
- La formation peut se dérouler en présentiel, en distanciel ou en mode mixte. En présentiel, le support est projeté ; à distance, il est partagé à l'écran au moyen d'un outil de visioconférence.
- L'encadrement est assuré par un formateur ou une formatrice, sur place ou à distance selon le mode retenu.

## 8. Modalités d'évaluation

L'évaluation est formative : les questions "Vérifier ses acquis" de chaque chapitre, accompagnées de leur correction, permettent à l'apprenant de mesurer sa compréhension.

L'évaluation certificative relève des épreuves des titres professionnels RNCP42463 et RNCP37680 : blocs BC02 et BC03 pour le TSSR, bloc BC01 pour l'AIS.

## 9. Accessibilité

Le support est constitué de fichiers Markdown, consultables sur écran, agrandissables ou imprimables. Les schémas sont écrits en Mermaid et restent lisibles sous forme de code.

La formation peut se dérouler en présentiel, en distanciel ou en mode mixte. En distanciel, elle suppose une connexion internet et un navigateur web.

## 10. Ressources

### Chapitres du cours

**Page de présentation du cours.** Elle expose les objectifs pédagogiques, la raison d'être du cours et l'ordre des chapitres. Elle introduit les objectifs pédagogiques 1 à 5 et donne le fil conducteur de la progression.

**Chapitre 1, La virtualisation : généralités.** Il définit la virtualisation, expose ses avantages, ses inconvénients et les critères de choix d'une solution, distingue les hyperviseurs de type 1 et de type 2 et présente l'intérêt d'un cluster. Il contribue à l'objectif 1 (définir la virtualisation et citer ses avantages, ses inconvénients et ses critères de choix) et à l'objectif 2 (distinguer les deux types d'hyperviseurs et citer des solutions de chaque type).

**Chapitre 2, Virtualisation de serveurs.** Il précise la terminologie (hôte, VM, VMM, vCPU, vRAM, datastore, cluster), les concepts d'optimisation (concentration, consolidation, rationalisation, hyperconvergence), le provisionnement dynamique et la surallocation, puis les mécanismes de disponibilité et de répartition de charge (failover, HA, FT, vMotion, DRS). Il contribue à l'objectif 3, en fournissant le vocabulaire de la virtualisation de serveurs et en expliquant le rôle des mécanismes de haute disponibilité et de migration.

**Chapitre 3, Virtualisation du stockage et du réseau.** Il expose les objectifs du Software-Defined Storage, situe Fibre Channel, iSCSI et SAS, différencie SAN et NAS, puis décrit la virtualisation du réseau (vSwitch, routeur virtuel, VLAN). Il contribue à l'objectif 4, en expliquant les objectifs de la virtualisation du stockage et du réseau et en distinguant SAN et NAS.

**Chapitre 4, VDI et cloud computing.** Il présente la virtualisation des postes de travail (VDI), ses avantages et ses limites, définit le cloud computing, puis distingue IaaS, PaaS et SaaS. Il contribue à l'objectif 5, en présentant la VDI et les trois grands modèles de cloud computing.

**Glossaire.** Il rassemble les sigles du cours et leur définition. Il soutient les objectifs 2 à 5 en consolidant le vocabulaire employé dans les chapitres.

### Référentiels

- France Compétences, RNCP42463, "Technicien supérieur systèmes et réseaux" : https://www.francecompetences.fr/recherche/rncp/42463/
- France Compétences, RNCP37680, "Administrateur d'infrastructures sécurisées" : https://www.francecompetences.fr/recherche/rncp/37680/

### Documentation complémentaire

- Documentation Proxmox VE : https://pve.proxmox.com/pve-docs/
- Documentation Hyper-V : https://learn.microsoft.com/fr-fr/windows-server/virtualization/hyper-v/hyper-v-overview
- NIST, The NIST Definition of Cloud Computing (SP 800-145) : https://csrc.nist.gov/pubs/sp/800/145/final

## 11. Mise à jour

- Dernière mise à jour du syllabus : 7 décembre 2026.
- Version du cours : v1.0.4.
- Référentiels RNCP consultés le 7 décembre 2026 : [RNCP42463](https://www.francecompetences.fr/recherche/rncp/42463/) et [RNCP37680](https://www.francecompetences.fr/recherche/rncp/37680/).
