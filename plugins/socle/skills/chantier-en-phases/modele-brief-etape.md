# Brief d'étape — <sujet>, étape <n>

Tu réalises **l'étape <n>** de `docs/chantiers/<sujet>/spec.md`, et rien
d'autre. Tu démarres sans contexte : ce brief et la spec sont tout ce que tu
sais.

## Où

Dépôt : <dépôt>. Worktree : <chemin>. Branche : <branche>.

## À lire

- l'`AGENTS.md` du dépôt ;
- dans `spec.md` : **Décisions**, l'étape <n>, et la ligne d'Avancement de
  l'étape précédente ;
- les fichiers que l'étape cite.

Ne lis pas `analyse.md` sauf si l'étape ne se comprend pas sans lui.

## À faire

1. Réaliser l'étape et son test associé.
2. Vérifier selon `verification-et-terminaison`, sur la machine que le profil
   prévoit ; sorties longues réduites selon `principes-de-travail`
   (« Économie de contexte »).
3. Commiter (message qui dit pourquoi) ; pousser la branche du chantier.
4. Cocher l'étape dans **Avancement** : état, commit, preuve de gate.

<Échec précédent, s'il s'agit d'une reprise : <résumé>.>

## Interdits

Toucher hors des fichiers de l'étape ; affaiblir un test ; fusionner sur la
branche publiée ; taguer ; déployer ; tout geste de production. Une décision
non couverte par la spec : t'arrêter et la rendre, pas la trancher.

## Rendu — dix lignes au plus, dans cette forme

```
Statut : fait | partiel | bloqué
Commit : <sha court> sur <branche>
Gate : <commande> sur <machine> — <résultat, compteurs>
Écarts à la spec : <aucun | lesquels, pourquoi>
Hors périmètre : <aucun | découverte à relayer>
Question : <seulement si bloqué : une question, avec les options>
```
