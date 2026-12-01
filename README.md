# Personnaliser GitHub Copilot avec les fichiers .md

Dépôt d'entraînement de la formation **GitHub Copilot (GH-300)**.
Il reprend l'exercice officiel GitHub Skills [« Customize your GitHub Copilot experience »](https://github.com/skills/customize-your-github-copilot-experience) (licence MIT, voir `LICENSE`) : un petit site d'enseignant qui publie des devoirs de programmation.

## Deux branches

| Branche | Contenu | Pour quoi faire |
|---|---|---|
| `main` | Les fichiers de personnalisation **déjà créés** | Refaire la démo vue en formation |
| `exercice` | Le projet **sans** ces fichiers | Les créer vous-même, étape par étape |

## Prérequis

- VS Code à jour avec GitHub Copilot, connecté à votre compte
- Node.js (le skill lance deux petits scripts)
- Optionnel : l'extension **Live Preview** pour afficher le site

## Mise en place

```bash
git clone [https://github.com/jihenboukaddida-web/copilot-personnalisation-demo7.git](https://github.com/rafane/copilot-personnalisation-demo7.git)
cd copilot-personnalisation-demo7
code .
```

Dans Copilot Chat : session **Copilot**, mode **Agent**, permissions **Manual** (vous validez chaque action).

## Ce que contient la branche `main`

| Fichier | Rôle | Quand il agit |
|---|---|---|
| `AGENTS.md` | La notice du projet : objectif, structure, règles | À chaque requête |
| `.github/instructions/assignments.instructions.md` | Règles ciblées sur les devoirs (`applyTo: "assignments/**/*.md"`) | Quand on travaille sur un fichier qui correspond |
| `.github/skills/new-assignment/` | Une procédure réutilisable, avec ses scripts | Quand la demande correspond, ou avec `/new-assignment` |
| `.github/agents/assignment-brainstorming.agent.md` | Un agent spécialisé dans la recherche d'idées | Quand vous le choisissez dans la liste |

Attention à la casse : `AGENTS.md` et `SKILL.md` s'écrivent en majuscules.

## Les 4 étapes

**0. Voir ce que Copilot a trouvé** — `Ctrl+Shift+P` › **Chat: Open Customizations**.

**1. AGENTS.md** — nouveau chat :
```text
Briefly explain this project to me
```
À observer : la réponse se termine par « — Vérifié avec AGENTS.md » et le fichier apparaît dans **References**.

**2. Instructions ciblées** — ouvrez `assignments/games-in-python/README.md`, puis :
```text
Update this assignment file to follow the project standards and template structure
```
À observer : le fichier est réorganisé selon `templates/assignment-template.md`, et `assignments.instructions.md` apparaît dans References. Relisez le diff avant d'accepter.

**3. Le skill** — nouveau chat :
```text
/new-assignment Data Structures in Python - lists, dictionaries, sets, and tuples
```
Autorisez l'exécution du script Node quand Copilot le demande.
À observer : un nouveau dossier dans `assignments/`, et `config.json` mis à jour par le script.

**4. L'agent** — nouveau chat, choisissez **Assignment Brainstorming** dans la liste des agents :
```text
What should I teach next?
```
À observer : il analyse les devoirs existants, recommande un sujet et ne modifie aucun fichier.

## Revenir à l'état de départ

```bash
git checkout . && git clean -fd
```
(Supprime vos modifications et les fichiers créés pendant l'essai.)

## Branche `exercice` : créer les fichiers vous-même

```bash
git checkout exercice
```
Suivez les étapes 1 à 4 de l'[exercice officiel](https://github.com/skills/customize-your-github-copilot-experience) (dossier `.github/steps`), en travaillant directement dans votre clone. À l'étape 1, vous pouvez créer `AGENTS.md` à la racine au lieu de `.github/copilot-instructions.md` : un seul des deux suffit.

## À retenir

- Une consigne oriente Copilot, elle ne garantit rien : relisez toujours le résultat.
- Ces fichiers sont du code d'équipe : versionnés, relus en pull request.
- Commencez par un seul fichier d'instructions, court. Ajoutez un skill ou un agent quand vous répétez la même demande.
