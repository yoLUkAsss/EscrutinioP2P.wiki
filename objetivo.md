### Resumen
Ademas de lograr resolver una problematica con la creacion de un software.
Vemos interesante nuestro TIP porque vamos a usar tecnologias muy nuevas e interesantes.

### Indice: completar

### Introduccion e importancia del tema

Escrutinio provisorio: Explicar Sistema.

El sistema actual del conteo de votos funciona de la siguiente manera:

* Al finalizar las votaciones se llevan las urnas a un lugar cerrado dentro de la escuela, para ser abiertas.
* Luego esos votos son registrados por las autoridades de mesa de cada urna.
* Una vez terminado el registro de urnas, entra en juego la autoridad escolar que verifica esos registros para asegurar que no tengan errores.
* Por ultimo, cuando la autoridad escolar haya asegurado que no hubo algun tipo de fraude. Los registros son llevados al lugar donde se los contara nuevamente junto a los registros de todas las escuelas.
mostrar ej:
* [escandalo paso 2017](http://www.eldestapeweb.com/escandalo-las-pruebas-que-muestran-que-el-correo-congelo-el-conteo-n32106)
*
[paso 2017](http://www.perfil.com/elecciones2017/paso-2017-manipulacion-o-lentitud.phtmlhttp://www.perfil.com/elecciones2017/paso-2017-manipulacion-o-lentitud.phtml)

Problematicas:

* El principal problema que vemos, es que los fiscales no tienen participacion del conteo.
* Otro problema es que una vez la autoridad de mesa ya valido que los votos estan correctos, estos se volveran a contar agregando una posible produccion de error durante el nuevo conteo.

### Objetivo

Nuestro trabajo consiste en el uso de ***Smart Contract*** aplicado al escrutinio provisorio.
Concretamente se propone utilizar estas tecnologias nuevas, Ethereum, Solidity, Blockchain, Smart Contract.
Para resolver, segun creemos, los siguientes problemas:

* Poder tener un conteo parcial de votos luego de haber terminado las votaciones.
* Poder descentralizar esta actividad
* Alentar la participacion de los fiscales de mesa en el conteo de votos.

**Proyecto de Software:**

**Modelo:**

Una aplicacion web con una base de datos descentralizada, donde tengamos diferentes roles,
tanto como autoridades de comicio, fiscales de mesa y representantes(apoderados) de las diferentes listas.
por ejemplo: autoridad de mesa, autoridad escolar, apoderado lista 1, etc. Y que estas puedan participar en el registro de votos de la siguiente manera:

* Estableciendo una estructura de validacion piramidal, en la que cada autoridad superior pueda dar permisos a las autoridades de los niveles inferiores. Ej: autoridad de nacion, autoridad provincial, autoridad, municipal, autoridad escolar, autoridad de mesa, fiscal de mesa, apoderado, etc.
* TODO

**Casos de uso:**
* TODO

**Tecnologias:**

* Arquitectura: Web, Descentralizada
* Dominio: JavaScript(EcmaScript2016).
* Backend: Ethereum, Solidity, BlockChain.
* Frontend: JavaScript(EcmaScript2016), HTML, CSS.
