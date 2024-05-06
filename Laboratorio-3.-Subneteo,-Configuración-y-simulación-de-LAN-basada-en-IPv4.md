# INTRODUCCIÓN
En este laboratorio se hará uso de Cisco Packet Tracer para simular una red donde se aplicarán conceptos aprendidos en la clase de Redes y Comunicación de Datos, como redes LAN, WAN, VLAN, IPv4 y Subneteo.

El objetivo es construir y configurar redes del área de un Campus, incluyendo LAN y WLAN, así como su interconexión a través de tecnologías WAN, todo esto basado en el protocolo IPv4. Para este proceso se requerirán la configuración de servicios como DHCP y DNS, para garantizar la conectividad y la comunicación efectiva en la red.

También se usa el Subneteo, técnica fundamental que permite dividir una red IP en segmentos más pequeños llamados subredes. Esta práctica se convirtió en algo esencial debido a la creciente demanda de direcciones IP y la necesidad de optimizar el rendimiento y la seguridad de la red. Además, no solo optimiza el uso de direcciones disponibles, sino que también facilita la gestión y el mantenimiento de la red al permitir la segmentación lógica de dispositivos y servicios.

Además de lo anterior, se busca aprovechar las capacidades de simulación de Packet Tracer para analizar el flujo de datos en la red, validar las configuraciones y obtener información valiosa para la toma de decisiones informadas en el diseño y la gestión de redes.

# PROCEDIMIENTO
Para el laboratorio se tuvo en cuenta la topología brindada en el reto, que se muestra a continuación. 

![image](https://github.com/Lufe04/Laboratorio/assets/128490642/6e953135-d5a4-4db4-a6b9-027c150560e9)

A partir de esto, se realizaron las conexiones necesarias en la sala de redes, teniendo en cuenta que había que añadir un switch por lo que el Jack 3 de los Wall Mount a los que se conectan los computadores, se tuvieron que conectar por medio de cableado estructurado a el Patch Pannel C. 
Luego de realizar las conexiones entre punchdowns, se hizo el proceso de sacar los rangos de las direcciones IP disponibles para cada subred teniendo en cuenta la cantidad de hosts que requiere cada una: las VLANs 35, 20 y 40 requieren 1024 host clientes y las VLANs 99 y 55 requieren 254 host. A partir de esto se reservaron los ceros necesarios y se realizaron los rangos de direcciones IP disponibles por subred. 
Para el primer grupo (VLAN 35, 20 y 40) la máscara de subred es 255.255.252.0, el ID de red de la VLAN 20 es 129.112.20.0/22, el ID de red de la VALN 35 es 129.112.33.0/22 y el ID de red de la VLAN 40 es 129.112.40.0/22 y para el segundo grupo (VLAN 99 y 55) la máscara de subred es 255.255.255.0, el ID de red de la VLAN 99 es 129.112.99.0/24 y el ID de red de la VLAN 55 es 129.112.55.0/24. También se tiene una red WAN, que es la conexión punto a punto de las dos redes LAN. Teniendo lo anterior en cuenta, se determina que el ID de red de la WAN es 11.131.22.0/30 con una máscara de subred de 255.255.255.252

Posteriormente se procedió a asignar manualmente las direcciones IP estáticas a los dispositivos que requerían una configuración fija en la red, como servidores y los demás dispositivos terminales. Para ello, se ingresaron las direcciones IP estáticas, junto con la máscara de subred y la puerta de enlace predeterminada en la configuración de red de cada dispositivo, esto con el fin de comprobar que los dispositivos pertenecientes a una misma VLAN se lograran comunicar.

A continuación, configuramos las subinterfaces del router para verificar la comunicación entre dispositivos pertenecientes a diferentes VLAN. Inicialmente, optamos por probar con VLAN estáticas para asegurar conexiones exitosas. Posteriormente, procedimos a instalar el servidor DHCP. Este servidor fue conectado a un switch a través de un puerto asociado a la VLAN 99, nuestra VLAN nativa, por preferencia. Al hacer esto, al asignar una dirección IP estática dentro de la VLAN 99 al servidor DHCP y conectarlo a un puerto en el switch asociado a esta VLAN, permitimos que el servidor envíe mensajes a todas las VLAN a través del servicio proporcionado por el router, comunicándose con todas las VLAN, incluida la suya.

Luego, configuramos el servidor DHCP y añadimos el default gateway, que es la dirección IP de la subinterfaz asignada a la VLAN 99 en el router. En la pestaña de servicios del servidor DHCP, agregamos varios "server pools", lo que nos permite especificar un rango de direcciones IP, la máscara de subred y desde qué dirección IP debe asignar las VLAN hacia adelante. Esta configuración es esencial para reservar direcciones IP y cumplir su función en cada VLAN de la red. Sin embargo, configurar el DHCP no termina ahí. También necesitamos configurar el router asignando a cada subinterfaz una dirección IP helper que apunte a la dirección IP del servidor DHCP. Dado que el servidor DHCP se encuentra en la VLAN 99, asignamos esa misma dirección IP como IP helper address a cada subinterfaz del router, lo que garantiza que todas las VLAN tengan acceso al servicio DHCP. [4]

También se configuraron los servidores DNS y Web que se encuentran en la parte superior derecha de la topología. El fin de estos servidores es que los dispositivos tengan acceso a la página web de la universidad. Para esto, se definieron estáticamente las direcciones IP de los servidores, del switch y del router. Y en cada uno de los dispositivos se configuro la puerta de enlace y la IP del servidor DNS. [1]

En el servidor DNS se creó un servicio DNS con el nombre “jsl.net” y la d dirección IP del servidor WEB. Y en el servidor web se habilitó el servicio HTTP donde se agregó el HTML de la página de la universidad. Por último, se configuro lo PC para que su dirección DNS fuera la del servidor DNS. Permitiendo así que todos los PC de la red pudieran acceder a la página. [1]

Para la conexión punto a punto se tuvo que cambiar un módulo de ambos routers para que se pudiera realizar la conexión serial entre LAN, creando así la red WAN. Luego, se configuró el protocolo RIP versión 2, que permite que la red de los servidores tenga conectividad con la red de campus; permitiendo el servicio DNS en la LAN campus, para que así los PC tuvieran acceso a la página web de la universidad.
Despues se configuro el WLC, se colocó un WC3404 conectado al switch 3 y un Light Access Point conectado al switch 4, a ambos dispositivos se les asignó manualmente una dirección IP perteneciente a la VLAN 99. Para configurar el WLC se conectó un computador a un switch y se le asignó una dirección IP dentro de la VLAN 99. Con ping se verificó la conectividad entre WLC, el Access point y la PC conectada a la VLAN 99.
Para crear las WLAN se ingresó la dirección IP del WLC en la búsqueda de página web del PC, se crea el usuario y la contraseña. Ya con lo anterior, se crea la primera WLAN con la dirección IP del Access point que va a brindar esa WLAN, acá mismo se especifica el nombre de la red y el tipo de seguridad que es WPA2 personal y se confirma la contraseña de acceso a la WLAN. [2], [3]

Por último, se guardan los cambios, se cierra el navegador y se vuelve a abrir para poner en la búsqueda [https://dirección](https://xn--direccin-13a/) IP del WLC, se tiene que ingresar con el usuario y contraseña creados en el párrafo anterior. En el menú, se elige la opción de controller interfaces, acá se crea la interfaz, con su respectivo nombre y la VLAN a la que pertenecerá. Luego se configura el número de puerto que será 1 para todas las interfaces que se van a crear. En el campo de dirección IP se pone la ultima IP disponible en la VLAN, se pone la mascara de subred y la puerta de enlace de la red. En primary DHCP server se pone la misma dirección que se puso en la puerta de enlace de la red (uno de los pasos más importantes de todo el proceso), se guardan los cambios y se repite el mismo proceso para cada una de las WLAN (VLAN 20,40 y 55)). Y se activan, asignándoles las interfaces ya creadas, se habilitan, se les configura la seguridad y se les habilita dos campos necesarios para que uno o varios Access point tengan habilitada la WLAN y los dispositivos se puedan conectar inalámbricamente. Al conectar los dispositivos inalámbricamente reciben por medio de DHCP una dirección IP, puerta de enlace y la dirección del DNS. [2], [3]

Por último, en el servidor DHCP se configura cada pool poniéndole la dirección del DNS que se tiene en la otra red y en cada dispositivo se apaga y se vuelve a encender el DHCP. Debido a que primero se configuró el DHCP y varios pasos después se configuró el DNS. Se verifico el funcionamiento de toda la red.

# DESAFIOS
Al inicio tuvimos problemas intentado iniciar, no sabíamos por dónde y estábamos malinterpretando las instrucciones del Laboratorio, esto lo solucionamos viendo unos videos sobre Subneteo y VLAN para darnos una idea de cómo empezar el desarrollo. 

Cometimos el error de cambiar el nombre del index en el servidor WEB, lo que no permitía que el DNS encontrará el archivo para mostrar la página web, luego de darnos cuenta se arregló el error y el servicio de la pagina web se habilitó instantáneamente.

# DOCUMENTACIÓN DE REUNIONES DE GRUPO
Primera reunión (virtual)
Fecha: [30/04/2024]
Duración: [Aproximadamente 3 – 4 horas]
En la primera reunión revisamos el documento de laboratorio y se llevó a cabo un inicio de plan para resolver los retos iniciales del laboratorio, se realizó el cableado estructurado de la sala de redes, el proceso de Subneteo y la configuración de las VLAN en los switches. Se verifico que hubiera comunicación entre dispositivos de la misma VLAN y de VLANs diferentes.

Segunda reunión (virtual)
Fecha: [03/05/2024]
Duración: [Aproximadamente 2 – 3 horas]
Para la segunda reunión, nos enfocamos principalmente en los servidores el DNS y el web, estos tienen un papel importante dentro del laboratorio ya que, es aquí donde se encuentra la página de la universidad además de configurarlos para que todos los dispositivos tuvieran acceso a este.


[1] C. Artemio, "Servidor DNS DHCP WEB con Packet Tracer", YouTube, 2023. [En línea]. Disponible en: https://www.youtube.com/watch?v=D-wjzNI1eJ8&t=751s

[2] R, Igor, “Configuración paso a paso de una red WLAN con WLC 3504 y AP 3702i utilizando VLANs”, YouTube, 2023. [En línea]. Disponible en: https://www.youtube.com/watch?v=LCBk0dbIYB0

[3] RedesdeDatos, “Configurar enrutamiento entre vlan + dhcp + rip en packet tracer”, YouTube, 2023. [En línea]. Disponible en: https://www.youtube.com/watch?v=40A-Ya9sDJo

[4] Wicca Genesi, “Configuración de una red con múltiples VLAN y servicios DHCP en un mismo servidor – Packet Tracer”, YouTube, 2023. [En línea]. Disponible en: https://www.youtube.com/watch?v=Ekr0vXDnlrM
