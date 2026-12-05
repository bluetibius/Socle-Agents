---
name: mission-multi-agents
description: "Gabarit de mission multi-agents : lecture préalable, lanes, séquence de livraison, revue par réfutation, audit, rapport final. À charger pour orchestrer des sous-agents ou sessions parallèles, rédiger un prompt de mission ou exécuter une lane."
---

# Mission multi-agents

Un prompt de mission dit « Applique le gabarit de mission » et ne porte que le
**delta** : objectifs, baseline attendue, lanes, interdits propres, priorités
de repli. Modèle : [modele-prompt-mission.md](modele-prompt-mission.md).

Un seul chantier dont les étapes s'enchaînent relève de `chantier-en-phases` ;
ce gabarit vaut pour ses lanes parallèles et son rapport final.

## 0. Aiguiller d'abord

Avant de composer les lanes, la session applique `aiguillage` : quels rôles
sont utiles, lesquels sont écartés et pourquoi. Une mission n'emploie pas tous
les rôles par principe.

| Phase | Rôles (agents du socle) |
|---|---|
| Besoin | `analyste-metier`, puis décision du propriétaire |
| Conception | `architecte`, `concepteur-ux`, `gestionnaire-donnees` |
| Plan | `analyste-technique`, `testeur` (plan de qualification) |
| Réalisation | `developpeur` (une instance par lane), `devops`, `gestionnaire-donnees`, `testeur` |
| Vérification | `gate-runner`, `revue-securite`, `auditeur-securite`, `conformite-design-system`, `revue-epure`, `inspecteur-finitions`, `auditeur-autonomie`, `reviewer-refutation` |
| Livraison | `release`, `preparateur-prod` |
| Exploitation, clôture | `diagnostic-incident`, `gardien-memoire` |

Les livrables qui passent d'une phase à l'autre suivent la skill `livrables`.

## 1. À lire avant d'agir

L'orchestrateur **et chaque** sous-agent lisent : ce gabarit, les règles
communes (`principes-de-travail` et le profil), l'`AGENTS.md` de chaque dépôt
touché. L'orchestrateur transmet à chaque sous-agent la part de la mission
qui le concerne et le renvoie à ce gabarit. Le brief doit suffire quel que
soit le contexte hérité.

## 2. Mesure

Ordre de confiance et « baseline attendue, à remesurer » :
`principes-de-travail`. Ne pas confondre déclarer, adopter, activer, exécuter.

## 3. Lanes

- Une lane **possède** des dépôts nommés. Deux lanes n'écrivent jamais dans le
  même dépôt en même temps. Une découverte hors périmètre se relaie à
  l'orchestrateur.
- Chaque lane travaille dans son worktree (`git-travail-parallele`), ouvert
  depuis la branche publiée à jour (« Fraîcheur du checkout »).
- Une responsabilité transverse (déploiement, verrou, backlog) a **un seul**
  responsable nommé, ou la règle dit « chaque lane, sous le verrou ».

## 4. Sécurité

Aucune écriture en production sans demande explicite de la mission
(`production-gardee`). Rien de sensible dans les sorties (`secrets-securite`).
Un geste refusé remonte au propriétaire.

## 5. Livraison, par produit modifié

1. gate complète verte sur la machine prévue ;
2. fusion sur la branche publiée ;
3. tag ;
4. push ;
5. déploiement en test, sous le verrou s'il existe, sans garder le verrou
   pendant une gate ;
6. qualification : version et commit servis égaux au tag, santé, smoke.

Critère d'autonomie (`autonomie-produit`) appliqué avant clôture. Une
modification d'outillage ou de documentation ne justifie pas de release.

## 6. Revue indépendante

Un agent **qui n'a rien corrigé** tente de **réfuter** chaque verdict (agent
`reviewer-refutation`). Un défaut bloquant ou majeur dans le périmètre se
corrige avant le verdict, puis on refait la vérification correspondante.

## 7. Audit, backlog, ménage

- Relire juste avant d'écrire.
- Ajouter une section datée, sans réécrire les précédentes.
- Mettre à jour une entrée existante plutôt qu'en créer une nouvelle.
- Ne fermer une entrée que sur preuve ; citer chaque identifiant avec son
  intitulé.
- Ménage Git : `git-travail-parallele`.

## 8. Rapport final

1. Le verdict, dans les termes demandés par la mission.
2. **Blocked on me** : seulement ce qu'aucun agent ne peut faire.
3. Les faits marquants.
4. Le tableau des versions : produit, avant, branche publiée, tag, test,
   production.
5. Un renvoi à la section de l'audit qui porte les preuves.

L'audit est la source ; le rapport ne le recopie pas.
