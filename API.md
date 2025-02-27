## Gestion des disponibilités (Admins - Restaurant)
* POST /disponibilites
* GET /disponibilites 
* GET /disponibilites/:id
* PUT /disponibilites/:id

## Gestion des réservations (Clients - Avec ou sans compte)
* POST /reservations
* POST /reservations/guest
* GET /reservations
* GET /reservations/:id
* PUT /reservations/:id
* DELETE /reservations/:id 

## Gestion des tables (Admins - Restaurant)
* POST /tables
* GET /tables
* GET /tables/:id 
* PUT /tables/:id
* DELETE /tables/:id

## [Gestion des utilisateurs (Admins et Clients)](https://github.com/Seat-Ease/BackendAPI/wiki/API:-Gestion-des-utilisateurs-(Admins-et-Clients))
### Clients (Avec compte)
* POST /clients
* GET /clients/:id
* PUT /clients/:id
* DELETE /clients/:id
### Administrateurs (Propriétaires / Managers)
* POST /admins
* GET /admins 
* GET /admins/:id
* PUT /admins/:id
* DELETE /admins/:id
### Employés (Serveurs / Hôtes)
* POST /employes
* GET /employes
* GET /employes/:id
* PUT /employes/:id
* DELETE /employes/:id