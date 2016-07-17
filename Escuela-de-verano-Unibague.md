#Escuela de verano Unibague

## Presentacion en PDF

Descargar de este link: [https://drive.google.com/open?id=0B2bBn3sIAgYRMFQ2akQxaVRSd2c](https://drive.google.com/open?id=0B2bBn3sIAgYRMFQ2akQxaVRSd2c)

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


## Código ejemplo clase

```python
#!/usr/bin/env python

import rospy
#from std_msgs.msg import String
from sensor_msgs.msg import LaserScan

def callback(data):
    print "-----------"
    angle_min=(data.angle_min*180)/3.141592
    angle_max=(data.angle_max*180)/3.141592
    minval = min(data.ranges)
    maxval = max(data.ranges)
    minind = data.ranges.index(min(data.ranges))
    maxind = data.ranges.index(max(data.ranges))
    ang_inc = (((data.angle_max*180)/3.141592) - ((data.angle_min*180)/3.141592))/len(data.ranges)
    print minval, minind
    print maxval, maxind
    print (data.angle_min*180)/3.141592, (data.angle_max*180)/3.141592, ang_inc
    print (minind*ang_inc)-angle_min, (maxind*ang_inc)-angle_min    
    print "++++++++"
    listind=[]
    listind.append(0)
    listind.append(int(len(data.ranges)/3))
    listind.append(int((len(data.ranges)/3)*2))
    listind.append(-1)
    print listind
    for i in range(1, len(data.ranges)):
        print ".................."
        minval = min(data.ranges[(listind[i-1]):(listind[i])])
        maxval = max(data.ranges[listind[i-1]:listind[i]])
        print minval, maxval
#    minval=1000.0
#    maxval=0.0
#    for i in data.ranges:
#        if i < minval:
#            minval=i
#        if i > maxval:
#            maxval=i
#    print minval, maxval


def listener():

    # In ROS, nodes are uniquely named. If two nodes with the same
    # name are launched, the previous one is kicked off. The
    # anonymous=True flag means that rospy will choose a unique
    # name for our 'listener' node so that multiple listeners can
    # run simultaneously.
    rospy.init_node('listener', anonymous=True)

    rospy.Subscriber('/scan', LaserScan, callback)

    # spin() simply keeps python from exiting until this node is stopped
    rospy.spin()

if __name__ == '__main__':
    listener()
```


## Respuesta tarea

`wget https://gist.githubusercontent.com/Jailander/b23fc3c21a85bc35ad48bfdd21234f60/raw/b991faa3210154136377ae74524e54500b7b7868/sensor_laser.py`

## Enviar Comandos al robot

### desde el terminal
```
rostopic pub /cmd_vel_mux/input/teleop geometry_msgs/Twist "linear:
  x: 0.0
  y: 0.0
  z: 0.0
angular:
  x: 0.0
  y: 0.0
  z: 0.2" -r1 
```

### Desde python

**Codigo final de la clase**

`https://gist.githubusercontent.com/Jailander/74c09158f8ca35a2171f1eb7b2b87299/raw/b14ae26a8b8743230ab8f3d31d6d53ddfe4b2db5/send_velocities.py`

`chmod +x send_velocities.py`

## Segmentación de color

[Ir a este link](https://github.com/Jailander/teaching/wiki/CMP3103M#week-3-computer-vision-with-ros-and-opencv)

* Cargar Imagen:
`wget https://raw.githubusercontent.com/LCAS/teaching/indigo-devel/cmp3641m-code-fragments/scripts/opencv_intro.py`

* Recibir Imagen en ROS:
`wget https://raw.githubusercontent.com/LCAS/teaching/indigo-devel/cmp3641m-code-fragments/scripts/opencv_bridge.py`

* Jugar con colores:
`wget https://raw.githubusercontent.com/LCAS/teaching/indigo-devel/cmp3641m-code-fragments/scripts/color_contours.py`

## 3. Crear simulación personalizada 

1. Añadir objetos

1. Guardar mundo

1. ejecutar simulacion con: `roslaunch turtlebot_gazebo turtlebot_world.launch world_file:=/home/jaime/test.world`

## 4. Crear Mapa

1. `rosrun gmapping slam_gmapping`

## 5. Ultima clase

Ejemplo ultima clase:

`wget https://gist.githubusercontent.com/Jailander/b23fc3c21a85bc35ad48bfdd21234f60/raw/3d8755846ed24133d0b2c64672da88db7075cacc/sensor_laser.py`

```PYTHON
a='Izquierda, 19; Derecha, 23; centro,30'
b= a.split(;)
c=[]
d=[]
for i in b:
   temp=i.split(',')
   c.append(temp[0])
   d.append(int(temp[1]))
```