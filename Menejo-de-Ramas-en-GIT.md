### Creación de una Rama
Todas las ramas se deben crear a partir de master, con el comando:
`$ git checkout -b nombre_de_la_rama`

### Nomenclatura de las ramas:
El nombre de las ramas debe tener la siguiente sintaxis:
`tipo/prioridad/dificultad/estado/modulo/#numero_de_isue/tareaRealizar`

**Ejemplo**: `error/paginaIndex/#333/solucionoProblemasResponsive`

### Información de una rama
La principal herramienta para determinar qué archivos están en qué estado es el comando `git status`.
El comando devuelve en nombre de la rama en la que estamos y el estado de los archivos para un futuro commit.

Para ver los commit realizados dentro de una rama se debe utilizar el comando `git log`. Con esto veremos una lista cronologica de los commit realizados dentro de la rama, donde se muestra el head del commit (string md5), el autor de commit, la fecha de realizado el commit y el titulo.

### Enviar cambios al repositorio remoto 
Pasos a seguir para subir los cambios al repositorio publico y remoto del proyecto:

1. Verificar con `git status` que estemos en la rama correcta y que los archivos que devuelve el comando son los modificados por nosotros.
2. Estando seguros que estamos en nuestra rama, añadimos los archivos al área de ensayo con el comando `git add .` 
3. Teniendo los archivos tomados desde el área de ensayo, los agregamos al commit con el comando `git commit -m "breve descripción de las tareas realizadas"` . El comando `git commit` toma automáticamente los archivos modificados del área de ensayo y los coloca dentro del commit.
4. Creado el commit, solo debemos enviarlo al repositorio remoto con el comando `git push origin nombre_de_la_rama` , luego este comando nos pedirá ingresar nuestro usuario y contraseña del repositorio remoto (en este caso github.com)
5. Por ultimo, volvemos a realizar `git status` para verificar que todo haya salido bien.

### Algunas utilidades
### Deshacer commit 
Muchas veces es necesario deshacer los commits que hemos realizado. Por ejemplo, una de las acciones más comunes a deshacer es cuando confirmamos un cambio antes de tiempo y olvidamos agregar algún archivo, o nos equivocamos en el mensaje de confirmación. 

Para deshacer un commit ya realizado **PERO NO PUSHEADO**, utilizamos en comando `git commit --amend` , el cual deshace el commit pero no elimina o vuelve atras los archivos modificados.

### Sitios de consulta sobre GIT:
[git - la guía sencilla](http://rogerdudler.github.io/git-guide/index.es.html)

[Documentación Oficial](https://git-scm.com/)
