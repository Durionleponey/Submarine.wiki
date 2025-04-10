# Résumé coaching 4 
```diff
+ Le groupe peut expliquer et justifier son choix de workflow git.
+ Le groupe peut montrer que tout est en place et que tous les membres du groupes utilisent déjà git pour le projet.

```
## 1. Explication et justification du git workflow utilisé

Nous avons une branche main principale qui ne sert qu'au push d'une version majeure.
Nous avons ensuite une branche dev reprenant l'avancement actuel du projet. Il s'agit d'un ensemble de version mineure qui au total doivent former la version majeure qui sera push vers le main.
Pour finir, chacun travail dans une branche "de sa feature" qu'il créer temporairement le temps de développer son US. Une fois qu'elle a été réalisée et validée, elle sera push vers la branche dev afin d'y implémenter la nouvelle fonctionnalité. La branche de feature est ensuite supprimée.


Nous travaillons comme cela afin d'éviter une implémentation fâcheuse dans la branche main qui sert au déploiement. La branche dev est une branche assez générale qui permet un test globalisé du projet et des features qui lui sont rajoutés une a une. 
Piste d'amélioration : Nous pourrions rajouter encore une branche de test intermédiaire afin d'éviter un commit facheux dans la branche dev elle-même