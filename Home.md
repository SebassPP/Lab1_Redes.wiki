# LABORATORIO #1 

Juan Sebastián Pardo, Juan Manuel Parrado y Juanita Sarmiento 

## PROBLEMA 

¿Cómo permitir que Jaimito Pérez y sus familiares puedan navegar por la página Web cisco.com, desde su casa, desde sus computadores personales y teléfonos celulares, utilizando una red y comunicación de datos? 


## MARCO TEÓRICO 

### IP ADRESS:  

Castillo defina una dirección IP como un número asignado a cada aparato conectado a 		Internet que permite identificar el destino del tráfico por la web en todo el mundo, en 		otras palabras, una IP es una dirección única que identifica a un dispositivo en la red, la 	definición literal define “Protocolo de Internet”, que es el conjunto de reglas que rigen el 	formato de los datos enviados atreves de una red. (1) 

### Subnet mask: 

Las máscaras de red y subred son ambas un número que se encuentra en el intervalo 	[	0,32] 	y el cual se sitúa en la dirección IP subdividiendo los bits de dicha dirección a un 	lado o a otro de la máscara. La máscara de red indica que todos los bits que queden a su 	izquierda no podrán ser modificados, ya que son estos los que definen la dirección IP de la 	propia 	red; aquellos bits que se encuentren a la derecha de esta mascara son aquellos 		que se encuentran disponibles para asignar a diferentes subredes o dispositivos que compartan la misma dirección IP. (2) 

### DNS:  

El sistema de nombres de dominio (DNS) es un sistema de bases de datos distribuidas que 	permite gestionar los nombres de host y las direcciones de protocolo de Internet (IP) 		asociadas a ellos. Con el DNS, puede utilizar nombres simples para localizar un host, en lugar de tener que utilizar las direcciones IP (por ejemplo, 		192.168.12.88 en IPv4, o 2001:D88::1 en IPv6). (3) 

### Default Gateway: 

La puerta de enlace predeterminada es el dispositivo de red que puede enrutar el tráfico a 	otras redes. Es el router que puede enrutar el tráfico fuera de la red local. La puerta de 		enlace es la computadora que dirige el tráfico desde una estación de trabajo a la red 		externa que está sirviendo las páginas web. Una puerta de enlace predeterminada es el 	nodo en una red de computadoras que utiliza la Familia de protocolos de internet que 		sirve como host de reenvío a otras redes cuando ninguna otra especificación de ruta 		coincide con la dirección IP de destino de un paquete. (4) 

### Wireless router (WRT300N) 

El WRT300N es un enrutador de banda ancha Wireless-N que utiliza la tecnología de redes 	inalámbricas denominada Múltiple Entrada Múltiple Salida (MIMO). La tecnología MIMO 	utiliza múltiples radios para crear una señal robusta que viaja hasta cuatro veces más lejos 	y reduce los puntos muertos.

## METODOLOGÍA 

Para resolver la problemática en cuestión se llevaron a cabo una serie de pasos para lograr una satisfactoria conexión para la familia Pérez.  

###  1. Agregar los dispositivos al espacio de trabajo 

  1.1. Se agregaron un PC, un portátil, un Smartphone para que fuesen estos los dispositivos en los cuales serán utilizados para acceder a la página. 

  1.2. Se añadieron al espacio de trabajo el Wireless Home Router, Cable modem PT, Cloud PT y el Server PT. Para hacer las conexiones entre los dispositivos fueron utilizados cables de cobre y un cable coaxial. 

Para conectar el servidor a internet fue necesario usar un cable tipo: Copper Straiht-Through el cual hizo la conexión entre la nube y el servidor. 

Luego con el servidor se conectó al modem por medio de un cable coaxial. 

La computadora portátil requiere una la tarjeta de internet default de tipo inalámbrica, por esta razón se remplaza la tarjeta que viene por default de tipo alámbrica apagando el dispositivo, y se substituye con la referencia WPC300N y se vuelve a encender.

### 2. Configuración el servidor 

2.1. En la pestaña de configuración del servidor se asignador los datos para Gateway y Dns server. 

2.2 Teniendo la configuración del paso anterior, en la pestaña de Services es posible generar el servicio de DHCP para asignar posteriormente direcciones IP en otros dispositivos

2.3 Además, en la misma sección de servicios se configuró la página Cisco.com en el DNS. 

### 3. Configuración de la nube 

3.1. En configuración, en la pestaña de ETHERNET* es seleccionada la opción de cable, ya que es la red de proveedor utilizada. 

3.2. En la pestaña de cable, se agrega la configuración desde el puerto *** hasta el puerto ***. 

### 4. Configuración del Router 

 4.1. En la pestaña de GUI, se configuró la red y se hizo un ultimo ajuste del DHCP. 

4.2. La subpestaña de Basic Wireless Settings fue configurada de la siguiente manera: 

### 5. Revisar conexiones 

5.1. Fueron revisadas todos los dispositivos con sus IP correspondiente para asegurarnos del correcto funcionamiento de cada parte de la práctica. 

El resultado final visible en cada dispositivo fue: 

## DESAFIOS 
* Fue realizado el laboratorio en dos ocasiones desde cero por falta de conocimiento de las funciones de Packet Tracer.

* Al abrir el archivo del la práctica en otro computador hubo problemas que se lograron resolver para el correcto funcionamiento del proyecto. 

## REFERENCIAS

1). Castillo, Y. (2016). Agotamiendo IPv4 en la región latinoamericana. Prisma Tecnológico, 5(1), 26-28. Recuperado a partir de https://revistas.utp.ac.pa/index.php/prisma/article/view/519 

(2). González Laforga, Belén (2021). Servicio interactivo de asignación de direcciones IP. Proyecto Fin de Carrera / Trabajo Fin de Grado, E.T.S. de Ingenieros Informáticos (UPM), Madrid, España. 

(3). Conceptos sobre el sistema de nombres de dominio (DNS). IBM. 2021. 

(4). Villete,L. (2020). What is the default gateway in the network? 

## VIDEO EXPLICATIVO
https://unisabanaedu-my.sharepoint.com/:v:/g/personal/juanitasarco_unisabana_edu_co/EYpl_GxVrVFPnE5mgGaVQB4BGES7YXceSZc26BwNUOO_xQ