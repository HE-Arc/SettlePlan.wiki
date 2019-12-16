# Routes

| Route                                                       | Action                                        | Controller                          |
|-------------------------------------------------------------|-----------------------------------------------|-------------------------------------|
| /home                                                       | Affichage de la page d'accueil                | HomeController@index                |
| /user/friends                                               | Affichage des amis                            | UserController@friends              |
| /user/friend/accept_demand/{friend_id}                      | Accepter une demande d'ami                    | UserController@acceptDemand         |
| /user/friend/delete_friend/{friend_id}                      | Suppression d'un ami                          | UserController@deleteFriend         |
| /user (Ressource)                                           | Gestion d'un utilisateur                      | UserController                      |
| /tasks (Ressource)                                          | Gestion d'une tâche                           | TaskController                      |
| /tasks/deleteFile/{task_id}/{file_id}                       | Suppression d'un fichier lié à une tâche      | TaskController@deleteFile           |
| categories/{category_id}/tasks/{task_id}/download/{file_id} | Téléchargement d'un fichier lié à une tâche   | TaskController@download             |
| /categories (Ressource)                                     | Gestion d'une catégorie                       | CategoryController                  |
| /user/friend/{user_id}                                      | Affichage des catégories d'un ami             | CategoryController@showUser         |
| user/friend/{user_id}/{category_id}                         | Affichage des tâches d'une catégorie d'un ami | CategoryController@showUserCategory |
