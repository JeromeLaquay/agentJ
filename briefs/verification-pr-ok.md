# Créer un skill de vérification « PR OK »

## Mission et contexte

Agent destinataire : crée un skill Cursor/Copilot que l’utilisateur demandera
avant d’ouvrir ou de merger une PR, pour vérifier que tout est prêt. Le skill
doit lancer les tests unitaires, contrôler les versions/toolchains et deps, et
produire un verdict clair (prêt / non prêt) avec preuves.

Public cible du skill : développeur qui prépare une PR. Public de ce brief :
l’agent qui écrira le `SKILL.md` (et les agents associés si le dépôt suit le
modèle multi-rôles d’AgentForge / schema-bdd).

## Périmètre et décisions

Décisions validées :

- **Niveau de contrôle** : standard.
  - État de la branche / base de comparaison (à jour autant que possible).
  - Exécution réelle des tests unitaires locaux et constat du résultat.
  - Lint et/ou build locaux **uniquement** s’ils sont documentés ou clairement
    définis dans le projet.
  - Statut CI distant **si** un accès en lecture est réellement disponible ;
    sinon indiquer « non vérifié ».
  - Résumé des risques du diff (fichiers sensibles, zones à fort impact), sans
    revue de code exhaustive.
- **Versions** : les deux axes, sans audit CVE exhaustif.
  - Alignement runtime / toolchain (JDK, Node, etc.) avec ce que le projet
    documente ou impose.
  - Cohérence manifests ↔ lockfiles, et signalement des dépendances clairement
    incompatibles ou incohérentes.
- **Livrable** : rapport Markdown dans le `reports/` du workspace courant, plus
  un résumé court dans le chat. Ne pas écrire le rapport dans le dépôt analysé
  hors de ce `reports/` workspace.

Exigences :

- S’appuyer sur des commandes et preuves réellement exécutées ou lues.
- Distinguer `réussi`, `échec`, `bloqué`, `non vérifié`.
- Ne pas inventer un vert CI ou des tests passés non exécutés.
- Ne pas merger, pusher, ni modifier le code pour « faire passer » les checks,
  sauf demande explicite séparée de l’utilisateur.

Préférences :

- Privilégier les scripts/commandes documentés par le dépôt
  (`test`, `verify`, `check`, etc.).
- Continuer les contrôles indépendants si l’un d’eux est bloqué, et reporter
  clairement ce qui a pu être fait.

Exclusions :

- Pas de revue de code complète, pas d’audit sécurité Dependabot/CVE exhaustif
  (sauf lecture opportuniste déjà autorisée et utile au verdict).
- Pas de déploiement, pas d’E2E lourds sauf si l’utilisateur les demande
  explicitement pour cette vérification.
- Pas d’écriture hors du rapport dans `reports/`.

## Entrées, références et contraintes

Le skill à créer doit :

- Se déclencher quand l’utilisateur demande une vérif PR, un « PR OK », un
  check avant merge/ouverture de PR, ou de lancer les TU + versions pour une
  PR.
- Ne pas s’appliquer aux demandes de merge/push, de release, ou de refactor
  pour corriger les échecs (sauf consigne séparée).
- Analyser le dépôt/workspace courant ou les chemins/PR explicitement fournis.
- Utiliser git/gh/CI en lecture lorsque disponibles ; exécuter les TU (et
  lint/build documentés) en local dans le projet cible.
- Écrire le rapport uniquement sous `reports/` du workspace qui héberge le
  skill (ex. `reports/verification-pr-<slug>.md`), sans écrasement silencieux.
- Rédiger en français si la demande l’est, sinon dans la langue de l’échange.

Destination proposée du skill :
`.github/skills/verification-pr-ok/SKILL.md`, avec agents dédiés sous
`.github/agents/` si le dépôt conserve le découpage scout/analyst/builder/
validator/reporter.

## Travail à réaliser et livrable attendu

1. Crée le skill `verification-pr-ok` avec métadonnées valides (`name`,
   `description` en troisième personne, WHAT + WHEN).
2. Dans le `SKILL.md`, impose ce workflow :
   - confirmer la branche, la base de comparaison et le périmètre du diff ;
   - inventorier comment lancer les TU (et lint/build s’ils sont documentés) ;
   - exécuter les TU et relever le résultat réel (commande, code retour, extrait
     utile) ;
   - vérifier toolchain/runtime et cohérence versions manifests/lockfiles ;
   - lire le statut CI distant seulement si l’accès existe vraiment ;
   - produire un résumé des risques du diff ;
   - écrire le rapport Markdown dans `reports/` et un verdict chat concis.
3. Le rapport doit contenir au minimum :
   - **Verdict** global (`PR OK` / `PR non OK` / `partiel`) et couverture ;
   - **Tests** : commande, résultat, échecs marquants ;
   - **Versions** : runtime/toolchain et cohérence deps ;
   - **CI** : statut ou « non vérifié » ;
   - **Risques du diff** : points d’attention ;
   - **Suite à donner** : actions concrètes pour chaque échec/blocage.
4. Critère de verdict global positif : TU réussies, versions/toolchain sans
   blocage, lint/build documentés réussis s’ils ont été requis, et aucun risque
   bloquant identifié dans le diff. La CI distante absente n’empêche pas un
   « PR OK local » si clairement libellé comme tel.
5. Ne lance pas toi-même la vérification d’une PR métier : ton livrable est le
   skill (et agents associés si créés).

## Critères de réussite

- Le `SKILL.md` est autonome : un autre agent peut l’appliquer sans relire ce
  brief.
- Cas nominal : sur un projet avec script de TU clair, le skill exécute les
  tests, contrôle les versions, et livre `reports/verification-pr-*.md` avec
  verdict et preuves.
- Cas limite : si les TU ne peuvent pas être lancées (outil manquant, mauvais
  répertoire), le skill marque `bloqué`, poursuit les checks indépendants, et
  n’affirme jamais que les tests sont verts.
- Le skill n’écrit pas hors de `reports/` du workspace et ne merge/push pas.
