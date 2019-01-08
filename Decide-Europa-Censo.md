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
0. Ejercicio de propuesta de cambio
0. Conclusiones y trabajo futuro

# 1. Decide-Europa-Censo

## Grupo 1 (Mañana)

## 1.2 ID de opera: 127

## 1.3 Miembros del grupo:
* Casal Caro, Guillermo: 5
* Chaves Medina, Alejandro: 5
* López Jiménez, Julián: 4
* Ordóñez Medina, Francisco Javier: 5
* Torres Mateo, Jesús: 5
* Vidal Pérez, Antonio: 5

## 1.4 Enlaces de interés
* TAL TAL TAL

# 2. Resumen
El trabajo realizado en Decide Europa Censo es la gestión del censo, que es básicamente la gente que puede votar en una votación a través de la aplicación. Dos de las mejoras que se han implementado es la importación y exportación de censo a través de hojas de cálculo, ya que el método original era bastante burdo (se debían meter uno a uno en un formulario). Con esta solución se podrá gestionar cualquier volumen de censo rápidamente.

# 3. Introducción y contexto
Como ya se ha dicho el proyecto elegido es el Censo de Decide.

# 4. Descripción del sistema
El sistema funciona a través de DJango en una base de datos PostgreSQL. El código está almacenado en Github en un fork de la aplicación original. Hemos desarrollado una metodología de trabajo en Github que se describirá en subsiguientes apartados. En nuestro caso trabajamos en una maquina virtual de Ubuntu que ya tiene preintalado todo lo necesario para empezar.

Los cambios explícitos que se han desarrollado para la aplicación son:
* Exportación de censo en Excel
* Importación de censo desde Excel

# 5. Planificación del proyecto
La distribución de las tareas realizadas por cada miembro del grupo para los cambios descritos anteriormente son:

* Lo primero que se implementó fueron la importación/exportación del censo en Excel, para lo cual Alejandro se documentó e implementó el código y las vistas, TAL TAL TAL lo revisó y lo marcó como HECHO. Las pruebas unitarias las hizo TAL TAL TAL.

## 5.1 Diario del grupo
TAL TAL TAL Poner reuniones que se han tenido

# 6. Entorno de desarrollo
Se ha trabajado con un entorno aislado para minimizar posibles trabas con el sistema operativo de cada uno. Nuestro entorno es una máquina virtual de Ubuntu v18.04 que puede ejecutarse con el programa Open-Source: Oracle VM VirtualBox (la última versión).

* Descargar e instalar  VirtualBox: https://www.virtualbox.org/wiki/Downloads
* Descargar la máquina virtual: https://drive.google.com/file/d/1ScfZnikPSpI0NdRfzTzMGzQziJlXBS-e/view?usp=sharing
* Usuarios y contraseñas
  * La contraseña para desbloquear la maquina o para pasar a modo administrador es 'asd'.
  * Credenciales para Postgresql es decide: 'decide'.
  * Credenciales para el admin de la aplicacion es root: 'asd'

# 2. Ejecutando Decide y funcionamiento
Para poner en marcha Decide en la maquina tan sólo debes abrir un terminal y ejecutar:
```
sudo su root
asd
cd decideEuropa-censo/decide
python3 manage.py runserver
```

Para aprender el funcionamiento de Decide se pueden seguir los pasos de:
https://github.com/wadobo/decide/wiki/Como-funciona-Decide

# 3. Preparando el entorno para desarrollar la aplicación
Abriendo la aplicación Liclipse, tan sólo tienes que importar un nuevo proyecto desde este Github usando la rama específica de la funcionalidad que vayas a implementar.

# 7. Gestión de incidencias

# 8. Gestión de depuración

# 9. Gestión del código fuente

# 10. Gestión de la construcción e integración continua

# 11. Gestión de liberaciones, despliegue y entregas

# 12. Mapa de herramientas

# 13. Ejercicio de propuesta de cambio

# 14. Conclusiones y trabajo futuro













Inicializando el entorno y el proyecto
Nosotros trabajamos con un entorno aislado para minimizar posibles trabas con el sistema operativo de cada uno. Nuestro entorno es una máquina virtual de Ubuntu v18.04 que puede ejecutarse con el programa Open-Source: Oracle VM VirtualBox.

* Descargar e instalar  VirtualBox: https://www.virtualbox.org/wiki/Downloads
* Descargar la máquina virtual: https://drive.google.com/file/d/1ScfZnikPSpI0NdRfzTzMGzQziJlXBS-e/view?usp=sharing
* Usuarios y contraseñas
  * La contraseña para desbloquear la maquina o para pasar a modo administrador es 'asd'.
  * Credenciales para Postgresql es decide: 'decide'.
  * Credenciales para el admin de la aplicacion es root: 'asd'

Ejecutando Decide y funcionamiento
Para poner en marcha Decide en la maquina tan sólo debes abrir un terminal y ejecutar:
```
sudo su root
asd
cd decideEuropa-censo/decide
python3 manage.py runserver
```

Para aprender el funcionamiento de Decide se pueden seguir los pasos de:
https://github.com/wadobo/decide/wiki/Como-funciona-Decide

Preparando el entorno para desarrollar la aplicación
Abriendo la aplicación Liclipse, tan sólo tienes que importar un nuevo proyecto desde este Github usando la rama específica de la funcionalidad que vayas a implementar.

Gestión de conflictos
Gestión de nuevas funcionalidades
Gestión de issues
__Formato__

abc...

__¿Quién?__

abc...

__¿Cuando?__

abc...

Gestión de commits
Metodología de trabajo
Diario de equipo