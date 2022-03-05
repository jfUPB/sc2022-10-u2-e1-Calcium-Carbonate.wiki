Buenas!
En las siguientes líneas vengo a justificar como hice esta vuelta. La verdad la sufrí y discutí mucho con otros compañeros. 

Empezamos con la función get array. Para obtener el tamaño utilizamos un fgets. Luego utilizamos un ciclo for para agregar los elementos del arreglo del tamaño que obtuvimos anteriormente. Como parr->pdata se inicializaba en NULL, utilicé malloc para asignar el bloque(pues si el espacio) a pdata. Y pues utilice sscanf para cambiar lo que habíamos obtenido con el gets.

luego ponemos un condicional para usar fgets y si lee algo en el puntero entry, de 5 como maximo numero de caracteres distinto a null.

A entry vamos le vamos a restar 1 por cada valor leido 
luego definimos una variable de tipo int para cambiar el tipo de la entrada

sigue guardar el espacio en la memoria con el malloc que va a ser del tamaño size

para el otro arreglo creamos un ciclofor adentro y una variable de cambio nueva

.
.
.
parte 2
pa este dolor que sigue hubieron 2 horas de discusion 
yo queria hacer un contador pero no me dio 
entonces 
primero hacemos una varia int size
y inicializamos el valor de tamaño en 0

y ahora comparamos los dos arreglos y le asignamos el valor a size dependiendo de cual sea mayor(si son iguales sirve cualquiera)


