# Documentation technique

L'application utilise l'architecture MVC qui est composé de trois types de modules avec des responsabilités différentes: 

* Le Modèle (Model): contient les données de l'application, celles entrées par l'utilisateur et peux les manipuler. Il communique seulement avec le contrôleur. Il gère la création, lecture, mise à jour et la suppression des données.

* La Vue (View): représente la partie visible de l'interface graphique. La vue se sert du modèle, elle contient des éléments visuels et la logique nécéssaire pour afficher les données provenant du modèle. Ici la vue représente le modèle sous plusieurs formes: "All", "Active", "Completed".

* Le Contrôleur (Controller): Il interprète la demande de l'utilisateur en se servant des services qu'offre le modèle. Le contrôleur fournira ensuite les données à la Vue qui les présentera à l'utilisateur.

## Architecture du code 

### index.html
- Entrée de l'application.
### index.css
- Styles pour l'application.

### model.js
- **Class Model**: Créera une nouvelle instance Model
- **Méthode create**: Nouveau modèle Todo
- **Méthode read**: Trouve et retourne un des Modèles dans le stockage
- **Méthode update**:	Mets à jour le Modèle ID /Data
- **Méthode remove**:	Supprime le Modèle du localStorage
- **Méthode removeAll**: Supprime tous les modèles du localStorage
- **Méthode getCount**: Comptabilise tous les todo
### view.js
- **Class View**: Nouvelle instance View
- **Méthode _removeItem**: Supprime le todo
- **Méthode _clearCompletedButton**: Visibilité bouton Clear Completed
- **Méthode _setFilter**: Filtre l'état Active ou completed
- **Méthode _elementComplete**: État du todo complété = rayé ou non
- **Méthode _editItem**: Affichage lors de l'édition d'un item + class "editing"
- **Méthode _editItemDone**: Affichage normal après édition + cxl class "editing"
- **Méthode _itemId**: Id de l'item
- **Méthode bind**: Va lier différents événements définis dans le Controller  
_newTodo  
removeCompleted  
toggleAll  
itemEdit  
itemRemove  
itemToggle  
itemEditDone  
itemEditCancel_
- **Méthode render**: Va retourner différentes fonctions  
_showEntries_: Qui montrera toutes les entrées  
_updateElementCount_: Qui mettra à jour le nombre d'entrée  
_clearCompletedButton_: Qui affichera ou non le bouton clear Completed  
_contentBlockVisibility_: Qui affichera ou non le footer avec les boutons  
_toggleAll_: Qui basculera sur un affichage sélectionné tous les todos  
_setFilter_: Qui filtrera l'affichage des items  
_clearNewTodo_: Qui effacera nouvelles entrées  
_elementComplete_: Qui affichera un item completé  
_editItem_: Qui montrera un item qui est édité  
_editItemDone_: Qui montrera un item qui a été édité  
### controller.js
- **Class Controller**:instancie le Controller
- **Méthode setView**: Charge et initialise la Vue
- **Méthode showAll**: Montre tous les items
- **Méthode showActive**: Montre les items Actifs
- **Méthode showCompleted**: Montre les items complétés = rayé
- **Méthode addItem**: Créer un Nouvel item
- **Méthode editItem**: Édition d'un item
- **Méthode editItemSave**: Enregistrement Item après édition
- **Méthode editItemCancel**: Édition item : annulé
- **Méthode removeItem**: Supprime un item
- **Méthode removeCompletedItems**: Supprime items Complétés
- **Méthode toggleComplete**: Bascule sur item complétés ou non Checkbox
- **Méthode toggleAll**: Bascule tous les items Sélectionnés ou non
- **Méthode _updateCount**: MAJ du nombre d'items du localStorage
- **Méthode _filter**: filtre item dans localStorage actif /complété
### app.js
- inhitialise l'application et instances les objets
- **Class Todo**: Initialise le programme et instancie les Objets nécessaires
- **function setView()**: Changement de la Vue : chargement page + nouvelle URL
### helper.js 
- méthode et fonction utilitaires pour interagir avec le DOM (alternative à JQuery)
- **function qs()**: querySelector - Cible le premier élément html donné en paramètre sous forme de sélecteur CSS
- **function qsa()**: querySelectorAll - Ciblera tous les éléments du DOM ayant le sélecteur CSS passé en paramètre
- **function: $on()** - Ajoutera un écouteur d'évènement
- **function: $delegate()** - Permet de poser des écouteurs d'événement non pas sur l'élément HTML ciblé, mais sur l'un de ses ancêtres dans le DOM.
- **function: $parent** - Récupérera l’élément html parent d'un enfant du DOM
### store.js
- gère les données et le stockage dans le Local Storage
- **Class Store**: instancie Store
- **Méthode find**: Permet de trouver un item dans le localStorage
- **Méthode findAll**: Permet de trouver tous les items dans le localStorage
- **Méthode save**: Permet d'enregistrer un nouvel item dans le localStorage
- **Méthode remove**: Supprime un item du localStorage
- **Méthode drop**: Permet la remise à zéro des données dans le localStorage
### template.js
- le HTML d'une tâche todo
- **Class Template**: Défini le template par défaut d'un todo
- **Méthode show**: Insère dans le template les données du todo
- **Méthode itemCounter**: Comptera les nouveaux item : todo
- **Méthode clearCompletedButton**: Affichera le bouton clear completed si + de 0 todo completed