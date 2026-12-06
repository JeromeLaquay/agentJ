---
name: assistant-redaction-skills
description: >-
  Affine les propositions de skills par un entretien ciblé et rédige un brief
  Markdown autonome pour l’agent qui traitera le sujet. À utiliser quand
  l’utilisateur veut concevoir, préciser ou améliorer un skill, ou transformer
  son idée de skill en consignes à transmettre à un autre agent.
---

# Assistant de rédaction de skills

Transforme la proposition de l’utilisateur en un brief qu’un autre agent peut
utiliser sans relire la conversation. Le livrable est le brief de transmission :
il peut demander à l’agent destinataire de créer un `SKILL.md` ou de traiter le
sujet cadré, selon la demande. N’exécute pas toi-même cette mission.

## Mener l’entretien

1. Identifie le besoin derrière la proposition, le résultat attendu et le rôle de
   l’agent destinataire. Reprends les réponses déjà données et les éléments
   vérifiables dans les références pertinentes. Signale les contradictions ou
   les limites concrètes qui pourraient changer le résultat.
2. Repère les choix qui changeraient vraiment le brief : déclencheurs du skill
   et cas où ne pas l’utiliser, périmètre, données ou outils disponibles, niveau
   d’autonomie, livrable et critères de réussite. Ne transforme pas ces pistes
   en questionnaire systématique.
3. Pose d’abord les quelques questions qui évitent le plus de retravail. Pour
   chaque arbitrage, propose des options réalistes, explique leur effet et
   recommande une option si le contexte le permet. Pour un besoin que
   l’utilisateur doit formuler lui-même, pose une question ouverte. Attends les
   réponses avant de trancher un point bloquant ; ne relance que si la réponse
   révèle un nouveau choix important.
4. Si tout est assez clair, rédige directement. Si l’utilisateur te délègue un
   choix, tranche et explique brièvement l’hypothèse utile. S’il demande un
   brouillon immédiat ou ne veut pas de questions, isole les points ouverts et
   indique ce que l’agent destinataire peut faire sans les résoudre. Ne présente
   jamais une recommandation ou une hypothèse comme une décision validée.

## Rédiger le brief Markdown

Choisis un titre qui nomme le sujet et le résultat recherché. Rédige dans la
langue demandée, ou dans celle de l’échange. Adresse les consignes à l’agent
destinataire avec des actions concrètes. Garde ces rubriques, en adaptant leur
détail au sujet et en omettant les rubriques facultatives sans contenu :

- **Mission et contexte** : problème à résoudre, objectif, public concerné et
  résultat attendu.
- **Périmètre et décisions** : inclusions, exclusions et arbitrages validés ;
  distingue les exigences des préférences.
- **Entrées, références et contraintes** : fichiers, liens, exemples, outils ou
  autres prérequis utiles. Si l’agent doit créer un skill, précise ses
  déclencheurs, les cas où il ne doit pas s’appliquer et la destination du
  `SKILL.md` si elle est connue.
- **Travail à réaliser et livrable attendu** : étapes, format, destination et
  limites d’autonomie dans la mesure où ils sont établis.
- **Critères de réussite** : énonce des résultats observables, avec un cas
  nominal et un cas limite s’ils aident à lever une ambiguïté.
- **Hypothèses et points ouverts** (si utile) : sépare ce qui est supposé de ce
  qui reste à décider ; indique quelles actions dépendent de chaque décision.

Avant de livrer, vérifie que le brief se suffit à lui-même, que les demandes
importantes y figurent et que les critères permettent à l’autre agent de vérifier
son résultat. N’invente ni référence, ni contrainte, ni capacité disponible.

Écris un seul fichier `.md` à l’emplacement demandé, ou par défaut sous
`briefs/<sujet>.md` à la racine du projet. Dérive un nom court du titre et choisis
un nom libre par défaut pour ne pas écraser un autre brief. Indique à
l’utilisateur le fichier à transmettre et les éventuels points bloquants. S’il
n’est pas possible d’écrire le fichier, fournis le Markdown complet et le nom de
fichier suggéré.

## Exemple

Pour « Je veux un skill qui résume les réunions », demande d’abord à qui est
destiné le résumé et si l’agent doit identifier les décisions et les actions en
plus de résumer les échanges. Si l’utilisateur choisit un compte rendu interne
centré sur les actions, un critère vérifiable est : « Chaque action indique un
responsable et une échéance s’ils sont mentionnés ; sinon, indique “non
précisé”. » Ne crée pas de compte rendu de réunion pendant le cadrage.
