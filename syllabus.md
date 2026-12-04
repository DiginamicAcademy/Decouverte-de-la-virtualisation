# Syllabus : Découverte de la virtualisation

## 1. Fiche signalétique

| | |
|---|---|
| **Intitulé du module** | Découverte de la virtualisation |
| **Titres professionnels visés** | TSSR (RNCP42463) et AIS (RNCP37680) |
| **Blocs visés** | RNCP42463BC02, RNCP42463BC03, RNCP37680BC01 |
| **Durée** | 1 jour (7 h) |
| **Version du cours** | v1.0.2 |
| **Dépôt du cours** | https://github.com/DiginamicAcademy/Decouverte-de-la-virtualisation |

## 2. Public visé

Le module s'adresse aux personnes qui préparent :

- le titre professionnel **TSSR** (Technicien supérieur systèmes et réseaux, RNCP42463), pour les blocs BC02 "Exploiter les éléments de l'infrastructure" et BC03 "Maintenir en conditions opérationnelles l'infrastructure" ;
- le titre professionnel **AIS** (Administrateur d'infrastructures sécurisées, RNCP37680), pour le bloc BC01 "Administrer et sécuriser les infrastructures".

## 3. Prérequis

Le module est conçu comme une découverte : la virtualisation, l'hyperviseur, la machine virtuelle et les principaux sigles sont définis dans le support avant d'être employés. Aucune connaissance préalable de la virtualisation n'est nécessaire.

Les chapitres se suivent dans l'ordre, chacun s'appuyant sur le précédent.

## 4. Objectifs pédagogiques et contribution au bloc

### Objectifs pédagogiques

À la fin du module, les apprenants savent :

1. Définir la virtualisation et en citer les avantages, les inconvénients et les critères de choix.
2. Distinguer un hyperviseur de type 1 d'un hyperviseur de type 2, et citer des solutions de chaque type.
3. Employer le vocabulaire de la virtualisation de serveurs : hôte, VM, vCPU, datastore, cluster, HA, FT, vMotion…
4. Expliquer les objectifs de la virtualisation du stockage et du réseau, et différencier SAN et NAS.
5. Présenter la VDI et les trois grands modèles de cloud computing : IaaS, PaaS, SaaS.

### Contribution aux blocs visés

Le module travaille les compétences suivantes :

- **RNCP42463, BC02 "Exploiter les éléments de l'infrastructure"** : exploiter des serveurs dans une infrastructure virtualisée.
- **RNCP42463, BC03 "Maintenir en conditions opérationnelles l'infrastructure"** : assurer la continuité et la reprise de l'infrastructure.
- **RNCP37680, BC01 "Administrer et sécuriser les infrastructures"** : administrer et sécuriser les infrastructures virtualisées.

## 5. Programme

Le module se déroule sur une journée de 7 heures. Le support de cours représente 6 h 30 de contenu ; les 30 minutes restantes sont consacrées à l'accueil, à la présentation du module et aux pauses.

| Séquence | Durée | Contenu |
|---|---|---|
| [Chapitre 1, La virtualisation : généralités](01-Generalites.md) | 1 h 30 | Définition ; avantages, inconvénients et critères de choix ; types de virtualisation ; hyperviseurs de type 1 et 2 ; clusters |
| [Chapitre 2, Virtualisation de serveurs](02-Virtualisation-de-serveurs.md) | 2 h | Terminologie (hôte, VM, VMM, vCPU, vRAM, datastore) ; concentration, consolidation, rationalisation, hyperconvergence ; provisionnement dynamique et surallocation ; contextes de gestion ; failover, HA, FT, vMotion et DRS |
| [Chapitre 3, Virtualisation du stockage et du réseau](03-Stockage-et-reseau.md) | 1 h 30 | Objectifs du Software-Defined Storage ; Fibre Channel, iSCSI et SAS ; SAN et NAS ; virtualisation du réseau (vSwitch, routeur virtuel, VLAN) |
| [Chapitre 4, VDI et cloud computing](04-VDI-et-cloud-computing.md) | 1 h 30 | VDI : objectifs, avantages et limites ; cloud computing : définition, avantages et inconvénients ; IaaS, PaaS et SaaS |
| **Contenu du support** | **6 h 30** | |
| **Journée** | **7 h** | |

## 6. Méthodes pédagogiques

- Progression linéaire et cumulative : chaque chapitre s'appuie sur le précédent.
- Apports notionnels accompagnés de schémas explicatifs.
- À la fin de chaque chapitre, une série de questions "Vérifier ses acquis" avec correction commentée permet de contrôler la compréhension.
- Un glossaire récapitule les sigles du cours.

Le module ne comporte pas de travaux pratiques sur infrastructure : les vérifications d'acquis sont des questions écrites.

## 7. Moyens

- Support de cours numérique au format Markdown : une page de présentation, quatre chapitres et un glossaire.
- Schémas fournis en Mermaid.
- Ressources documentaires complémentaires en ligne.

## 8. Modalités d'évaluation

L'évaluation est formative : les questions "Vérifier ses acquis" de chaque chapitre, accompagnées de leur correction, permettent à l'apprenant de mesurer sa compréhension.

L'évaluation certificative relève des épreuves des titres professionnels RNCP42463 et RNCP37680 : blocs BC02 et BC03 pour le TSSR, bloc BC01 pour l'AIS.

## 9. Accessibilité

Le support est constitué de fichiers Markdown, consultables sur écran, agrandissables ou imprimables. Les schémas sont écrits en Mermaid et restent lisibles sous forme de code.

## 10. Ressources

### Support du cours

- [Page de présentation](Readme.md)
- [Chapitre 1, La virtualisation : généralités](01-Generalites.md)
- [Chapitre 2, Virtualisation de serveurs](02-Virtualisation-de-serveurs.md)
- [Chapitre 3, Virtualisation du stockage et du réseau](03-Stockage-et-reseau.md)
- [Chapitre 4, VDI et cloud computing](04-VDI-et-cloud-computing.md)
- [Glossaire](A-Glossaire.md)

### Référentiels

- France Compétences, RNCP42463, Technicien supérieur systèmes et réseaux : https://www.francecompetences.fr/recherche/rncp/42463/
- France Compétences, RNCP37680, Administrateur d'infrastructures sécurisées : https://www.francecompetences.fr/recherche/rncp/37680/

### Documentation complémentaire

- Documentation Proxmox VE : https://pve.proxmox.com/pve-docs/
- Documentation Hyper-V : https://learn.microsoft.com/fr-fr/windows-server/virtualization/hyper-v/hyper-v-overview
- NIST, *The NIST Definition of Cloud Computing* (SP 800-145) : https://csrc.nist.gov/pubs/sp/800/145/final

## 11. Mise à jour

- Dernière mise à jour du syllabus : 4 décembre 2026.
- Version du cours : v1.0.2.
- Référentiels RNCP consultés le 4 décembre 2026 : [RNCP42463](https://www.francecompetences.fr/recherche/rncp/42463/) et [RNCP37680](https://www.francecompetences.fr/recherche/rncp/37680/).
