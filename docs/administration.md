# Réglages d'administration

Réglages à faire une fois dans l'interface GitHub, par un propriétaire de l'organisation. Ils ne sont pas versionnés : cette page en garde la trace.

## Organisation

- [x] Types d'issue : `feature`, `bug`, `refacto`, `documentation`. Le type `epic` existe encore pour les issues déjà créées mais n'est plus utilisé : les regroupements passent par la Milestone. Il peut être désactivé une fois les epics existantes fermées.
- [x] Champs d'issue : `Priority` (P0 à P3), `Effort` (Tiny, Low, High, Massive), `Start date`, `Target date`.
- [x] Dépôt `.github` public : condition pour que ses modèles d'issue et de PR s'appliquent aux autres dépôts, et pour que son workflow de Release puisse être appelé depuis les dépôts privés.

## Dépôt `documentation-interne`

- [ ] Créer les labels de Discussion : `triage: pré-étude`, `triage: attente-info`, `triage: reporté`, `triage: refusé` (en plus de `triage_en_attente`).

## GitHub Project modèle

- [ ] Copier « Toki - Development roadmap » en **« Modèle - Projet »** (menu `…` > Make a copy), sans les éléments.
- [ ] Vérifier les statuts : `Backlog`, `Ready`, `In Progress`, `In review`, `Done`.
- [ ] Afficher les champs d'issue `Priority` et `Effort` dans les vues.
- [ ] Workflows du Project :
  - *Auto-add to project* : actif, filtré sur le dépôt du projet ;
  - *Item added to project* : statut `Backlog` ;
  - *Pull request linked to issue* : statut **`In Progress`** (au lieu de `In review`). Le passage à `In review` se fait à la main au moment de demander la revue ;
  - *Pull request merged* et *Item closed* : statut `Done`.
- [ ] Marquer la copie comme modèle : Settings du Project > *Make template*.
- [ ] Appliquer la même correction du workflow *Pull request linked to issue* sur « Toki - Development roadmap ».

## Dépôts existants

- [ ] Supprimer les copies locales du modèle de PR (`toki`, `sojalink`, `sojadispro`) pour hériter de celui de ce dépôt.
