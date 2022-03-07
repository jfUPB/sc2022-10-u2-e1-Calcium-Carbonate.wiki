Buenas! En las siguientes líneas vengo a justificar como hice esta vuelta. La verdad la sufrí y discutí mucho con otros compañeros.

Empezamos con la función getArray. Para obtener el tamaño utilizamos un fgets. Luego utilizamos un ciclo for para agregar los elementos del arreglo del tamaño que obtuvimos anteriormente. Como parr->pdata se inicializaba en NULL, utilicé malloc para asignar el bloque(pues si el espacio) a pdata. Y pues utilicé sscanf para cambiar a un int lo que habíamos obtenido con el gets.

No olvidar que el strlen (entry)-1 se hizo para obviar el enter de ingresar algo a la terminal

Ya con los dos arreglos armados...

Seguimos con arrayCommon creamos una variable para el tamaño de arrOut. para definir que tamaño tendría, comparamos los dos arreglos y elegimos el mayor tamaño, si son iguales dejamos el de arrIn2. Como no sabia cuales números se iba a repetir, para evitar problemas, y luego de darnos cuenta que si no defines las variables en c, se le asignan valores aleatorios, el arreglo de numero repetidos se llenó con -1, y para saber el tamaño del arreglo final de los repetidos(sin repetir) . //Importante, esta vaina no me estaba funcionando porque no había inicializado el contador y me lo estaba estableciendo con un valor de -9192 o algo así, y mera frustración, tocó hacer debug hasta caer en cuenta y sentirme estúpido mero rato//

Ya frescos pa comparar, utilizamos dos ciclos for para comparar los datos de cada arreglo, para evitar que se repetirian creamos un BOOLEAN (1 o 0) y otro for para comparar si ya es igual para no introducirlo en el arreglo. Si el Boolean toma el valor de 0 mete el valor al arreglo, suma al contador y aumenta el tamaño del arreglo.

Luego de todo esto, le asignamos el espacio en la memoria al arrOut y lo llenamos con los numeros de Same

xd creo que así fue como el orden de todo, igual habian cosas que no me daban como asignar el espacio de la memoria o cambiar las variables, o introducir los valores, y muchos ; que me tragué