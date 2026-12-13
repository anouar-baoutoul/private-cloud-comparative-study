# Apache CloudStack — Adam Talibi

Contribution au projet 11, étude comparative des solutions de cloud privé pour une ONG, EMSI Marrakech, 4IIR, 2026–2027.

## État vérifiable au 13 décembre 2026

Le cadrage et le protocole ci-dessous sont préparés. Le déploiement CloudStack, les captures et les mesures restent à réaliser. Aucun résultat OpenStack ne constitue une mesure CloudStack.

## Objectif et critères

| Critère | Poids proposé | Preuve attendue |
|---|---:|---|
| Coût total sur trois ans | 30 % | Matériel, énergie, administration, formation, support et sauvegarde, hypothèses explicites |
| Sécurité | 25 % | Comptes séparés, refus d'accès entre comptes, filtrage, journalisation |
| Facilité de gestion | 20 % | Temps et étapes de création, arrêt, redémarrage, restauration |
| Fonctionnalités | 15 % | VM, réseau, volumes, modèles et snapshots vérifiés |
| Écosystème et support | 10 % | Documentation, maintenance et offres de support identifiées |

Ces poids sont ceux proposés dans le README collectif. Les besoins de 50 collaborateurs, trois sites, 20 VM et 5 To ainsi que le budget de 150 000 MAD restent des hypothèses de travail à valider collectivement.

## Architecture de laboratoire

Le serveur de gestion et sa base pilotent un hôte KVM. Le stockage primaire héberge les volumes des instances. Le stockage secondaire héberge les modèles et les ressources nécessaires aux machines système. La zone, le pod et le cluster organisent ces ressources.

La maquette imbriquée exige la disponibilité de la virtualisation matérielle dans la VM Linux. Un hôte unique permet des tests fonctionnels, mais ne permet pas de conclure sur la haute disponibilité.

Le dimensionnement du rapport individuel propose 6 vCPU, 12 Go de RAM et 100 Go de disque pour le laboratoire. Il reste à vérifier sur le poste réel. La VM de benchmark prévue possède 2 vCPU, 2 Go de RAM et 20 Go de disque.

## Ordre de réalisation

1. Relever le matériel physique, l'hyperviseur, la distribution et les versions. Vérifier la disponibilité de /dev/kvm dans Linux.
2. Choisir une version CloudStack et une distribution explicitement compatibles dans le guide officiel correspondant.
3. Réserver les adresses de gestion, les plages des machines système et des instances. Vérifier DNS, synchronisation horaire et accès aux dépôts.
4. Installer la base, le serveur de gestion et l'agent KVM selon ce guide.
5. Configurer les ponts réseau, les stockages et le modèle System VM de la même version.
6. Créer la zone, le pod et le cluster. Vérifier que l'hôte et les machines système sont opérationnels.
7. Créer une instance et valider sa console, son réseau et son accès SSH.
8. Déployer les mêmes services applicatifs que dans la comparaison collective, selon les ressources disponibles.
9. Exécuter les tests et conserver les sorties brutes.
10. Produire la synthèse et les captures à partir de l'environnement effectivement déployé.

## Protocole commun

| ID | Scénario | Mesure ou vérification |
|---|---|---|
| T01 | Installation | Début, fin, étapes, incidents et versions |
| T02 | Création VM | Délai entre demande et état Running, puis délai séparé jusqu'à SSH disponible |
| T03 | CPU | Sysbench, paramètres identiques aux autres plateformes |
| T04 | Mémoire | Sysbench, taille des blocs et volume total identiques |
| T05 | Disque | Fio sur fichier de test dédié, taille, profondeur et profil identiques |
| T06 | Réseau | iPerf3 entre deux VM, position du serveur et topologie consignées |
| T07 | Isolation | Un compte B ne peut lire ni modifier les ressources du compte A |
| T08 | Filtrage | Vérifier un accès autorisé et un accès interdit depuis les sources prévues |
| T09 | Snapshot | Créer un fichier témoin, snapshot, modification, restauration et contrôle du contenu |
| T10 | Gestion | Chronométrer les opérations et relever les étapes et erreurs |

Effectuer trois répétitions des mesures quantitatives, conserver chaque valeur et calculer moyenne et dispersion. Documenter les versions des outils, la charge concurrente, le stockage, les vCPU et la RAM. Des configurations différentes doivent être signalées avant toute comparaison.

La sécurité et la gestion doivent conserver une place explicite dans la conclusion du projet 11. Les benchmarks apportent des éléments complémentaires à la décision.

## Traçabilité des livrables

- Installation et configuration dans ce dossier.
- Scripts CloudStack dans 04_Tests/CloudStack/.
- Sorties brutes, métadonnées et synthèse dans 05_Resultats/CloudStack/.
- Architecture dans 06_Architecture/CloudStack/.
- Rapport individuel dans 07_Rapport/.
- Captures réelles dans 09_Captures_Ecran/CloudStack/.

Pour chaque capture, relever l'étape et le test associé. Pour chaque résultat, préciser la commande, la date et l'environnement. Les valeurs absentes restent non mesurées.

## Sources à consulter pour le déploiement

- https://docs.cloudstack.apache.org/
- Guide d'installation et notes de version correspondant à la version retenue.
- Documentation de Sysbench, Fio et iPerf3 correspondant aux versions installées.

## Blocages observés pendant la préparation

Le clonage Git direct échoue par résolution DNS de github.com dans l'environnement d'exécution. La lecture du dépôt par le connecteur GitHub fonctionne. VirtualBox est présent sur le poste, mais VBoxManage refuse actuellement l'accès avec E_ACCESSDENIED. Ces constats ne permettent pas de valider un déploiement ou un benchmark.
