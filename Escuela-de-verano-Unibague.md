#Escuela de verano Unibague

## 1. Algunos pasos previos

Habilitar el repositorio de LCAS:

1. Añadir llave publica de LCAS:

`curl -s http://lcas.lincoln.ac.uk/repos/public.key | sudo apt-key add -`

1. Añadir el repositorio de LCAS:

`sudo apt-add-repository http://lcas.lincoln.ac.uk/repos/release`

1. Actualizar la instalación:

`sudo apt-get update`

1. Instalar el paquete "uol_cmp3641m" que va a servir de base para nuestras tareas:

`sudo apt-get install ros-indigo-uol-cmp3641m`

## 2. Ejecutar simulación

1. Instalar simulación:
 `sudo apt-get install ros-indigo-turtlebot-gazebo`

1. Definir el path al archivo que define la simulación:
 `export TURTLEBOT_GAZEBO_WORLD_FILE=/opt/ros/indigo/share/turtlebot_gazebo/empty.world`

1. Lanzar la simulación:
 `roslaunch turtlebot_gazebo turtlebot_world.launch world_file:=$(rospack find turtlebot_gazebo)/worlds/empty.world`

1. Lanzar RVIZ:
`roslaunch turtlebot_rviz_launchers view_robot.launch`

1. Mover el robot con teclado:
`roslaunch kobuki_keyop keyop.launch`


## 3. Crear simulación personalizada 

1. Añadir objetos

1. Guardar mundo

1. ejecutar simulacion con: `roslaunch turtlebot_gazebo turtlebot_world.launch world_file:=/home/jaime/test.world`

## 4. Crear Mapa

1. `rosrun gmapping slam_gmapping`