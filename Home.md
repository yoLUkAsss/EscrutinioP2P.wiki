Welcome to the DEscrutinio wiki!

Sobre archivo de configuracion "genesis.json"

Se describen algunos de los parametros de configuración.

### nonce
Un hash de 64-bit el cual combinado junto a "mixhash", comprueba que la suficiente cantidad de poder de computo se ha llevado a cabo en el bloque actual, llamado POW (Proof-of-Work). Debe satisfacerse una condición matematica para validar que el bloque ha sido criptograficamente minado y validar que ha sido "minado". 

### timestamp
Un valor escalar similar al time() de UNIX. Es utilizado para obtener la diferencia de tiempo entre dos bloques minados de forma secuencial. Si el período es muy largo disminuye el valor de "difficulty", si es muy corto, aumenta el valor de "difficulty".

### mixhash
Un hash de 256-bit que prueba combinado a "nonce" comprueba que la suficiente cantidad de poder de computo se ha llevado a cabo en el bloque actual, llamado POW (Proof-of-Work).

### difficulty
Un valor escalar correspondiente a la dificultad que se aplica durante el descubrimiento del bloque actual. Definido entre la "difficulty" del bloque anterior y el timestamp. Establece la cantidad de calculos que un minero debe lograr para validar el bloque.

### alloc
Permite instanciar Billeteras cargadas (a traves de sus direcciones).

### coinbase
Una direccion de 160-bit a la cual se le transfiere la ganancia por lograr minar el bloque actual. La gananacia es la suma del trabajo de mineria en si y el reembolso del contrato.

### parentHash
Un Keccak hash de 256-bit 

