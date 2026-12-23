---
name: chantier-en-phases
description: "Conduire un chantier en phases à contexte frais (analyse, spécification, étapes) reliées par des fichiers de passage, pas à pas ou en autonomie après une seule salve de questions. À charger pour mener un chantier de plusieurs étapes de bout en bout, ou le reprendre."
---

# Chantier en phases

Un chantier de plusieurs étapes s'use vite dans un seul contexte : chaque
lecture s'y accumule et se repaie à chaque requête. On le découpe en **phases à
contexte frais**, reliées seulement par des **fichiers de passage** courts. Ce
qui n'est pas écrit dans un fichier de passage n'existe pas pour la phase
suivante.

## Fichiers de passage

Rangés dans `docs/chantiers/<sujet>/` (skill `livrables`, sauf rangement
déclaré par le dépôt) :

| Fichier | Écrit par | Contenu |
|---|---|---|
| `analyse.md` | phase d'analyse | fiche besoin (gabarit `livrables`) : problème mesuré, code concerné (chemins), contraintes, **questions ouvertes** |
| `spec.md` | phase de spécification | plan technique (gabarit `livrables`), plus deux sections : **Décisions** (réponses du propriétaire et défauts retenus, datés) et **Avancement** (une ligne par étape : état, commit, preuve de gate) |

`spec.md` est l'**état** du chantier : la première étape non cochée est la
suivante. Toute reprise, après interruption ou dans une autre session, part de
lui et de rien d'autre.

Chaque étape de la spec est **exécutable seule** : fichiers, changement, test
associé, critère de fin. Un agent qui n'a lu que la spec et les fichiers de
l'étape doit pouvoir la réaliser.

## Deux modes

- **Pas à pas** : une phase par session ; le contexte est remis à zéro entre
  deux phases par la commande de l'outil, et le propriétaire relance la
  suivante. Pour un chantier qu'il veut piloter de près.
- **Autonome** : une seule session orchestre ; chaque phase et chaque étape est
  confiée à un **sous-agent**, qui démarre sans contexte comme après une remise
  à zéro. Le propriétaire n'intervient qu'une fois, sur les questions, puis à
  la fin. Mode par défaut quand rien d'autre n'est demandé.

Les deux modes produisent les mêmes fichiers ; on peut passer de l'un à
l'autre à toute étape.

## De la discussion au chantier

Quand une discussion (besoin, architecture) débouche sur plusieurs étapes à
réaliser, la session ne les enchaîne pas dans la même conversation : elle écrit
les fichiers de passage et propose de reprendre dans une session neuve, au
modèle standard, avec cette skill.

## Mode autonome

0. **Ouverture** (session) : `aiguillage` pour les rôles ; fraîcheur du
   checkout, worktree, réservation du numéro (`git-travail-parallele`,
   `versionnement-release`) ; mémoire et roadmap lues si le profil en désigne
   (`memoire-roadmap`).
1. **Analyse** : un sous-agent (`analyste-metier` pour un besoin, sinon un
   agent à modèle léger) écrit `analyse.md` et ne rend que la liste
   des questions ouvertes.
2. **Questions, en une seule salve** : la session pose au propriétaire
   **toutes** les questions décisives d'un coup (portée, contrat, données,
   comportement visible, rang de version). Pour le reste elle propose un défaut
   raisonnable et réversible, inscrit dans **Décisions** comme « défaut ». Les
   réponses valent feu vert pour la suite, sauf réserve du propriétaire.
3. **Spécification** : un sous-agent (`analyste-technique`, précédé des rôles
   de conception que l'aiguillage retient) écrit `spec.md`.
4. **Étapes** : une étape = un sous-agent neuf (`developpeur`,
   `developpeur-ecran` si la preuve demande de voir l'interface, ou le rôle que
   l'étape demande ; pas d'agent généraliste quand un rôle convient), briefé avec [modele-brief-etape.md](modele-brief-etape.md).
   Les étapes s'enchaînent dans le worktree du chantier, dans l'ordre de la
   spec. Des étapes que la spec déclare indépendantes peuvent devenir des
   lanes parallèles (`mission-multi-agents`).
5. **Vérification** : gate complète sur le commit final
   (`verification-et-terminaison`) ; `reviewer-refutation` sur le résultat
   déclaré ; contrôles que l'aiguillage a retenus.
6. **Clôture** : livraison seulement si elle est décidée
   (`versionnement-release`) ; mémoire (`memoire-roadmap`) ; rapport final
   (`mission-multi-agents`, § 8).

## Économie de contexte

Les règles générales sont celles de `principes-de-travail` (« Économie de
contexte »). Le mode autonome ne coûte guère plus que le pas à pas si
l'orchestrateur reste, en plus, **mince** :

- il ne lit ni code, ni diff, ni journal brut : seulement les rendus ;
- chaque rendu est **borné** (format du modèle de brief, dix lignes au plus) ;
  un rendu trop long est un défaut du brief, pas une information à garder ;
- un sous-agent lit la spec et les fichiers de son étape, pas l'analyse, sauf
  blocage ;
- l'orchestrateur contrôle une étape par des preuves courtes (ligne
  d'Avancement, `git log -1`), pas en relisant le travail : la relecture
  revient une fois, à la fin, au `reviewer-refutation` ;
- modèle léger pour lire et lancer une gate, standard pour réaliser, fort
  seulement pour une décision d'architecture (modèle fixé par chaque agent).

## Cas d'arrêt

L'orchestrateur continue sans demander, sauf dans ces cas, où il s'arrête,
écrit l'état dans `spec.md` et pose une seule question :

- une décision que **Décisions** ne couvre pas et qui change la portée, un
  contrat, des données réelles ou ce que voit l'utilisateur ;
- une étape échouée deux fois (une reprise, avec l'échec dans le brief, avant
  de s'arrêter) ;
- un geste de production, destructeur, irréversible ou visible hors du dépôt
  (`production-gardee`, `exploitation-sure`) ;
- une contradiction entre sources qui ne se résout pas
  (`principes-de-travail`).

Un écart mineur à la spec ne l'arrête pas : il est consigné dans
**Avancement** et repris dans le rapport final.
