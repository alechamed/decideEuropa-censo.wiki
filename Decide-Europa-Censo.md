Bienvenid@ a la wiki de decideEuropa-censo!

Aquí estará toda nuestra política de trabajo y como empezar a trabajar con nosotros.

# Índice
1. Datos del equipo y el proyecto
0. Resumen
0. Introducción y contexto
0. Descripción del sistema
0. Planificación del proyecto
0. Entorno de desarrollo
0. Gestión de incidencias
0. Gestión de depuración
0. Gestión del código fuente
0. Gestión de la construcción e integración continua
0. Gestión de liberaciones, despliegue y entregas
0. Mapa de herramientas
0. Conclusiones y trabajo futuro

# 1. Decide-Europa-Censo

## Grupo 1 (Mañana)

## 1.2 ID de opera: 119

## 1.3 Miembros del grupo:
* Casal Caro, Guillermo: 5
* Chaves Medina, Alejandro: 5
* López Jiménez, Julián: 5
* Ordóñez Medina, Francisco Javier: 5
* Torres Mateo, Jesús: 5
* Vidal Pérez, Antonio: 5

## 1.4 Enlaces de interés


# 2. Resumen
El trabajo realizado en Decide Europa Censo es la gestión del censo, que es básicamente la gente que puede votar en una votación a través de la aplicación. Dos de las mejoras que se han implementado es la importación y exportación de censo a través de hojas de cálculo, ya que el método original era bastante burdo (se debían meter uno a uno en un formulario). Con esta solución se podrá gestionar cualquier volumen de censo rápidamente. Otra mejora es un sistema de filtrado que se hace para los usuarios.

# 3. Introducción y contexto
Como previamente ha sido comunicado, el proyecto elegido ha sido la parte de Censo de Decide. El contexto en el que se desarrolla dicho proyecto es sobre una máquina virtual con Ubuntu instalada en los ordenadores de todos los miembros. Más adelante se explicará todo lo necesario sobre dicha máquina virtual.

# 4. Descripción del sistema
El sistema funciona a través de DJango en una base de datos PostgreSQL. El código está almacenado en Github en un fork de la aplicación original. Hemos desarrollado una metodología de trabajo en Github que se describirá en subsiguientes apartados. En nuestro caso trabajamos en una maquina virtual de Ubuntu que ya tiene preintalado todo lo necesario para empezar.

Los cambios explícitos que se han desarrollado para la aplicación son:
* Modificado Frontend de administración de censo
* Reutilización de censo entre diferentes votaciones
* Filtros para el censo
* Importación de censo desde excel
* Importación de censo de LDAP
* Exportación de censo

# 5. Planificación del proyecto
La distribución de las tareas realizadas por cada miembro del grupo para los cambios descritos anteriormente son:

* Lo primero que se implementó fueron la importación/exportación del censo en Excel, para lo cual Alejandro se documentó e implementó el código y las vistas, Julián lo revisó y lo marcó como HECHO. Las pruebas unitarias las hicieron Julián y Francisco. Para la siguiente mejora del filtrado, Jesús se documentó y realizó el filtro de usuarios que hay en censo. El código restante de reutilización de censo en distintos niveles fue implementado por Francisco, Guillermo y Antonio. Alejandro y Antonio se centraron en investigación y desarrollo de importación del censo desde LDAP. Guillermo y Francisco modificaron la vista del panel de administración del censo. Jesús desarrolló los filttros para el censo.

Por lo tanto a contiuación se definen los mantenedores de cada parte de código y los roles de cada uno de los intengrantes del grupo:

* Casal Caro, Guillermo--> Proyect Manager, mantiene el orden del grupo
* Chaves Medina, Alejandro--> Gestor de configuración, mantiene la parte de import y export
* López Jiménez, Julián--> Issues manager, mantiene la parte de los test
* Ordóñez Medina, Francisco Javier--> Programador, mantiene la parte correspondiente a usuarios en censo
* Torres Mateo, Jesús--> Programador, mantiene la parte de filtrado y FrontEnd
* Vidal Pérez, Antonio--> Programador, mantiene la parte de LDAP


## 5.1 Diario del grupo
La documentación del seguimiento del grupo ha sido redactada y subida en un pdf al cual puedes acceder mediante este enlace: 
https://github.com/alechamed/decideEuropa-censo/blob/DiarioDeEquipo/DecideEuropa-Censo_G1_-_Diario_de_grupo.pdf

# 6. Entorno de desarrollo
Se ha trabajado con un entorno aislado para minimizar posibles trabas con el sistema operativo de cada uno. Nuestro entorno es una máquina virtual de Ubuntu v18.04 que puede ejecutarse con el programa Open-Source: Oracle VM VirtualBox (la última versión).

* Descargar e instalar  VirtualBox: https://www.virtualbox.org/wiki/Downloads
* Descargar la máquina virtual: https://drive.google.com/file/d/1ScfZnikPSpI0NdRfzTzMGzQziJlXBS-e/view?usp=sharing
* Usuarios y contraseñas
  * La contraseña para desbloquear la maquina o para pasar a modo administrador es 'asd'.
  * Credenciales para Postgresql es decide: 'decide'.
  * Credenciales para el admin de la aplicacion es root: 'asd'

## 6.1. Ejecutando Decide y funcionamiento
Para poner en marcha Decide en la maquina tan sólo debes abrir un terminal y ejecutar:
```
sudo su root
asd
cd decideEuropa-censo/decide
pip3 install requeriments.txt -t 
python3 manage.py runserver
```

Para aprender el funcionamiento de Decide se pueden seguir los pasos de:
https://github.com/wadobo/decide/wiki/Como-funciona-Decide

## 6.2. Preparando el entorno para desarrollar la aplicación
Abriendo la aplicación Liclipse, tan sólo tienes que importar un nuevo proyecto desde este Github usando la rama específica de la funcionalidad que vayas a implementar.

# 7. Gestión de incidencias
Para la gestión de incidencias de nuestro proyecto vamos a utilizar la herramienta de gestión de incidencias que nos ofrece GitHub (Issues), ya que también va a ser nuestro gestor de código y nos resultará más cómodo de utilizar, además podemos visualizar en qué commit se solucionó cada incidencia añadiendo a la descripción del commit el número de la incidencia que se soluciona.
Cuando se cree una incidencia interna, el miembro del grupo deberá añadir:
* Título: lo más descriptivo posible.
* Descripción: en ella se desarrollará más el motivo de la incidencia.
* Se asignará a un miembro del grupo encargada para resolverla.
* Se hará uso de las etiquetas, pudiendo pasar por varios estados intermedios hasta su cierre en función de:
    * Temática
        * Documentation
        * Database
        * Code
        * Investigation
    * Prioridad
        * Critical
        * High
        * Medium
        * Low
    * Estado
        * New
        * Accepted (sólo para cambios)
        * Started
        * Fixed
        * Verified
        * Duplicate(cambios y bugs)
        * Wontfix (cambios y bugs)
    * Tipo
        * Enhancement
        * Bug

Cada Issue será situado en un proyecto interno al repositorio, siendo actualizado entre las distintas fases según corresponda a su avance. Las fases son:
* En progreso
* En espera/ con problemas
* En revisión
* Hecho

Todos los miembros podrán abrir una issue cuando vean un error, quieran añadir una nueva funcionalidad o una mejora, y su estado por defecto será New. Si la issue hace referencia a algún problema y se conoce quién es el responsable se asignará a ese responsable automáticamente, y en la descripción de la issue se mencionará al responsable mediante @usuario.

Si no hay responsable se queda sin asignar, se hace una mención a todos los miembros y se llega a un consenso. Una vez consensuado, se asigna.

Una vez que una issue esté asignada, si esa persona no la puede resolver se le asignará a otra persona. Si esta última persona tampoco la puede resolver, el equipo evaluará qué hacer con la issue.

Una vez que la issue haya sido solventada por la persona asignada será revisada al menos por otras dos personas distintas para que el cambio sea aceptado.

Una issue se aceptará después de evaluar  el responsable esté asignado, que tenga temática, tipo y la prioridad. De esto se encargará Julián López Jiménez como mínimo, el cuál es el Issues manager.

Una vez marcada como "Accepted", vemos si hay alguna otra duplicada.

Se marcará como "Started" una vez que el que la tenga asignada la empiece a trabajar.

Se marcará como "Fixed" cuando el que tenga esa issue asignada la haya probado y considere resuelto el problema. 

Entonces, en el Project se cambiará de la columna 'En progreso' a 'Revisión'. En 'To Do' van a es estar las issues marcadas como "New" y "Accepted". En  'En progreso' ó en 'En espera/con problemas' van a estar las marcadas como "Started".

Cuando una issue pase a estado Fixed se reasignará a otro compañero para que la revise. Una vez asignada esta issue pasará a la columna En revisión.

Las issues marcadas como "Wontfixed" se quedarán en la columna de 'En espera/con problemas'. Lo marcará así la segunda que persona que no pueda resolver el problema, y lo pasará a la columna hecho.

Una vez revisada la issue por minimo 2 miembros más del equipo ajenos a los cambios que se han realizado, se pasará al estado "Verified" y a la columna Hecho.

# 8. Gestión de depuración
Usaremos para el desarrollo de código del proyecto un editor de texto que abriremos a partir del terminar y ejecutar el comando:
```
open gedit
```
Una vez guardamos un archivo con extensión como .py o .html, el programa lo reconocerá y 
mostrara el código compilado de forma que se verán los errores de código a depurar. De forma individual, cada uno se ocupara de depurar el código de la funcionalidad del trabajo que esté implementando o mejorando.

# 9. Gestión del código fuente
Para la gestión del código fuente se ha hecho uso de Git y GitHub de la siguiente forma:
* Formato de Commits: Se realizarán commits cuando se aporte algún contenido al proyecto, referente a una Issue. Los commits tendrán la esta forma:

    < Tipo >:<Título del commit>
    
    < Cuerpo del commit >

    < Pie del commit >

* Tipo: Puede tomar los siguientes valores:
    * New
    * Update
    * Delete

* Título: Lo más descriptivo posible.
* Cuerpo del commit: Se describirá de forma más detalla el commit.
* Pie del commit: Indicará la issue a la que hace referencia de la forma:
    * Closes / Refers #número_issue

# 10. Gestión de la construcción e integración continua
El proceso que se usa para la integración continua es sincronizar nuestro proyecto de Github a través de Travis, que pasará los tests y si no hay problemas con estos tests, se sincronizará con Heroku para poder visualizar los cambios en un servidor no local.

# 11. Gestión de liberaciones, despliegue y entregas
Debido a que solo va a haber una entrega no hay un ciclo de entregas definido, tan solo se han ido acometiendo mejoras hasta el fin del plazo. 

# 12. Mapa de herramientas
Las herramientas necesarias y utilizadas para el proyecto ya vienen descritas en la descripción del entorno de Decide.

# 13. Conclusiones y trabajo futuro
Nuestra conclusión es que hemos aprendido que Django es una manera relativamente fácil de crear sistemas. Hemos aprendido a manejarnos de forma muy básica con él. Como futuras mejoras a añadir se podrían enlazar el censo con los usuarios, de forma que en vez de ser un id que se corresponde con el id de los votantes, sea directamente una clave foránea.