## Roles de usuarios

#### Existen 8 roles de usuarios dentro del sistema.

* Usuario Regular
* Autoridad Electoral (de Comicio)
* Delegado de Distrito
* Delegado de Escuela
* Apoderado de Partido
* Presidente de Mesa
* Vicepresidente de Mesa
* Fiscal de Mesa

#### Casos de Uso (primera versión)

![Casos de Uso](https://raw.githubusercontent.com/yoLUkAsss/DEscrutinio/master/docs/CasosDeUso.png)

#### Algunos Casos de Uso

##### Creación de la Elección

Algunos detalles a tener en cuenta:

* La elección se genera una única vez
* El usuario que genera la elección es designado automáticamente en Autoridad Electoral.
* Para la generación se designan quienes serán los candidatos (o partidos políticos) que participaran en la elección.
* Para la elección solo se estara cargando/visualizando datos de una categoría (lo que explica el punto anterior).

##### Generación de Distritos, Escuelas, y Mesas

Algunos detalles sobre el diseño

* Las Mesas son únicas por Escuela.
* Las Escuelas son únicas por Distrito.
* Los Distritos son únicos en la Elección.

##### Sobre Carga y Validación de Datos

Algunos detalles sobre la implementación

* Debido al diseño de las mesas, la carga debe realizarse indicando los ID's correspondientes a la mesa, escuela y distrito.
* Busqueda de datos, idem anterior (por el momento solo pueden verificarse los datos de una mesa).
* La validación de una mesa la realizara el Presidente de dicha Mesa, publicando así la carga al sistema.

##### Asignación de Roles

Quienes pueden designar roles y a quienes se encuentra definido. Para lograr esto utilizamos un sistema simple de codificación de roles, lo cual se debe a limitiaciones del lenguaje Solidity para la utilización de tipo de datos Enumerativo. 

Los codigos son: 

* Usuario Regular = 7
* Autoridad Electoral (de Comicio) = 0
* Delegado de Distrito = 1
* Delegado de Escuela = 2
* Apoderado de Partido = 3
* Presidente de Mesa = 4
* Vicepresidente de Mesa = 5
* Fiscal de Mesa = 6

Estos códigos serán los encargados de mantener la consistencia en las diferentes delegaciones y garantizaran no encontrarnos con usuarios multirroles, asignar roles a usuarios inexistentes, etc.
