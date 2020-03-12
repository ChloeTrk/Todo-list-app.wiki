# Correction de bug et optimisation du code

## Les bugs
### 1. La faute de frappe
_controller.js - ligne 89_  
supprimer le "d" en trop  
Controller.prototype.adddItem  
Correction:  
**Controller.prototype.addItem**

### 2. Le conflit éventuel possible entre deux IDs identiques
_store.js - ligne : 93_  
Il existe une methode plus appropriée et évitant tout conflit entre Ids
var newId = "";  
var charset = "0123456789";  
for (var i = 0; i < 6; i++) {  
   newId += charset.charAt(Math.floor(Math.random() * charset.length));  
}  
Correction:  
**updateData.id = Date.now();**

### 3. L'Id manquant
_index.html - ligne 16_  
Ajout de l'Id toggle-all pour pouvoir faire fonctionner correctement le "toggle-all"  
Correction:  
**< input class="toggle-all" id="toggle-all" type="checkbox" >**

### 4. Erreur console 404: impossible de charger la ressource learn.json:1 
Il est possible de créer un fichier learn.json dans le dossier  
OU mettre en commentaire la ligne qui appelle le fichier learn.json (todomvc-common/base.js - ligne 248)  
**//getFile('learn.json', Learn);**

## Amélioration et Optimisation

### 1. Réduction de boucles  
store.js - ligne : à partir de 128  

var todoId;  
for (var i = 0; i < todos.length; i++) {  
  if (todos[i].id == id) {  
    todoId = todos[i].id;  
  }  
}  
for (var i = 0; i < todos.length; i++) {  
  if (todos[i].id == todoId) {  
    if (todos[i].id == id) {  
      todos.splice(i, 1);  
    }  
  }  
}  
Correction:  
for (let i = 0; i < todos.length; i++) {  
  if (todos[i].id === id) {  
    todos.splice(i, 1);  
  }  
}  

### 2. Supression de code
Suppression de code inutile dont l'affichage de l'ID d'un élément supprimé dans la console
var items;  
self.model.read(function (data) {  
  items = data;  
});  
items.forEach(function (item) {  
  if (item.id === id) {  
    console.log("Element with ID: " + id + " has been removed.");  
  }  
});  

### 3. Modernisation du code  
Ajout de classes  
Remplacement de var par const et let  
 