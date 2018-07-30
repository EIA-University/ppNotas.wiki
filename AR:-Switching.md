# Switches
Dispositivos de capa 2 - Tipo de dato: **Tramas**
## Direccionamiento de Tramas
Los switches emplean una tabla de direcciones MAC para hacer llegar los datos a su destino.
Cuando una trama llega al llega al switch y este no tiene el destino registrado en la tabla, se redirige una trama a todos los puertos excepto el que la envió en primer lugar. Cuando el nodo destino responde el switch almacena su dirección mac en la **lookup table**.

La tabla de los switches no es uno a uno, osea, un switch puede almacenar para una misma interfaz varios host, esto sucede si la red tiene varios switches conectados.

## Conmutación
La **conmutación de paquetes** es el envió de datos dentro de una red de computadores.
> Un **paquete** es un grupo de información dividida en 2: *control*: especifica la ruta a seguir y *datos*: la información que se desea transportar.

### Tipos de conmutación
1. **Conmutación Simétrica**: Donde todas las conexiones tienen el **mismo ancho de banda**.
2. **Conmutación Asimétrica**: Los puertos pueden tener **distinto ancho de banda**.

### Métodos de conmutación en switches
1. **Método de Corte**: Se envía la trama antes de recibirla por completo, pero antes de enviarla se debe conocer como mínimo la dirección del destino.
2. **Método de Almacenamiento y Envió**: Recibe toda la trama, calcula la **[CRC](https://en.wikipedia.org/wiki/Cyclic_redundancy_check)** y verifica la longitud de la trama. Luego busca la dirección de destino y envía la trama por el puerto correspondiente.

## Dominios de Colisión
Es el area de red en donde se generan las tramas, entornos de medio compartido (hubs). Cada puerto de un switch se considera un dominio de colisión individual.
![Dominio de Colisión](https://blogfactores.files.wordpress.com/2015/07/collision_domains.jpg)

## Dominios de Broadcast
Es el area que recibe un broadcast generado por un switch, osea, todos los puertos excepto el que recibió la trama en primer lugar. Hacer muchos broadcast reduce la eficacia de una red.
![Dominio de Broadcast](https://karimevc.files.wordpress.com/2009/03/bros.jpg?w=460)

## Congestion en la red
Las redes se congestionan generalmente por:
- Tecnología de redes y computadores cada vez más potentes
- Volumen de tráfico de la red cada vez mayor
- Aplicaciones con alta demanda de ancho de banda

[Administración Redes Home← ](/EIA-University/ppNotas/wiki/Administraci%C3%B3n-de-Redes)    [ →VLANs](/EIA-University/ppNotas/wiki/AR:-VLANs)
