# Guide pratique de développement

La **méthode de développement informatique** (dans `documentation-interne`, rubrique Méthode) fixe les attendus et les preuves de chaque phase. Ce guide explique comment les produire dans GitHub, avec quels modèles et quelles conventions. Il s'applique à tous les dépôts de l'organisation **sojadis-equipement**. Chaque dépôt peut avoir en plus sa propre documentation (déploiement, architecture…).

| Phase de la méthode | Où | Modèle ou outil |
|---|---|---|
| Collecte et triage (§3.1) | Discussion « Besoins » de `documentation-interne`, ou issue directe | Formulaire de Discussion, [extraits reformulation et triage](extraits-discussions.md), labels `triage: …` |
| Pré-étude (§3.2) | Même Discussion | [Extraits note de cadrage et Go / No-go](extraits-discussions.md#note-de-cadrage-et-go--no-go-méthode-32) |
| Conception (§3.3) | `docs/conception/`, `docs/adr/` du dépôt, issues, Milestone, sous-issues | [Note de conception](../kit/docs/conception/_modele.md), [ADR](../kit/docs/adr/0000-modele.md), [checklist nouveau projet](nouveau-projet.md) |
| Développement (§3.4) | Issue, branche, PR | Modèles d'issue (Feature, Bug) et de PR de ce dépôt |
| Déploiement (§3.5) | GitHub Release | [Workflow de Release](../.github/workflows/release.yml) |
| Suivi (§4) | GitHub Project du dépôt | Types et champs d'issue de l'organisation, [réglages d'administration](administration.md) |

## 1. Collecte et triage

- Une demande arrive par une **Discussion « Besoins »** dans `documentation-interne` (formulaire, ou automatiquement depuis le feedback Toki) avec le label `triage_en_attente`. Ajouter le label `projet: <nom>`.
- Une demande très simple dont le résultat est clair peut être créée directement en **issue** dans le dépôt concerné.
- Si le besoin est ambigu, poster la **reformulation** et attendre la confirmation du demandeur.
- Choisir le **parcours** avec la grille ci-dessous : **une seule réponse « oui » oriente vers le parcours structurant** (pré-étude puis conception). Si toutes les réponses sont « non », le parcours simple s'applique, même pour un besoin volumineux, dont les issues `Massive` sont découpées.

  | # | Question |
  |---|---|
  | 1 | S'agit-il d'un nouveau projet (nouvelle application, nouveau dépôt) ? |
  | 2 | Le besoin ou sa valeur sont-ils trop flous pour savoir quoi réaliser sans investigation ? |
  | 3 | Faut-il une décision ou un engagement hors de l'équipe (autre service, budget, délai) ? |
  | 4 | Le changement touche-t-il des données, des droits ou des interfaces avec d'autres outils, d'une façon difficile à défaire ou que l'équipe ne sait pas encore traiter ? |
  | 5 | Faut-il une conception d'ensemble (plusieurs composants, choix technique durable) avant de pouvoir découper le travail en issues ? |

- Poster la **décision de triage**, poser le label correspondant et retirer `triage_en_attente`. Pour un parcours simple : créer l'issue, y mettre le lien vers la Discussion (`Source :`), puis fermer la Discussion.

## 2. Pré-étude et conception (parcours structurant)

- Poster la **note de cadrage** dans la Discussion, puis la **décision Go / No-go** avec le décideur et le motif, et la marquer comme réponse.
- Après un Go : pour un nouveau projet, suivre la [checklist nouveau projet](nouveau-projet.md).
- Copier le modèle en `docs/conception/AAAA-MM-JJ-slug.md`, le remplir et ouvrir une PR : l'approbation de cette PR vaut approbation de la note. Une décision d'architecture durable va dans un ADR (`docs/adr/NNNN-slug.md`).
- Créer une **Milestone** qui reprend le périmètre de la note, avec un lien vers la note dans sa description, puis y rattacher les issues du découpage. La Milestone sert à suivre l'avancement du périmètre : elle ne retient pas les changements, qui partent en production dès qu'ils sont fusionnés. Elle est fermée quand toutes ses issues sont terminées.
- Une issue trop grosse (Effort `Massive`) est découpée en **sous-issues**, qui restent dans la même Milestone.

## 3. Suivi dans le Project

Chaque issue porte un **type** (`feature`, `bug`, `refacto`, `documentation`), une **Priority** (P0 à P3) et un **Effort** (Tiny, Low, High, Massive), dans la barre latérale. Un Effort `Massive` est découpé en sous-issues avant de passer en `Ready`. Les issues d'un même périmètre sont regroupées dans une Milestone ; le type `epic` n'est plus utilisé.

| Statut | Qui le met | Quand |
|---|---|---|
| `Backlog` | Automatique | Issue ajoutée au Project |
| `Ready` | À la main | La *Definition of Ready* du modèle d'issue est remplie |
| `In Progress` | Automatique | Une PR est liée à l'issue (ou à la main au démarrage) |
| `In review` | **À la main** | Au moment de demander la revue |
| `Done` | Automatique | PR fusionnée ou issue fermée |

## 4. Développement

### Branches

`<type>/<numéro-issue>-<slug-court>`, par exemple `feat/42-dashboard-filters`, `fix/57-sidebar-crash`. Sans issue, on omet le numéro : `chore/lint-cleanup`.

Types (alignés sur les Conventional Commits) : `feat`, `fix`, `chore`, `refactor`, `docs`, `test`, `perf`, `ci`.

### Commits et titre de PR

Conventional Commits, en anglais : `<type>(<scope optionnel>): <description>`, par exemple `feat(auth): add password reset flow`.

Le **titre de la PR** suit le même format : la PR est fusionnée en squash, son titre devient le commit sur `main` puis une ligne de la Release (`feat` dans « Nouveautés », `fix` dans « Corrections », le reste dans « Autres changements »). Les commits intermédiaires n'ont pas besoin d'être parfaits.

### Cycle

1. Prendre une issue `Ready`, se l'assigner, créer la branche depuis `main`.
2. Ouvrir la PR en **Draft** dès le premier commit poussé, avec `Closes #N` : l'issue passe en `In Progress` et la personne qui relit peut suivre l'avancement.
3. Compléter la description au fil de l'eau, en particulier la **vérification des critères d'acceptation** et, si besoin, la section **Déploiement** (actions en production, contrôle après mise en production).
4. Quand la *Definition of Done* du modèle est remplie et la CI verte : passer la PR en *Ready for review*, demander la revue et déplacer l'issue en `In review`.
5. Le code owner, ou le relecteur habilité selon les règles du dépôt, approuve. Fusion en **squash & merge**.

### Taille des PR

Indicativement moins de ~400 lignes changées (hors fichiers générés et lock files). Une feature plus grosse est découpée en plusieurs issues et PR successives.

## 5. Déploiement

Chaque mise en production en **production** crée une **GitHub Release**. C'est la trace de déploiement de la méthode et le changelog du projet. La préproduction n'est pas tracée.

- **Version** : `vAAAA.MM.JJ`, date de la mise en production ; `.2`, `.3`… pour une deuxième mise en production le même jour.
- **Titre** : `vAAAA.MM.JJ — <titre clair en français>`, saisi au lancement.
- **Contenu** : les « Points clés » en français (facultatifs), puis la liste des commits depuis la Release précédente, regroupés par type, avec le lien vers chaque PR.

Comment la créer :

- **Déploiement par workflow** : le workflow de déploiement appelle le workflow réutilisable `sojadis-equipement/.github/.github/workflows/release.yml@main` après un déploiement réussi (exemple : `deploy-production.yml` de toki, qui demande le titre au lancement).
- **Déploiement manuel** : juste après la mise en production, lancer le workflow **Release** depuis l'onglet Actions du dépôt (copié depuis le [kit](../kit/.github/workflows/release.yml)), avec le titre.

Après la mise en production :

- Si la PR prévoyait un **contrôle après mise en production**, l'effectuer puis modifier la Release pour ajouter : `Contrôle après MEP : OK / KO, par @…, le AAAA-MM-JJ, <remarques>`.
- Informer le demandeur si c'est utile : lien vers la Release, ou canal habituel (pour toki, le changelog intégré à l'application).
