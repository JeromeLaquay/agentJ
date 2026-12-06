# Créer un skill de schéma BDD pour l’onboarding développeur

## Mission et contexte

Agent destinataire : crée un skill Cursor/Copilot qui analyse le projet ouvert
pour produire un schéma de base de données présentable à un développeur qui
arrive sur le projet. Le livrable du skill n’est pas une exploration libre : il
doit donner une vue claire du modèle de données, des relations et des points à
connaître pour démarrer.

Public cible du skill : développeur nouvel arrivant. Public de ce brief :
l’agent qui écrira le `SKILL.md`.

## Périmètre et décisions

Décisions validées :

- **Format** : Markdown avec diagramme(s) Mermaid ER, plus une légende et une
  synthèse textuelle. Pas de rapport HTML pour cette version.
- **Sources** : code et artefacts versionnés uniquement (migrations, schémas
  SQL, modèles ORM/entités, fichiers de mapping). Pas de connexion live à une
  base, même de développement.
- **Niveau de détail** : vue développeur — tables/collections, colonnes
  principales, types, clés primaires/étrangères (ou équivalents), contraintes
  notables et relations. Pas une dump exhaustive de tous les index/seeds, sauf
  s’ils éclairent un point d’onboarding.

Exigences :

- S’appuyer uniquement sur des preuves trouvées dans le projet.
- Distinguer ce qui est observé de ce qui est interprété.
- Signaler les zones non trouvées, ambiguës ou multi-schémas.
- Ne pas inventer de tables, colonnes ou relations.

Préférences :

- Regrouper les tables par domaine métier quand l’organisation du code le
  permet.
- Garder le document assez court pour une première lecture, avec éventuellement
  un diagramme d’ensemble puis des zoom par domaine si le modèle est large.

Exclusions :

- Pas d’introspection live, dump, query SQL d’exécution, ni lecture de données
  métier.
- Pas de modification du schéma applicatif ni de génération de migrations.
- Pas de documentation d’API, d’architecture applicative ou de démarrage local,
  sauf si un élément de schéma y renvoie directement.

## Entrées, références et contraintes

Le skill à créer doit :

- Se déclencher quand l’utilisateur demande un schéma BDD, un modèle de
  données, une vue ER, ou une documentation de base pour onboarding, à partir
  du projet ouvert.
- Ne pas s’appliquer aux demandes de connexion live, de migration destructive,
  d’optimisation SQL, ni aux analyses hors modèle de données.
- Analyser le dépôt/workspace courant ou les chemins explicitement fournis.
- Chercher en priorité migrations, SQL versionné, entités/modèles ORM,
  repositories et configuration de datasource pour identifier les schémas
  concernés.
- Rédiger en français si la demande l’est, sinon dans la langue de l’échange.

Destination proposée du skill : `.github/skills/schema-bdd-onboarding/SKILL.md`.
Pour le rapport demandé sur Jeroka-backoffice, le projet analysé est Jeroka,
mais le projet hôte/destination est AgentJ : le livrable doit être écrit
uniquement sous `<racine AgentJ>/reports/`, jamais dans le checkout Jeroka ni
dans le chemin choisi pour l’analyse. Si l’espace AgentJ n’est pas clairement
actif ou accessible, arrêter et demander confirmation/accès au lieu de choisir
une autre destination.

## Travail à réaliser et livrable attendu

1. Crée le skill `schema-bdd-onboarding` avec métadonnées valides (`name`,
   `description` en troisième personne, WHAT + WHEN).
2. Dans le `SKILL.md`, impose ce workflow à l’agent utilisateur du skill :
   - inventaire des sources de schéma dans le périmètre autorisé ;
   - reconstruction du modèle depuis les preuves (tables/collections, colonnes
     clés, types, PK/FK ou relations équivalentes, contraintes notables) ;
   - production d’un document Markdown d’onboarding contenant :
     - une synthèse courte du modèle ;
     - un ou plusieurs diagrammes Mermaid `erDiagram` ;
     - une légende des conventions et des relations ;
     - un inventaire des tables/entités avec rôle métier lorsqu’il est
       identifiable ;
     - les limites et sources consultées, avec chemins cités ;
   - enregistrement par défaut sous
     `<racine AgentJ>/reports/schema-bdd-<slug>.md`, sans écrasement
     silencieux. Le projet source et le projet hôte sont deux rôles distincts ;
     le chemin analysé ne détermine jamais la destination.
3. Le skill doit exiger des citations de preuves (fichiers/lignes utiles) et
   interdire toute table/relation non supportée. En cas de sources
   contradictoires, signaler le conflit plutôt que de trancher sans le dire.
4. Ne lance pas toi-même l’analyse d’un projet métier : ton livrable est le
   skill.

## Critères de réussite

- Le `SKILL.md` est autonome : un autre agent peut l’appliquer sans relire ce
  brief.
- Cas nominal : sur un projet avec migrations/ORM clairs, le skill produit un
  Markdown avec Mermaid ER, tables principales, relations et sources citées.
- Cas limite : si aucune source de schéma n’est trouvée, le skill exige un
  rapport d’échec explicite (chemins cherchés, absences) plutôt qu’un schéma
  inventé.
- Le skill refuse la connexion live et ne promet pas une exhaustivité des
  index/seeds hors besoins d’onboarding.
