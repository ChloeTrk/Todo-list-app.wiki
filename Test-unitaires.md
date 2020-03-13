# Test Unitaires avec Jasmine

Jasmine est utilisé pour effectuer les tests unitaires de l'application.

C'est un framework de test open-source pour JavaScript qui vise à fonctionner sur n'importe quelle plate-forme compatible JavaScript. Sa syntaxe est facile à lire. 

Il y a deux fichiers que nous devons utiliser pour les tests: regroupe les fichiers nécessaires pour les tests.
ControllerSpec.js: ou on créer les tests
SpecRunner.html: qui sert à lancer les tests

Les tests à réaliser:  
l.55: Test si une entrée est présente au démarrage  
l.84: Test si une entrée "Active" est visible  
l.94: Test si une entrée "Completed" est visible  
l.147: Doit mettre en avant le filtre "All" par défaut  
l.157: Doit mettre en avant le filtre "Active" lors du changement vers une vue active  
l.168: Les tâches todos doivent toutes basculer sur "Completed"  
l.184: Doit mettre à jour la vue "toggleAll"  
l.203: Doit ajouter une nouvelle tâche todo au Model  
l.248: Doit supprimer une entrée du Model  