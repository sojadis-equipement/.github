<!--
Modèle de note de conception (méthode §3.3). Copier en docs/conception/AAAA-MM-JJ-slug.md.
La note est relue et approuvée via une Pull Request. Rester proportionné :
le socle est obligatoire, les sections marquées (optionnel) sont à supprimer si elles n'apportent rien.
-->

# [Titre]

Date : [AAAA-MM-JJ]  
Auteur(s) : [Nom(s)]  
Statut : Brouillon / Approuvée / Livrée  
Source : [Discussion ou issue, avec le Go de la pré-étude s'il y en a eu un]

## 1. Problème et objectif

Quel problème on résout, pour qui, et ce que la version visée doit permettre (5 à 10 lignes).

## 2. Périmètre

Inclus :

- 

Hors périmètre :

- 

## 3. Usages principaux

En tant que [utilisateur], je veux [action], afin de [bénéfice].

1. [étape]
2. [étape]

Résultat attendu : [résultat visible ou mesurable]

## 4. Règles métier

Uniquement les règles qui changeraient le comportement si elles étaient mal comprises.

- 

## 5. Choix techniques

Approche retenue, alternatives écartées (rapidement) et impacts sur l'existant (composants, API, données, droits). Une décision qui doit rester consultable lors d'évolutions ultérieures fait l'objet d'un ADR dans `docs/adr/`.

## 6. Critères d'acceptation

Chaque critère doit pouvoir être vérifié manuellement ou par un test.

- 

## 7. Découpage

Issues à créer, dans l'ordre. Elles sont regroupées dans une Milestone qui reprend le périmètre de cette note.

1. 

## 8. Modèle de données (optionnel)

Entités, relations et champs principaux concernés.

## 9. Permissions (optionnel)

Qui peut voir, créer, modifier, supprimer.

## 10. Interface (optionnel)

Écrans ou composants concernés, actions, états à prévoir (chargement, vide, erreur, sans permission).

## 11. Déploiement et contrôle après mise en production (optionnel)

Migration, reprise de données, ordre des étapes ; ce qui sera vérifié après la mise en production, par qui, quand.

Si une partie du périmètre ne doit être visible qu'une fois l'ensemble terminé, préciser comment elle est masquée d'ici là (les changements partent en production dès qu'ils sont fusionnés).

## 12. Questions ouvertes (optionnel)

À vider avant l'approbation : chaque réponse est intégrée dans la section concernée.

- 
