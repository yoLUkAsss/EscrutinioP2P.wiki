## Autenticacion 

### CRUD de usuarios

En el ecosistema de contratos *solidity* existen tres contratos que utilizamos para el manejo de usuarios.

##### User

Un usuario se encuentra construido a partir de un:

* username
* password
* categoría (identificados numéricamente)
* isLogged 

##### UserCRUD

Contrato que simula ser la tabla de usuarios del sistema con el cual podemos, crear, eliminar y modificar usuarios. Debido al manejo de contratos en solidity, no es recomendable tener asociados contratos dentro de otros, con lo cual, el manejo de usuarios se realiza a partir de la *address* que se le asigna a cada User.

Los usuarios se encuentran asignados a un diccionario dentro del UserCRUD, que relaciona id's de usuarios a su respectiva address.

La desambiguación del atributo se debe a que para solidity, al preguntar por la existencia de un address de un contrato user por id, aun no existiendo, el diccionario informa que existe una estructura asignada, pero vacia. Para desambiguar utilizamos el campo isLogged que forma parte de la estructura asignada.

##### UserElectionCRUD

Si bien utilizamos un CRUD básico para el manejo de usuarios, existe una capa de abstracción mas, que utiliza un diccionario donde relaciona un correo a un id de usuario. 

Este contrato maneja la funcionalidad que se encontrara disponible al publico como lo son: 

* signup de usuarios (username: correo , password)
* login de usuarios (username: correo, password)
* logout de usurios (username: correo)

### Uso de Cookies

Utilizamos react-cookie para hacer una simplificación de manejo de sesion en el navegador.
En tanto en el login como en el logout, registramos el correo del usuario, address asignada dentro de solidity y  la categoria que, potencialmente, pueda tener dentro del sistema.