# Checklist : nouveau projet

À suivre à la création d'un dépôt, après le Go de la pré-étude (méthode §3.3).

- [ ] Créer le dépôt dans l'organisation **sojadis-equipement**. Ne pas y ajouter de modèle d'issue ni de PR : ceux de ce dépôt `.github` s'appliquent automatiquement.
- [ ] Copier le contenu de [`kit/`](../kit) à la racine du dépôt :
  - `docs/conception/_modele.md` : modèle de note de conception ;
  - `docs/adr/0000-modele.md` : modèle d'ADR ;
  - `.github/workflows/release.yml` : uniquement si la mise en production est manuelle. Si elle passe par un workflow, appeler le workflow réutilisable à la fin de celui-ci (exemple : `deploy-production.yml` de toki).
- [ ] Documenter la stratégie et les instructions de déploiement dans le README ou dans `docs/`.
- [ ] Créer le GitHub Project en copiant le modèle **« Modèle - Projet »** (Projects > New project > onglet Templates), puis le lier au dépôt.
- [ ] Ajouter le label `projet: <nom>` dans `documentation-interne`, pour rattacher les Discussions « Besoins ».
- [ ] Rédiger la première note de conception dans `docs/conception/` et l'approuver par une PR.
- [ ] Créer la Milestone du périmètre de la note (lien vers la note dans sa description) et y rattacher les issues du Backlog.
