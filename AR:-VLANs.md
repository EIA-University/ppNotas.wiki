# VLANS
LANs independientes, agrupamiento lógico de estaciones y dispositivos de red. El trafico entre VLANs es restringido, (dos VLANs no se comunican entre ellas).
Una VLAN es una subred IP separada de manera lógica, para que los computadores se comuniquen en la misma VLAN cada uno deben tener dirección IP y mascara congruente con el de la VLAN a la que pertenecen.
> Estar conectados físicamente al mismo switch no implica poderse comunicar

![VLAN](https://www.cisco.com/c/dam/en/us/td/i/000001-100000/15001-20000/16501-17000/16751.ps/_jcr_content/renditions/16751.jpg)

## Ventajas de las VLAN
- Seguridad
- Reducción de costos
- Mejor rendimiento
- Mitigación de la tormenta de broadcast
- Mayor eficiencia del personal de TI
- Administración de aplicación o de proyectos más simples

## Tipos de VLAN
Las VLAN se pueden clasificar por funcion especifica y por el tipo de dato que circula en la red.

### Función Especifica
1. **VLAN de Datos**: Configurada solo para el trafico de datos generados por los usuarios.
2. **VLAN Predeterminada**: Es de la manera como arranca el switch, todos los puertos de este hacen parte de la misma VLAN generalmente es la 0.
3. **VLAN Nativa**: se asigna a los puertos troncales (admiten datos de todas las VLANs), es el identificador común en extremos opuestos de un enlace troncal.
4. **VLAN de Administración**: Es cualquier VLAN que se configura para acceder a las capacidades administrativas de un switch, esta tiene una dirección IP y mascara.
5. **VLAN de Voz**: permite que el switch envié datos de VoIP, se necesita
	- Ancho de banda garantizado.
	- Prioridad en la transmisión sobre el trafico normal.
	- Capacidad para ser enturado en areas congestionadas.
	- Demora de menos de 150 ms a través de la red.

### Trafico de Red
1. **Trafico Telefonía IP**: necesario para VoIP se divide en
	- *Trafico de Señalizacion*: responsable de el inicio, fin y configuracion de una llamada
	- *Trafico de Voz*: paquetes de datos con la conversación.
2. **IP Multicast**: va desde un origen particular a un grupo de VLANs (ej: Estudiantes y Profesores), util para el funcionamiento de servidores.
3. **Datos Normales**: para lo que se usa la red que no sean los 2 anteriores (casi todo).