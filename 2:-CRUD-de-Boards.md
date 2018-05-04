# CRUD de Boards
El objetivo de esta parte es poder crear nuevos Boards, obtenerlos, editarlos y borrarlos.

## 1. Scaffold

Corremos el siguiente comando para generar todo lo relacionado con boards.

```bash
$ rails generate scaffold board name

      invoke  active_record
      create    db/migrate/20180504231029_create_boards.rb
      create    app/models/board.rb
      invoke    test_unit
      create      test/models/board_test.rb
      create      test/fixtures/boards.yml
      invoke  resource_route
       route    resources :boards
      invoke  scaffold_controller
      create    app/controllers/boards_controller.rb
      invoke    test_unit
      create      test/controllers/boards_controller_test.rb
```

Si probamos obtener la lista de _boards_ utilizando Postman, cuando hacemos un `GET` a http://localhost:3000/boards vemos que nos devuelve un error, con un mensaje que dice `Migrations are pending`.

Esto es porque es necesario crear la tabla boards en la base de datos.

## 2. Migraciones

Corremos las migraciones pendientes.

```bash
$ rails db:migrate

== 20180504231029 CreateBoards: migrating =====================================
-- create_table(:boards)
   -> 0.0291s
== 20180504231029 CreateBoards: migrated (0.0293s) ============================
```

Podemos hacer el mismo request a http://localhost:3000/boards y comprobar que se solucionó el error y nos devuelve una lista vacía de `Board`s.

Para crear un nuevo `Board` podemos hacer un `POST` a la misma URL, con el siguiente body:

```json
{
  "name": "Super Lista"
}
```

![](https://i.imgur.com/5Lq1QdK.png)

## 3. Tests
Corremos los tests generados por el scaffold.

```bash
$ rails test


Run options: --seed 5939

# Running:

.......

Finished in 0.398575s, 12.5447 runs/s, 17.5626 assertions/s.
5 runs, 7 assertions, 0 failures, 0 errors, 0 skips
```

## 4. Rutas
El scaffold nos generó este archivo de rutas, donde están definidas las rutas asociadas a boards.

```ruby
# config/routes.rb

Rails.application.routes.draw do
  resources :boards
end
```

Con este comando podemos ver las rutas que se generaron:

```bash
$ rails routes

Prefix Verb   URI Pattern                   Controller#Action
boards GET    /boards(.:format)             boards#index
       POST   /boards(.:format)             boards#create
 board GET    /boards/:id(.:format)         boards#show
       PATCH  /boards/:id(.:format)         boards#update
       PUT    /boards/:id(.:format)         boards#update
       DELETE /boards/:id(.:format)         boards#destroy
...
```

## Commit en Git

```bash
git add -A
git commit -m "CRUD de Boards"
```

***

[Siguiente: 1.3. Estilos CSS](https://github.com/wyeworks/rails-workshop-2017-dia-1/wiki/1.3:-Estilos-CSS)
