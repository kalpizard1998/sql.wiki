
# Create project 





### 1️⃣ Crear un proyecto Rails (si aún no lo tienes)
```
rails new goals -d postgresql -c tailwind

cd goals
```


### Crear la base de datos

Si la base de datos ya existe y quieres reiniciarla:
```
rails db:drop db:create db:migrate
```

db:drop → elimina la base de datos (útil si ya hay tablas con errores)

db:create → crea la base de datos de nuevo

db:migrate → aplica todas las migraciones

### 2️⃣ Generar el scaffold para Goal
```
rails g scaffold Goal name:string
```

Esto hará automáticamente:

Modelo Goal → app/models/goal.rb

Migración para la tabla goals con columna name

Controlador GoalsController con todas las acciones (index, show, new, create, edit, update, destroy)

Vistas (index.html.erb, new.html.erb, edit.html.erb, show.html.erb)

Rutas básicas (resources :goals)

### 3️⃣ Ejecutar la migración
```
rails db:migrate
```

Si hay errores de tabla duplicada, elimina la base de datos y vuelve a crearla:
```
rails db:drop db:create db:migrate
```
### 4️⃣ Revisar y ajustar las rutas

Abre config/routes.rb y asegúrate de tener algo así:
```
Rails.application.routes.draw do
  root "pages#home"   # Página principal

  resources :goals     # Genera todos los helpers: goals_path, new_goal_path, etc.

  get "up" => "rails/health#show", as: :rails_health_check
end
```

resources :goals es lo que hace que goals_path y new_goal_path funcionen correctamente.

### 5️⃣ Crear controlador y página Pages#home
```
rails g controller pages home

```
Esto crea:

app/controllers/pages_controller.rb

app/views/pages/home.html.erb

Ruta get "pages/home" (aunque luego la usamos como root)

### 6️⃣ Enlazar a goals desde home.html.erb

En app/views/pages/home.html.erb:
```
<div class="p-8">
  <h1 class="font-bold text-4xl mb-4">Bienvenido a Goals App</h1>

  <div class="space-x-4">
    <%= link_to "Ver Goals", goals_path, class: "px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600" %>
    <%= link_to "Crear Goal", new_goal_path, class: "px-4 py-2 bg-green-500 text-white rounded hover:bg-green-600" %>
  </div>
</div>
```

goals_path → index de goals

new_goal_path → formulario para crear un nuevo goal

### 7️⃣ Correr el servidor
```
bin/dev
```

Ahora deberías poder:

Abrir http://localhost:3000 → ver la página home con botones

Click en Ver Goals → ir al index de goals

Click en Crear Goal → ir al formulario de creación de goal


























# Aquí tienes la guía mínima para hacer push a GitHub con SSH desde cero:

### 1️⃣ Asegúrate de tener tu clave SSH

```
ssh-add -l
```
 Si no aparece, agrega tu clave:
```
ssh-add ~/.ssh/id_ed25519
```
### 2️⃣ Cambiar el remote a SSH
```
git remote set-url origin git@github.com:TU_USUARIO/REPO.git

```
Verifica:
```
git remote -v
```

Debe mostrar algo que empiece con git@github.com:...

### 3️⃣ Probar conexión con GitHub
```
ssh -T git@github.com

```
Salida esperada:
```
Hi TU_USUARIO! You've successfully authenticated, but GitHub does not provide shell access.
```
### 4️⃣ Hacer push al repositorio
```
git add .
git commit -m "First commit"
git branch -M main
git push -u origin main
```

Con esto ya no necesitas usuario ni contraseña y tu push funcionará directamente usando SSH. ✅
