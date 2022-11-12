# master
Rama principal. <br>
Protegida de todo commit directo. <br>
Todo pull request (merge) hacia master necesita de la aprobación de otros dos desarrolladores <br>

### Tags
En master se utilizará una política de tags para la realización de releases con versionado.<br>
El versionado queda definido como x.y.z, donde:<br>
* x: Versión mayor estable
* y: Subversión de funcionalidad o librería clave
* z: Cambios menores 

Partiremos de la tag 0.0.1, esta incluirá los cambios de las dependencias necesarios para compilar el proyecto. Conforme se vayan cerrando partes del proyecto que se mantengan estables, se irán generando nuevas tags.

# develop

Rama secundaria. Donde convergen el código del resto de ramas previamente de merge a master.

# workbranch-`<uvus>`

Rama para cada desarrollador. Si el desarrollador considera necesario crear más subramas, es posible, siempre y cuando dicha rama quede eliminada tras finalizar la funcionalidad o cambios que se realicen en ella.

