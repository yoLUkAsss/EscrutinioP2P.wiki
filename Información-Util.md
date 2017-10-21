### Existen 8 roles de usuarios dentro del sistema.

* Usuario Regular
* Autoridad Electoral (de Comicio)
* Delegado de Distrito
* Delegado de Escuela
* Apoderado de Partido
* Presidente de Mesa
* Vicepresidente de Mesa
* Fiscal de Mesa

### Casos de Uso (primera versión)

![Casos de Uso](https://raw.githubusercontent.com/yoLUkAsss/DEscrutinio/master/docs/CasosDeUso.png)

### Algunos Casos de Uso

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

Quiénes pueden designar roles y a quiénes se encuentra definido. Para lograr esto utilizamos un sistema simple de codificación de roles, lo cual se debe a limitiaciones del lenguaje Solidity para la utilización de tipo de datos Enumerativo. 

Los cédigos son: 

* Usuario Regular = 7
* Autoridad Electoral (de Comicio) = 0
* Delegado de Distrito = 1
* Delegado de Escuela = 2
* Apoderado de Partido = 3
* Presidente de Mesa = 4
* Vicepresidente de Mesa = 5
* Fiscal de Mesa = 6

Estos códigos serán los encargados de mantener la consistencia en las diferentes delegaciones y garantizarán no encontrarnos con usuarios multirroles, asignar roles a usuarios inexistentes, etc.

### Funcionalidades de los Contratos

##### Election

* Conocer la "address" del crud de distritos
* Conocer la "address" del crud de usuarios
* Validar que la creacion de una eleccion sea unica, y tener un Usuario como Autoridad Electoral
* Validar que la creacion de distritos y escuelas sean hechas por la Autoridad Electoral de la eleccion
* Validar que la asignacion de los delegados de distritos y apoderados de partidos, sean hechas por la Autoridad Electoral
* Validar que la asignacion de fiscales de mesa sean hechas por el Apoderado del partido correspondiente

##### DistritoCRUD

* Conocer las "addresses" de los distritos creados en la eleccion

##### Distrito

* Conocer las "addresses" de las escuelas creadas en la elección
* Validar que la asignación de los delegados de escuela sean hechas por el delegado de distrito

##### Escuela

* Conocer las "addresses" de las mesas creadas en la elección
* Validar que la asignacion de los presidentes de mesa y vicepresidente de escuela sean hechas por el delegado de esa escuela

##### Mesa

* Conocer los fiscales de mesa, presidente de mesa y vicepresidente de mesa
* Llevar el conteo de votos de los candidatos
* Validar que el conteo de votos de los candidatos sean realizado por usuarios validos para contar sobre candidatos validos
* Que se pueda acceder al conteo de los votos validados por el presidente de mesa




