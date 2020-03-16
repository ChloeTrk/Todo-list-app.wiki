# Documentation technique

L'application utilise l'architecture MVC qui est composée de trois types de modules avec des responsabilités différentes: 

* Le Modèle (Model): contient les données de l'application, celles entrées par l'utilisateur et peux les manipuler. Il communique seulement avec le contrôleur. Il gère la création, lecture, mise à jour et la suppression des données.

* La Vue (View): représente la partie visible de l'interface graphique. La vue se sert du modèle, elle contient des éléments visuels et la logique nécéssaire pour afficher les données provenant du modèle. Ici la vue représente le modèle sous plusieurs formes: "All", "Active", "Completed".

* Le Contrôleur (Controller): Il interprète la demande de l'utilisateur en se servant des services qu'offre le modèle. Le contrôleur fournira ensuite les données à la Vue qui les présentera à l'utilisateur.

## Architecture du code 

### index.html
- Entrée de l'application.
### index.css
- Styles pour l'application.

### model.js
- **Class Model**: pour créer une nouvelle instance Model
- **Méthode create**: nouveau modèle de tâche (todo)
- **Méthode read**: trouve un modèle dans le storage et le retourne
- **Méthode update**: mets à jour le Modèle
- **Méthode remove**: supprime le Modèle du storage
- **Méthode removeAll**: supprime tous les modèles du storage
- **Méthode getCount**: compte toutes les tâches (todo)
### view.js
- **Class View**: pour créer une nouvelle instance View
- **Méthode _removeItem**: supprime une tâche (todo)
- **Méthode _clearCompletedButton**: visibilité du bouton "clear completed"
- **Méthode _setFilter**: filtre l'état en "active" ou "completed"
- **Méthode _elementComplete**: État de la tâche (todo) soit complété ou active
- **Méthode _editItem**: affichage lors de l'édition d'une tâche (todo)
- **Méthode _editItemDone**: affichage après édition
- **Méthode _itemId**: Id de la tâche (todo)
- **Méthode bind**: lie les différents événements du Controller  
_newTodo  
removeCompleted  
toggleAll  
itemEdit  
itemRemove  
itemToggle  
itemEditDone  
itemEditCancel_
- **Méthode render**: retourner plusieurs fonctions  
_showEntries_: montre toutes les entrées  
_updateElementCount_: met à jour le nombre de tâches  
_clearCompletedButton_: affiche ou non le bouton clear Completed  
_contentBlockVisibility_: affiche ou non le footer avec les boutons  
_toggleAll_: sélectionne toutes les tâches (todos)  
_setFilter_: filtre l'affichage des tâches (todos) 
_clearNewTodo_: efface les nouvelles tâches  
_elementComplete_: affiche une tâche complété  
_editItem_: montre une tâche qui est modifié 
_editItemDone_: montrera une tâche qui a été modifiée  
### controller.js
- **Class Controller**: pour créer une instance de Controller
- **Méthode setView**: charge la Vue
- **Méthode showAll**: montre toutes les tpaches
- **Méthode showActive**: montre les tâches actives
- **Méthode showCompleted**: montre les tâches complétées
- **Méthode addItem**: créer une nouvelle tâche
- **Méthode editItem**: modifier une tâche
- **Méthode editItemSave**: enregistrer une tâche après édition
- **Méthode editItemCancel**: annulation de modification d'une tâche
- **Méthode removeItem**: supprime une tâche
- **Méthode removeCompletedItems**: supprime les tâches complétées
- **Méthode toggleComplete**: bascule sur les tâches complétés ou non
- **Méthode toggleAll**: bascule toutes les tâches sélectionnées ou non
- **Méthode _updateCount**: mise à jour du nombre de tâches dans le storage
- **Méthode _filter**: filtre les tâches dans le storage soit actives /complétées
### app.js
- initialise l'application et instancie les objets
- **Class Todo**: initialisation du programme et instanciation des objets nécessaires
- **function setView()**: correspond au chargement de la page/vue
### helper.js 
- méthode et fonction utiles pour interagir avec le DOM (alternative à JQuery)
- **function qs()**: querySelector - cible le premier élément html donné en paramètre sous forme de sélecteur CSS
- **function qsa()**: querySelectorAll - cible tous les éléments du DOM ayant le sélecteur CSS passé en paramètre
- **function: $on()** - ajoutera un écouteur d'évènement
- **function: $delegate()** - pose des écouteurs d'événement non pas sur un ancêtre de l'élément HTML ciblé dans le DOM.
- **function: $parent** - récupère l’élément html parent d'un enfant du DOM
### store.js
- gère les données et le stockage dans le storage
- **Class Store**: pour instancier Store
- **Méthode find**: trouver une tâche dans le storage
- **Méthode findAll**: trouver toutes les tâches dans storage
- **Méthode save**: enregistrer une nouvelle tâche dans le storage
- **Méthode remove**: supprime une tâche du storage
- **Méthode drop**: remise à zéro des données dans le storage
### template.js
- le HTML d'une tâche todo
- **Class Template**: le template par défaut d'une tâche (todo)
- **Méthode show**: insère les donnée de la tâche dans le template
- **Méthode itemCounter**: compte les nouvelles tâches (todo)
- **Méthode clearCompletedButton**: affiche le bouton clear completed si il y a au moins une tâche complétée