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

### Asignar direcciones IP a las interfaces seriales de los router.

![image](https://github.com/Ayala217/Proyecto-final/assets/140421850/4bfb5565-bd25-4411-9b07-69659e740145)

##### Fig 11. Pestaña de configuración del router _Claro_

Los detalles sobre las direcciones IP asignadas se encontrarán más adelante en la tabla de direccionamiento.

### Configurar el protocolo _eigrp_

![image](https://github.com/Ayala217/Proyecto-final/assets/140421850/3799ba4d-8ac0-4c28-ada5-1e02cab9fe5a)

##### Fig 12. Configuración del protocolo _eigrp_ en el router _Claro_

El presente protocolo permite el enrutamiento dinámico entre distintas redes IP, funciona mediante la detección de "vecinos" que permiten el aprendizaje dinámico de las características de otros routers[1]. Entiendase _vecinos_ como los routers directamente conectados y con los cuales están dispuestos al intercambio de información[2]. Una vez entendida la funcionalidad del protocolo, es posible describir la funcionalidad del  comando visto en la _Fig 12_, la cual es permitir que las direcciones IP pertenecientes a las  redes _161.130.0.0_ y _11.0.0.0_ accedan a las funcionalidades del protocolo eigrp, de este modo, se ha permitido la comunicación entre distintas redes.

## Red SOHO

El grupo del proyecto realizó el siguiente procedimiento para la configuración de la red con dispositivos IoT:

### Asignar una dirección IP en la pestaña _LAN_ del dispositivo _Home Gateway_

![image](https://github.com/Ayala217/Proyecto-final/assets/140421850/a6504f93-b3eb-4e8f-b6b2-46a247b76136)

##### Fig 13. Home Gateway de la red SOHO

De esta forma, se va a permitir la conexión de dispositivos IoT y terminales al _Home Gateway y posteriormente, al router de la red.

### Desde cada dispositivo IoT, activar el _Home Gateway_ como _IoT Server_

![image](https://github.com/Ayala217/Proyecto-final/assets/140421850/7e773bbd-72ca-452d-b42a-afb2d1e0581e)

##### Fig 14. Dispositivo "Window" de la red SOHO.

### Conectar los nodos terminales de la red al dispositivo _Home Gateway_

![image](https://github.com/Ayala217/Proyecto-final/assets/140421850/b2b70762-0d36-4951-affd-dccd041d654a)

##### Fig 15. Ejemplo de conexión inalámbrica al dispositivo _Home Gateway_

### Verificar que sea posible controlar los dispositivos IoT desde un nodo terminal

![image](https://github.com/Ayala217/Proyecto-final/assets/140421850/3f9b8320-5754-4a33-b4c1-2dc083d25dab)

##### Fig 16. Vista de la aplicación "IoT monitor" desde el dispositivo _Smartphone_

De esta forma se observa que ya es posible tener control sobre los distintos dispositivos IoT, por lo que se podría decir que se ha logrado configurar de forma exitosa la red SOHO, sin embargo, aún no es posible realizar una conexión externa a las demás redes de la topología, por que los siguientes pasos fueron los próximos a realizar:

### Asignar direcciones en el apartado "Internet" del dispositivo _Home Gateway_

![image](https://github.com/Ayala217/Proyecto-final/assets/140421850/8eac8f5f-40f2-4b3e-89c3-913738330dc0)

##### Fig 17. Pestaña Internet 

Los detalles sobre las direcciones IP serán descritas más adelante en la tabla de direccionamiento de la topología de red.

### Desde el dispositivo "Cloud", habilitar la conexión del cable coaxial con el puerto _Ethernet6_ 

![image](https://github.com/Ayala217/Proyecto-final/assets/140421850/6a62f0b7-9671-4572-aeec-171f54675be9)

##### Fig 18. Dispositivo Cloud

De este modo, ya sería posible realizar la conexión entre la red SOHO con las demás redes externas.


## Red de servidores

A continuación se verá observada la configuración de los protocolos DNS y HTTP para la conexión con la página web del hospital.

### Servidor Web

![image](https://github.com/Ayala217/Proyecto-final/assets/140421850/0d17d744-3734-4271-a696-f5e5e4f50bfd)

##### Fig 19. Servidor Web

Para la configuración de la página web del hospital, se introduce el código en html en los distintos archivos dados por el servicio tomando el archivo _index.html_ como el archivo principal.

### Servidor DNS

![image](https://github.com/Ayala217/Proyecto-final/assets/140421850/a191db8f-ed62-4db5-8c16-1be016fee088)

##### Fig 20. Servicio DNS del servidor DNS

Para configurar el servicio DNS con la página alojada en el servidor Web, es necesario ir a la pestaña de servicios del servidor DNS para así introducir el nombre al que le desea colocar a la página web y asignar la dirección IP del servidor Web, de este modo, ya es posible buscar la página mediante el nombre asignado y no por su dirección IP del servidor.

![image](https://github.com/Ayala217/Proyecto-final/assets/140421850/29a87127-c519-4770-b5ae-63fb8ebed3ca)

##### Fig 21. Visualización de la página

La anterior imagen evidencia la búsqueda de la página mediante el nombre asignado en el servidor DNS.

## Tabla de direccionamiento y subneteo

### Tabla de direcciones de la red Hospital

| Dispositivo | Dirección IP | Máscara de subred | Default Gateway |
|--------------|--------------|--------------|---------------|
|   PC4  |  172.17.20.5   | 255.255.255.0    | 172.17.20.1     |
| PC5    | 172.17.20.6    | 255.255.255.0    | 172.17.20.1     |
| PC6    | 172.17.50.5    | 255.255.255.0    | 172.17.50.1     |
| PC7    | 172.17.50.6    | 255.255.255.0    | 172.17.50.1     |
| Printer    | 172.17.60.2    | 255.255.255.0    | 172.17.60.1     |
| Smartphone_Paciente   | 172.17.20.21    | 255.255.255.0    | 172.17.20.1     |
| Wireless_Patient2    | 172.17.20.20    | 255.255.255.0    | 172.17.20.1     |
| Wireless_Doctor    | 172.17.55.21    | 255.255.255.0    | 172.17.55.1     |
| Server-DHCP    | 172.17.55.10    | 255.255.255.0    | 172.17.55.1     |

Cabe recalcar que los nodos terminales PC se les ha asignado de forma dinámica sus direcciones IP mediante el servicio DHCP del servidor.

### Tabla de direcciones de la red de servidores

| Dispositivo | Dirección IP | Máscara de subred | Default Gateway |
|--------------|--------------|--------------|---------------|
|   Server_Web  |  209.174.52.10   | 255.255.255.0    | 209.174.52.1     |
| Server_Tracker    | 209.174.52.12    | 255.255.255.0    | 209.172.52.1    |
| Server_DNS    | 209.174.52.11    | 255.255.255.0    | 209.172.52.1    |

### Tabla de direcciones de la red SOHO

| Dispositivo | Dirección IP | Máscara de subred | Default Gateway |
|--------------|--------------|--------------|---------------|
|   Light(IoT1)  |  192.169.0.101   | 255.255.0.0    | 192.169.0.1     |
|   Door(IoT0)  |  192.169.0.106   | 255.255.0.0    | 192.169.0.1     |
|   Window(IoT2)  |  192.169.0.100   | 255.255.0.0    | 192.169.0.1     |
|   Smartphone_tracker  |  192.169.0.105   | 255.255.0.0    | 192.169.0.1     |
|   Printer  |  192.169.0.110   | 255.255.0.0    | 192.169.0.1     |
|   Laptop  |  192.169.0.109   | 255.255.0.0    | 192.169.0.1     |
|   PC-OF  |  192.169.0.111   | 255.255.0.0    | 192.169.0.1     |
|   Movistar(Fastethernet0/0)  |  200.190.2.1   | 255.255.255.240    | NA     |

### Subneteo de la red hospital

Subneteo para todas las VLAN presentes en la red Hospital

#### Número de usuarios

Máscara de subred (binario): 11111111.11111111.11111111.00000000

Máscara de subred (decimal): 255.255.255.0

Aplicación de la fórmula para hallar el número de usuarios en cada VLAN: 2^8 - 2 = 254 usuarios disponibles

> **Nota:** Cabe recalcar que el grupo del proyecto ha dado una estimación de la cantidad de empleados, pacientes y dispositivos como impresoras y teléfonos que podría tener un hospital y con base a ello, definir la cantidad de usuarios que se consideraría suficiente 

## TCP tracker

*Se realizó la configuración del protocolo TCP en la sección de programming tanto del Smartphone tracker y Server tracker, basándonos en los ejemplos proporcionados por Packet Tracer, en el Smartphone se configuró un TCP client con java script en el cual la información de la PDU era un número generado aleatoriamente entre 30 y 45 para simular la temperatura del paciente en la red SOHO y en el servidor un TCP server con el mismo lenguaje, en este añadimos una alerta que se activa cuando el número/temperatura es mayor a 40.
### Codigo Smartphone


var serverIP = "209.174.52.12";
var serverPort = 1234;
var protocolName = "MyProtocol2";
var pduType = "MyPDU2";
var pduColor = 0xff00ff;

var client;
var count = 0;
var min = 30;
var max = 45;

function setup() {
	// create client
	client = new TCPClient();
	
	// when the client state changes
	client.onConnectionChange = function(type) {
		Serial.println("connection changed: " + type);
	};
	
	// when receiving data
	client.onReceiveWithPDUInfo = function(data, pduInfo) {
		Serial.println("received: " + client.remoteIP()
			+ ":" + client.remotePort() + ", " + data);
		
		pduInfo.addInMessage("I got some data.");
		pduInfo.setAccepted();
	};
	
	// connect to server
	Serial.println(client.connect(serverIP, serverPort));
}

function loop() {
	var randomTemperature = Math.floor(Math.random() * (max - min + 1)) + min;
	var data = "Temperature: " + randomTemperature;

	// create pdu info, set the fields and add a msg
	var pduInfo = new PDUInfo(pduColor)
	pduInfo.setOutFormat(protocolName, pduType, {"type": "REQUEST", "data": data})
	pduInfo.addOutMessage("Temperature data sent: " + data)
	
	client.sendWithPDUInfo(data, pduInfo);
	
	delay(5000);
}

### Código Server

var port = 1234;
var protocolName = "MyProtocol2";
var pduType = "MyPDU2";
var pduColor = 0xff00ff;

var server;
var count = 0;

function setup() {
	// add custom PDU with definition
	Simulation.addCustomPDU(protocolName, pduType, {
		"title": "My PDU2",
		"units": "Bits",
		"unit_marks": [
			16
		],
		"width": 32,
		"fields": [
			{
				"value": "TYPE: {type}",
				"size": 32
			},
			{
				"value": "DATA: {data}",
				"size": 32
			}
		]
	});
	
	// create server
	server = new TCPServer();
	
	// when new client is connected
	server.onNewClient = function(client) {
	
		Serial.println("new client: " + client.remoteIP()
			+ ":" + client.remotePort());
			
		// when the client state changes
		client.onConnectionChange = function(type) {
			Serial.println("connection changed: " + type);
		};
		
		// when receiving data from client
		// when receiving data from client
client.onReceiveWithPDUInfo = function(data, pduInfo) {
    // print it and then disconnect
    Serial.println("received: " + client.remoteIP() + ":" + client.remotePort() + ", " + data);
    
    // Obtener el valor de data de la PDU
    var valor = parseInt(data.split(":")[1]); // Supongo que el formato de data es "TYPE: valor"

    // Verificar si el valor es mayor a 40
    if (valor > 40) {
        Serial.println("¡Temperatura por encima de 40 grados!");
    }

    // add msgs to pdu info and set the out pdu format
    pduInfo.addInMessage("I got some data.");
    pduInfo.addOutMessage("I am sending back the same data.");
    pduInfo.setOutFormat(protocolName, pduType, {"type": "REPLY", "data": data});
    
    // send it back
    client.sendWithPDUInfo(data, pduInfo);
};

	};
	
	// start listening on port
	Serial.println(server.listen(port));
}


## Obstáculos encontrados durante el desarrollo del proyecto

* En un principio se había configurado el dispositivo Switch multicapa como el "router" de la red del hospital, sin embargo, esto dió lugar a numerosos problemas de conexión, pues por ejemplo, las conexiones entre VLAN no funcionaban, por lo que el grupo del proyecto decidió volver a realizar la topología pero esa vez utilizando el switch multicapa como un switch más de la red del hospital y el router _Claro_ como router de dicha red.

* Durante la programación del protocolo tcp para el envío de los pdu del smarthphone tracker y el server tracker se logró llevar la información únicamente hasta el servidor, nos fue imposible realizar el envío de esta nuevamente hacía el hospital para su visualización por los usuarios encargados de esto, por las limitaciones y librerías que maneja Packet Tracer nuestras posibles soluciones a los errores presentados no eran validos.

## Descripción del trabajo en grupo

Durante la realización del presente proyecto se ha trabajado en conjunto para la simulación de la topología de red, es decir, que cada integrante participó activamente en el procedimiento del proyecto, lo que se distingue de anteriores prácticas, puesto que con el fin de optimizar el tiempo en la realización de las prácticas, cada integrante se encargaba de investigar por aparte las soluciones a retos presentados anteriormente para luego, explicar de forma mutua las soluciones que cada participante había encontrado, sin embargo, para la presente práctica se ha decidido realizar dichas tareas de forma conjunta debido a la mayor carga que representaba lo requerido por el presente proyecto.

## Referencias

* [1] Cisco. Introducción a EIGRP. 10 de agosto de 2005: https://www.cisco.com/c/es_mx/support/docs/ip/enhanced-interior-gateway-routing-protocol-eigrp/13669-1.html

* [2] CCNA. Funcionamiento de EIGRP: https://ccnadesdecero.es/funcionamiento-de-eigrp/























