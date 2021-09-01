Cómo subir contenido al repositorio oficial del proyecto grupal a través de GitHub.

1. El dueño del repositorio oficial crea el repositorio en su cuenta personal.
2. Los desarrolladores del proyecto, exceptuando al dueño, creen un _fork_ del proyecto.

__Nota__: `Fork` es una copia del repositorio oficial
          `Branch`es una rama de trabajo individual

# 1. Clonar el repositorio 

Se debe clonar el repositorio para generar un repositorio local en el ordenar personal. 

> git clone <url_oficial>

1. Se busca el usuario y repositorio a copiar. Se copia la url.
2. Abrir la terminal en una dirección de interés y utilizar el comando
> git clone url

# 2. Administrar el repositorio local

__ Se gestiona la primera vez__ Se gestiona el repositorio para vincular la cuenta "personal" (fork) y crear ramas de trabajo `branch`

1. Abrir la terminal en una dirección de interés

2. Utilizar el comando 
> git remote -v 
Opcional- Para observar direcciones remotas

3. Crear conexión con el fork personal con el comando
> git remote add fork <url_fork_personal>

4. Crear la rama de trabajo personal y acceder a ella

> git checkout -b <nombre_de_la_rama>

Solo crear la rama

> git branch <nombre_de_la_rama> 

Ver las ramas

> git branch


# 3. Construir el Pull Request

El comando _pull request_ permite subir contenido a la rama master del repositorio oficial

__Rama master:__ La principal del trabajo o del proyecto. Tiene las versiones oficiales del proyecto 

Ejemplo: ecommerce
v0.1 -> Comando usuarios: administrador y cliente.
v0.2 -> Comando productos: Crear productos y gestionarlos
v0.3 -> Pasarela de pagos

v1.0 -> Quejas y reclamos

Crear el pull request

Teniendo un desarrollo listo para subir al repositorio oficial, se emplean los comandos:

1. Añadir contenido

> git add .

2. Comentar el desarrollo efectuado

> git commit -m "comentario"

3. Subirlo a la rama de trabajo en el repositorio copia:

> git push fork <nombre_de_la_rama>

4. Acceder al repositorio y solicitar el _pull request_






