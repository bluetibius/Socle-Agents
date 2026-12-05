# Utiliser le socle avec plusieurs assistants

Les dossiers [skills](plugins/socle/skills) contiennent les instructions
`SKILL.md` et leurs modèles. Installer ou importer les dossiers entiers pour
conserver les liens relatifs. Les noms de skills restent identiques quel que
soit l'assistant.

## Codex et Gemini CLI

Ces deux outils découvrent les skills utilisateur sous `~/.agents/skills/`.
Depuis la racine d'un clone du socle, copier les dossiers de la langue
choisie. La commande signale les entrées existantes et les conserve. Lors
d'une mise à jour, remplacer uniquement les copies provenant du socle.

```sh
socle="$(pwd -P)"
destination="$HOME/.agents/skills"
mkdir -p "$destination"
for source in "$socle"/plugins/socle/skills/*; do
  cible="$destination/${source##*/}"
  if [ -e "$cible" ] || [ -L "$cible" ]; then
    printf 'Entrée déjà présente : %s\n' "$cible"
  else
    cp -R "$source" "$cible"
  fi
done
```

Ouvrir une nouvelle session et vérifier le catalogue avec `/skills` dans Codex
ou `gemini skills list` dans Gemini CLI. Demander par exemple « Utilise
`analyse-critique` pour examiner ce projet ». Le sélecteur de skills de Codex
permet aussi de l'invoquer avec `$analyse-critique`.

Dans le dépôt de travail, conserver les instructions dans `AGENTS.md`. Pour
Gemini CLI, ajouter un [GEMINI.md](GEMINI.md) contenant la seule ligne
`@AGENTS.md` si le dépôt utilise le nom de contexte par défaut. Le profil
du projet précise les accès, commandes et environnements nécessaires aux
skills.

## ChatGPT

Si l'espace de travail propose **Plugins → Skills**, créer une archive par
skill et l'importer via **Add → Upload from your computer**. Par exemple,
depuis la racine du clone, cette commande archive la skill et son modèle dans
le dossier temporaire du système. Une fois la skill importée, la sélectionner
avec `@` dans la conversation.

```sh
(cd plugins/socle/skills && zip -r "${TMPDIR:-/tmp}/analyse-critique.zip" analyse-critique)
```

Importer également les skills associées dont la procédure a besoin et fournir
les documents du projet accessibles dans la conversation. Les étapes qui
demandent un dépôt, un shell, une gate ou un environnement distant dépendent
des accès et des outils de la session. Si l'interface Skills est indisponible,
joindre le `SKILL.md`, ses modèles utiles et les consignes de projet à la
conversation pour une utilisation ponctuelle.

## Gemini web

Dans un Gem, reprendre le corps du `SKILL.md` dans les instructions et joindre
ses modèles et les documents de projet nécessaires dans **Connaissances**.
Les skills associées se fournissent également comme documents si la mission
les demande. Le Gem sert de consigne réutilisable. La découverte des skills du
clone et l'accès au poste passent par Gemini CLI.

## Rôles et délégation

Les [fiches de rôle](plugins/socle/agents) sont les définitions natives pour
Claude Code. Hors de Claude Code, utiliser le corps Markdown comme consigne de
mission et charger explicitement les skills du champ `skills`. Par exemple :
« Suis le rôle `conformite-design-system`, charge les skills indiquées dans sa
fiche et rapporte les écarts avec preuves. »

Si la session permet la délégation, transmettre la fiche et le brief à un
sous-agent de l'outil. Pour une revue indépendante, utiliser un sous-agent ou
une session distincte qui n'a pas réalisé le travail. Les champs `model`,
`tools` et `skills` des fiches sont configurés pour Claude Code. Toute
restriction technique, notamment la lecture seule, doit être configurée dans
l'outil qui exécute le rôle.
