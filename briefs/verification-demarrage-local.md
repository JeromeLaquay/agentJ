# Vérifier le démarrage local de tous les projets d’un dépôt

## Mission

Agent destinataire : inventorie les composants exécutables du dépôt cible,
démarre-les réellement en local, vérifie qu’ils fonctionnent au minimum attendu
et rédige un rapport reproductible. Réponds à deux questions distinctes :
« Chaque composant démarre-t-il ? » et « L’ensemble fonctionne-t-il quand les
composants qui dépendent les uns des autres tournent ensemble ? »

## Entrées et périmètre

- Utilise le chemin du dépôt fourni avec la demande d’exécution. Si l’utilisateur
  désigne explicitement le dépôt ouvert, utilise sa racine. Si la cible est
  absente ou ambiguë, demande le chemin avant de lancer quoi que ce soit.
- Inclus les applications, services, workers, tâches ponctuelles et
  dépendances d’infrastructure nécessaires au fonctionnement local. Justifie
  les exclusions : bibliothèque non exécutable, profil optionnel, prototype,
  ou composant explicitement hors périmètre. Une dépendance requise mais
  indisponible est un blocage, pas une exclusion.
- La vérification porte sur le démarrage et des tests de bon fonctionnement
  ciblés. Elle ne demande ni déploiement, ni campagne de tests exhaustive, ni
  modification du code pour faire passer les tests.

## Travail à réaliser

1. **Inventorier.** Relève la révision testée et si la copie de travail comporte
   des modifications. Croise la documentation, les manifestes, les scripts et
   les fichiers d’orchestration pour recenser les composants. Identifie les
   commandes, profils, versions d’outils, ports, dépendances, variables et
   données de test nécessaires. Cite les fichiers qui établissent ces choix.
2. **Préparer le local.** Privilégie le mode de démarrage documenté par le
   dépôt. Vérifie les prérequis, les ports et les ressources déjà actives.
   Utilise la configuration et les données de développement ; ne lance pas
   une migration, un chargement de données ou un test contre un environnement
   non local. Si un prérequis manque, indique comment le fournir ; continue
   avec les composants indépendants.
3. **Démarrer.** Utilise l’orchestration prévue ou démarre dans l’ordre des
   dépendances, en attendant qu’elles soient prêtes. Pour chaque lancement,
   relève le répertoire, la commande, le profil et le résultat. Utilise un
   délai d’attente adapté au projet et indique-le en cas de dépassement.
   Si un problème local et réversible peut être corrigé sans modifier le code
   ni perturber un service existant, réessaie et consigne ce qui a changé.
4. **Vérifier.** Un processus actif, un conteneur « running » ou un port ouvert
   ne suffit pas à valider un démarrage. Pour une API, vérifie une réponse
   attendue ; pour une interface, vérifie le chargement de la page ; pour un
   worker, observe le traitement d’un événement de test local si possible ;
   pour une tâche ponctuelle, vérifie le code de sortie et le résultat
   attendu. Lorsque plusieurs composants coopèrent, tente un parcours
   minimal de bout en bout avec eux actifs simultanément. Si seuls des essais
   séparés sont possibles, précise que le fonctionnement conjoint n’est pas
   vérifié.
5. **Terminer.** Sauf demande de laisser l’environnement actif, arrête
   uniquement les processus et conteneurs lancés pour cette vérification.
   Ne supprime pas les volumes ni les données. Signale les ressources
   laissées actives et les étapes de nettoyage qui ont échoué.

## Rapport attendu

Écris un rapport Markdown dans le dépôt testé, à l’emplacement demandé ou,
par défaut, dans `reports/verification-demarrage-local.md`. Si ce fichier
existe déjà et qu’aucune mise à jour n’a été demandée, utilise un nouveau nom.
Si le dépôt est inaccessible ou en lecture seule, restitue le rapport en
Markdown et explique pourquoi il n’a pas pu être enregistré.

- **Verdict** : démarrage par composant et fonctionnement conjoint, avec les
  blocages majeurs et la couverture (composants vérifiés / composants
  exécutables dans le périmètre). Si aucun composant exécutable n’est trouvé,
  indique-le sans conclure que « tout démarre ».
- **Contexte et reproduction** : dépôt, révision, environnement, prérequis,
  profils, ordre de lancement, commandes et répertoires de travail. Ne
  recopie aucune valeur secrète.
- **Résultats par composant** : statut du lancement, statut du test,
  comportement attendu et observé, et preuve utile (code retour, réponse ou
  court extrait de log expurgé). Distingue `réussi`, `échec`, `bloqué` et
  `non testé`. Si un service était déjà actif et n’a pas été redémarré, sépare
  le résultat de son test de disponibilité de la vérification du démarrage.
- **Suite à donner** : pour chaque échec ou blocage, donne la cause confirmée
  ou l’hypothèse à vérifier, puis la prochaine action concrète. Indique
  également le résultat du nettoyage.

## Critères de réussite de la mission

- Chaque composant découvert figure dans le rapport ou fait l’objet d’une
  exclusion motivée.
- Toute réussite annoncée repose sur un test effectivement exécuté. Si un
  composant ne peut pas être lancé, le rapport précise ce qui l’a empêché et
  conserve les résultats des composants indépendants.
- Le verdict global est positif seulement si tous les composants nécessaires
  ont démarré, passé leur vérification et que le parcours conjoint a réussi
  lorsqu’il s’applique. Le rapport reste livrable même en cas d’échec.
