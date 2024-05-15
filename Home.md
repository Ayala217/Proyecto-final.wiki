# Proyecto final

## Objetivo

El presente proyecto tiene como fin el de poner a prueba todos los conocimientos adquiridos por parte del estudiante en la asignatura de _Redes y comunicación de datos_ mediante la aplicación de un contexto real simulado en la aplicación _Packet Tracer_.

## Procedimiento realizado

En primer lugar, el grupo del proyecto decidió comenzar a montar la topología de red de acuerdo a la siguiente estructura:

![image](https://github.com/Ayala217/Proyecto-final/assets/140421850/dc8a268f-7500-465f-9e13-c2d5ee21adfe)

##### Fig 1. Topología de red requerida para el presente proyecto.

Según lo visto en la estructura presentada anteriormente, es posible destacar dispositivos no usados en anteriores prácticas y simulaciones de red, tales como el Switch multicapa, Home Gateway y los dispositivos IoT (_Internet of Things_), por lo que uno de los retos para el grupo del proyecto, era el de investigar el funcionamiento de dichos dispositivos para su correcta implementación en la simulación.

En siguiente lugar, las configuraciones básicas de cada dispositivo fueron realizadas de forma similar a las anteriores prácticas realizadas durante el semestre, sin embargo, la configuración que más se distingue es la del switch multicapa debido a que es un dispositivo que no se había utilizado anteriormente, por ejemplo, en dicho dispositivo fue necesario aplicar el comando _ip routing_ con el fin de habilitar el enrutamiento IP, de otro modo, la comunicación entre distintas VLAN no funcionaría.

## VLAN

Para la red LAN del hospital se solicita la creación de distintas VLAN, por lo que el siguiente paso fue el de la creación y configuración de las mismas en la red del hospital.

![image](https://github.com/Ayala217/Proyecto-final/assets/140421850/e6c13751-6b6c-431a-98a0-64e3c46a44d8)

##### Fig 2. Distribución de VLAN  en los puertos.

![image](https://github.com/Ayala217/Proyecto-final/assets/140421850/4e26e285-c532-488f-bebe-8188701f4fca)

##### Fig 3. Visualización de las asignaciones de cada puerto del switch 2 a las VLAN.

La anterior imagen evidencia la configuración y asignación de los puestos de un switch de la red LAN del hospital, es posible observar las VLAN:

* Guest, VLAN destinada a pacientes del hospital.
* Internal. VLAN destinada a los empleados del hospital.
* Server-Printer, VLAN destinada al servidor DHCP y a la impresora del hospital.
* VOIP, VLAN destinada al teléfono del hospital.

## Servicio DHCP

Como es bien sabido, el servicio DHCP (Protocolo de configuración dinámica de host) asigna de forma automática y dinámica direcciones IP a los nodos terminales de una topología, de otra forma, sería una pérdida de tiempo no aprovechar este servicio y verse en la obligación de asignar direcciones IP de forma manual cada vez que un usuario requiera conectarse a la red.

Para la implementación del presente servicio fue necesario hacer uso de un servidor dentro de la red LAN del hospital, por lo que después de haberle asignado una dirección IP al dispositivo, se realizó el siguiente procedimiento:

![image](https://github.com/Ayala217/Proyecto-final/assets/140421850/d02c8975-6858-4dae-8ae6-762e70628c6d)

##### Fig 4. Configuración DHCP en el servidor.

1.  Acceder al servicio DHCP desde el servidor. 
2. Asignar la dirección de Default Gateway en función de cada VLAN.
3. Asignar la dirección DNS del servidor.
4. Definir desde que dirección IP se desea que el servicio asigne.
5. Repetir desde el segundo paso para cada VLAN.

## WLC y Punto de Acceso

El presente procedimiento tiene como objetivo el de conectar de forma inalámbrica dispositvos como laptops y smartphones presentes en la red del hospital, por lo que el grupo del proyecto realizó el siguiente proceso:

### Configurar dirección IP, puerta de enlace y máscara de subred para el WLC

![image](https://github.com/Ayala217/Proyecto-final/assets/140421850/dddb9184-2fd1-4bf9-ac34-944f3e55b877)

##### Fig 5. Dispositivo WLC

### Desde un PC, acceder al _Web Browser_ y colocar en el buscador la dirección IP del WLC.

De este modo, es posible acceder a una página web donde se debe diligenciar las direcciones ya configuradas del WLC y así guardar la configuración.

### Desde la configuración del WLC, crear las WLAN según cada VLAN.

![image](https://github.com/Ayala217/Proyecto-final/assets/140421850/ac737acb-884a-4145-9b57-67a7795c3606)

##### Fig 6. Creación de WLAN.

### Crear las interfaces para cada VLAN.

![image](https://github.com/Ayala217/Proyecto-final/assets/140421850/3bf9d07c-8933-4818-9143-12d974b5a965)

##### Pestaña interfaces de la configuración del WLC.

### Verificar que el Punto de Acceso esté conectado con el WLC

![image](https://github.com/Ayala217/Proyecto-final/assets/140421850/b96937f9-8efb-485e-9e94-2e7ed3986ee8)

##### Fig 7. Pestaña "Wireless" de la configuración del WLC.

### Verificar que las WLAN creadas estén presentes en el Punto de Acceso

![image](https://github.com/Ayala217/Proyecto-final/assets/140421850/3358ef6b-bf16-49ed-a0b4-1b961b0b47dc)

##### Fig 8. Punto de Acceso

En caso de que los dos ultimos pasos se hayan logrado, ya es posible realizar la conexión inalámbrica de los dispositivos Smartphone y laptop.

![image](https://github.com/Ayala217/Proyecto-final/assets/140421850/d6a1a25c-e521-46ca-aff7-15e7a1fccfd7)

##### Fig 9. Conexión con los dispositivos inalámbricos al punto de acceso

## Conexiones entre LAN

Después de haber terminado toda la configuración de la red del hospital, el siguiente paso fue el de interconectar las distintas redes de la topología, para ello fue necesario seguir el siguiente procedimiento:

### Implementar el módulo _NM-4A/S_ en cada router

![image](https://github.com/Ayala217/Proyecto-final/assets/140421850/77ccb07d-9cfc-43a7-a3ae-5b83b61821b2)

##### Fig 10. Vista física del router _Hospital_

Dicho módulo tiene la funcionalidad de añadir puertos seriales que permiten la conexión entre redes con una distancia considerable.












