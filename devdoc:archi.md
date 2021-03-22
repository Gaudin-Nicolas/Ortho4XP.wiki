# Notes sur l'architecture

## Motivation

Ortho4XP est un projet amateur qui a été écrit pour remplir un objectif précis, puis amendé pour de nouvelles fonctionnalités, sans vision architecturale globale. Il est difficilement maintenable et les améliorations ne sont pas des plus aisée.

Son objectif global se prête bien à une approche modulaire.

## Progressivité

Ce document décrit l'architecture cible. Pour ne pas se lancer dans un objectif inatteignable, la base de code existante sera conservée, et éventuellement maintenue si la charge de travail reste raisonnable (au moins sous Linux et dans mes cas d'usage, pour le reste tout dépendra des contributions externes).

Tout nouveau développement devra être réalisé dans l'architecture cible en maintenant la compatibilité avec l'existant.

Par convention, le répertoire de travail de l'architecture cible devra être le répertoire principal utilisé par l'ancienne base de code. Cela aura comme effet de bord que la génération finale d'une tuile par la nouvelle architecture la rendra invisible depuis l'interface.

## Architecture cible

Deux principes doivent être mis en œuvre:
* Modularité
> Un module est un traitement spécifique sur une tuile passée en paramètre. Il postule la présence de `Path` dans le dossiers de tuiles, que sont les `Requires`, et produit d'autres `Path` en résultat que sont les `Provides` du module.
* Autonomie
> Tout fichier `.py` dans le répertoire `modules/` doit être exécutable et fournir une fonction `main` qui prend les arguments à l'image de l'exécutable. Cette fonction retourne `0` en cas de succès du traitement.

C'est donc l'exécution d'une série de modules qui permettra d'aboutir à la production de la tuile finale, exploitable directement par X-Plane. Chaque module fournit un ou plusieurs `Path` nécessaires aux modules qui lui succèdent dans les traitements.