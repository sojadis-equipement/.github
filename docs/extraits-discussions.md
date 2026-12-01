# Extraits à coller dans les Discussions

Les réponses enregistrées (*saved replies*) de GitHub sont personnelles : ces blocs sont à copier depuis cette page. Chaque décision s'accompagne du label correspondant sur la Discussion, et du retrait de `triage_en_attente`.

## Reformulation (méthode §3.1, étape 2)

À utiliser quand le besoin est ambigu ou a été interprété.

```markdown
### Reformulation

Voici ce que nous avons compris :

- **Besoin** : 
- **Résultat attendu** : 
- **Hors périmètre** : 

@demandeur, peux-tu confirmer ou corriger ? Sans retour, la demande reste en attente d'information.
```

Label : `triage: attente-info` jusqu'à la confirmation.

## Décision de triage (méthode §3.1, étape 3)

```markdown
### Décision de triage

- **Décision** : accepté en parcours simple / orienté en pré-étude / en attente d'information / reporté / refusé
- **Parcours** : simple / structurant (question n°… de la grille)
- **Motif** : 
- **Suite** : issue #… / note de cadrage à rédiger / information attendue : … / à revoir le … 
- **Retour au demandeur** : @… (canal : GitHub / mail / oral)
```

| Décision | Label | Suite |
|---|---|---|
| Accepté en parcours simple | aucun | Créer l'issue, la lier, fermer la Discussion |
| Orienté en pré-étude | `triage: pré-étude` | Rédiger la note de cadrage ci-dessous |
| En attente d'information | `triage: attente-info` | Revoir au prochain triage |
| Reporté | `triage: reporté` | Préciser quand revoir la demande |
| Refusé | `triage: refusé` | Fermer la Discussion avec le motif |

## Note de cadrage et Go / No-go (méthode §3.2)

À proportionner aux enjeux : les lignes marquées (selon enjeux) peuvent être supprimées.

```markdown
### Note de cadrage

- **Problème** : 
- **Valeur attendue** : 
- **Périmètre** : inclus … / exclu …
- **Parties prenantes** : 
- **Contraintes et risques** (selon enjeux) : 
- **Pistes** (selon enjeux) : 
- **Ordre de grandeur de l'effort** (selon enjeux) : 
- **Décideur** : @… (et responsables concernés si la décision engage un autre service, un budget ou un délai)
```

```markdown
### Décision : Go / No-go

- **Décision** : Go / No-go
- **Décideur** : @…
- **Date** : AAAA-MM-JJ
- **Motif** : 
- **Suite** : note de conception à rédiger dans <dépôt> / demande close
```

Marquer le commentaire de décision comme réponse (`Mark as answer`) pour le rendre visible en tête de la Discussion. Un No-go clôt la Discussion avec le label `triage: refusé`.
