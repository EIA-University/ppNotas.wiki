# Enlace Troncal
Puerto que usa el protocolo **IEEE 802.1Q** que da un encabezado que agrega una etiqueta a la trama de Ethernet original y especifica la VLAN a la que pertenece la trama. Para cuando llegue a otro switch pueda ser redirigido de manera correcta.

En una red circulan tramas con y sin etiquetas, las que no son etiquetadas son ignoradas por la VLAN nativa, mientras que las etiquetadas son leidas por la VLAN nativa y redirigidas de acuerdo a su PVID (id de la VLAN) 

# Configuración de VLAN Nativa
**1. Agregar un VLAN**
Se configuran con ID en el rango normal (generalmente)
- Rango normal: ID 1 a 1001
- Rango ampliado: ID 1006 a 4094
- Rango reservado: 1, 1002 a 1005

**2. Asignar un Puerto del Switch**
Cuando asigna un puerto de switch a una VLAN en forma manual, se le conoce como puerto de acceso estático.

**3. Verificación de las vinculaciones de puerto y de las VLAN**
Después de configurar la VLAN, puede validar las configuraciones mediante la utilización de los comandos show D

## Eliminacion de una VLAN
usar comando
```
no vlan <id vlan>
```
si se desea eliminar el archivo completo donde se encuentran las VLAN se puede usar
```
delete flash:vlan.dat
```
El comando anterior restablece las VLAN a como venían de fabrica
> **Importante**: antes de eliminar una VLAN se debe de mover los miembros a otra VLAN o quedaran inutiles

## Configuración Enlace Troncal
```
# config terminal
(config)# interface f0/1
(config-if)# switchport mode trunk
(config-if)# switchport trunk native vlan <vlan #>
(config-if)# end
```

Para ver los datos de la interfaz
```
show interfaces <id de la interfaz>
```

### Comandos Utiles
reestablecer las vlans configuradas de enlace troncal
```
no switchport trunk allowed vlan
```

reestablecer una vlan a la predeterminada
```
no switchport trunk native vlan
```
devolver de modo nativo a modo acceso
```
switchport mode access