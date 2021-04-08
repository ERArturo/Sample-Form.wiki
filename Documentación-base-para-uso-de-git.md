git pull
========

### Descripción

Permite validar y descargar cambios que otros usuarios  
ya agregaron al repositorio en la nuve.

### Ejemplo de uso

        git pull

_`Nota`: Usualmente en equipos de trabajo este comando muestra un error de integración cuando anteriormente un miembro del equipo ya ah subido al repositorio en la nuve, cambios en las mismas lineas/posiciones que las que tienes en tu espacio de trabajo_.

git add
=======

### Descripción

Agrega al `stage` los cambios/documentos que  
quieres subir al repositorio en la nuve.

| Parametros | Descripción | 
| ------------- |:-------------:| 
| \[Document\] | Ruta del documento |

### Ejemplo de uso

En este ejemplo se agrega al `stage` el documento foo.php.
```
    git add backend\controllers\foo.php
```

_`Nota`: Se puede utilizar `.` para agregar todos los cambios al `stage`_.

git commit
==========

último paso antes de subir cambios al servidor, sirve para  
empaquetar todos los cambios agregados previamente a `stage`.

_Usualmente es se utiliza con la opción `[-m]` para evitar utilizar el editor de texto VIM que puede ser algo complejo.

| Opciones | Descripción | 
| ------------- |:-------------:| 
| `[-m]` | Una descripción corta del trabajo a empaquetar |

### Ejemplo de uso

Agregando la opción `-m` es necesario en el mismo comando agregar la  
descripción para el empaquetado.

    git commit -m "FEAT: New functionality to FOO module"

_`NOTA`: Es importante agregar el mensaje entre comillas dobles_.

git push
========

### Descripción

Último paso del flujo principal de git, este comando toma los paquetes  
creados con el commando `git commit` y los agrega al repositorio en la nuve  
para que otros usuarios puedan descargarlos con el comando `git pull` es el  
paso más importante ya que cierra el ciclo de vida git y permite al equipo  
más claridad con el trabajo realizado.

### Ejemplo de uso

        git push

_`Nota`: Es importante haber realizado los comandos anteriores para que el comando `git push` pueda efectuar su tarea, de lo contrario devolverá un error._

git status (opcional)
=====================

### Descripcion

Muestra un resumen con los archivos modificados y sus status

| Estatus | Descripción |
| ------------- |:-------------:| 
| `not staged for commit` | Archivos con cambios que aún no han sido procesados por git de ninguna forma | 
| `to be committed` | Archivos en `stage` previos a ser empaquetados por `git commit` |

### Ejemplo de uso

        git status

### Ejemplo de salida de `git status`
```
    On branch master Your branch is ahead of 'origin/master' by 1 commit.  
    (use "git push" to publish your local commits)  
    
    Changes to be committed:  
   (use "git restore --staged <file>..." to unstage)  
       modified: frontend/constants/mocks.js  

    Changes not staged for commit:  
    (use "git add <file>..." to update what will be committed)  
    (use "git restore <file>..." to discard changes in working directory) 
       modified: frontend/package-lock.json  
       modified:   frontend/package.json
```

_`Nota`: En este ejemplo se observa que hay un commit realizado y al que aún no se le ha aplicado el comando `git push` además de las listas con los archivos modificados y sus status._

Glosario
--------

*   `stage`  
    *   Se utiliza el termino stage para referirse a la agrupación de cambios  
        que se utilizarán para realizar posteriormente el empaquetado por medio  
        del commando `git commit`

Notas generales
===============

*   La información mostrada en este documento sirve como base para utilizar  
    git y siempre puede ser complementada por la documentación oficial de git