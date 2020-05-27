#### Introducción:
Este programa simula un buscador de vehículos en el que un usuario cualquiera puede añadir el vehículo que desee. Aunque su función principal es buscar vehículos, también tenemos una gestión de usuarios como si de un foro se tratase.

Para tratar los datos hemos definido estructuras para los usuarios y los vehículos.

```
  typedef struct_
 {
 	 int num_registro;
 	 char nickname[100];
 	 char email[100];
 	 char nombre[100];
 	 char apellido[100];
  } Usuario;
```
```
typedef struct
 {
	 int num_vehiculo;
	 char tipo[100];
	 char marca[100];
	 char modelo[100];
	 char carroceria[100];
	 char motor[100];
 } Vehiculo;
```
En el menú principal se han definido vectores de cada una de estas estructuras, lo que permitirá trabajar en memoria con los usuarios y vehículos.
Cada vez que se modifican datos bien sea a través de un nuevo registro (de vehículo o usuario) o alguna modificación, se almacenan los datos en ficheros de texto.
Al principio del programa se leen y cargan estos ficheros para así mantener la información almacenada entre sesiones.

Los vectores de las estructuras de usuarios y vehículos se pasan como parámetros a las funciones, con paso por referencia, lo que permite modificar sus valores dentro de las funciones.
Estas son las funciones definidas por el usuario:
```
 void menu_general(Usuario mis_usuarios[], Vehiculo mis_vehiculos[]);
 void menu_usuarios(Usuario mis_usuarios[]);
 void menu_vehiculo (Vehiculo mis_vehiculos[]);
 void alta_usuario(Usuario mis_usuarios[]);
 void listado_usuarios_por_apellido(Usuario mis_usuarios[]);
 void grabar_usuarios_fichero(Usuario mis_usuarios[]);
 void leer_usuarios_fichero(Usuario mis_usuarios[]);
 void eliminar_espacios(char sLiteral[]);
 void ordenar_usuarios(Usuario mis_usuarios[]);
 int busqueda_usuarios(Usuario mis_usuarios[]);
 void modificacion_usuarios(Usuario mis_usuarios[]);
 void baja_usuarios(Usuario mis_usuarios[]);
 int comprobar_email(char email[]);
 void alta_vehiculo(Vehiculo mis_vehiculos[]);
 void listado_vehiculos_ordenado (Vehiculo mis_vehiculos[], char sOpcion[]);
 void grabar_vehiculos_fichero (Vehiculo mis_vehiculos[]);
 void leer_vehiculos_fichero (Vehiculo mis_vehiculos[]);
 void ordenar_vehiculos_marca (Vehiculo mis_vehiculos[]);
 void ordenar_vehiculos_tipo (Vehiculo mis_vehiculos[]);
 int busqueda_vehiculos(Vehiculo mis_vehiculos[]);
 void modificacion_vehiculos(Vehiculo mis_vehiculos[]);
 void baja_vehiculos(Vehiculo mis_vehiculos[]);
```

Para acceder a las diferentes opciones del programa se utiliza DO-WHILE para solicitar un numero de opción válido
y sentencias SWITCH-CASE para la selección de cada una de las opciones del menú.

Tenemos el menú principal y otros dos menús importantes como son el de la gestión de usuarios y el de gestión de 
vehículos. Cada menú tiene sus propias funciones.

**Funciones del menú principal:**
1. Gestión de usuarios
2. Gestión de vehículos
3. Salir del programa

![](https://github.com/aigora/twE105_1920-engine_failure_corporation/blob/master/Images/MENU_PRINCIPAL.png)

**Funciones del menú de gestión de usuarios:**
1. Registrarse
2. Borrar usuario
3. Modificar datos usuario
4. Consulta de usuarios
5. Volver al menú general

![](https://github.com/aigora/twE105_1920-engine_failure_corporation/blob/master/Images/GESTI%C3%93N_USUARIOS.png)

**Funciones del menú gestión de vehículos:**
1. Añadir vehículos
2. Borrar vehículos
3. Modificar datos de vehículos
4. Buscar vehículos
5. Listado por marca
6. Listado por tipo
7. Volver al menú general

![](https://github.com/aigora/twE105_1920-engine_failure_corporation/blob/master/Images/GESTION_VEHICULOS.png)


#### FUNCIONAMIENTO DEL PROGRAMA:

**Gestión de ficheros:**
* Se utilizan los ficheros Usuarios.txt y Vehiculos.txt para almacenar la información que 
se va introduciendo en los vectores de estructura correspondientes. Esto permite mantener
los datos entre sesiones.

* Las funciones de carga del contenido de los ficheros se invocan en main, para tener
los datos desde el principio, y las funciones de grabación se invocan cada vez que se modifica
algún dato (por ejemplo en alta de usuario o baja de vehículo).

* Siempre se valida que los ficheros se puedan abrir correctamente tanto para lectura
como para escritura, en caso de error se muestra un mensaje.

* Para permitir cadenas de caracteres que incluyan espacios, se limitan los campos por medio
de **_';'_**. En la lectura de las cadenas de caracteres se eliminan los espacios en blanco al final de las cadenas para evitar 
errores en las comparaciones de cadenas.

**Entrada de datos y presentación en pantalla:**

* Se usa la función `system("cls")` para limpiar la pantalla y comenzar su escritura desde el principio.
Lo utilizamos cada vez que cambiamos de menú, es decir, si estoy en el menú principal y selecciono el menú de
gestión de vehículos, esta función limpia la pantalla y deja exclusivamente la gestión de vehículos en nuestra pantalla.

* El programa permite la creación y modificación de usuarios y vehículos, introduciendo los datos por medio de la función
`fgets` en lugar de `scanf`. Esto permite tener cadenas de caracteres con espacios en el medio (por ejemplo para permitir un nombre compuesto)
y además controlar el número de caracteres máximo que se admiten del teclado.

* Se ha utilizado la función `fflush(stdin)` antes de cada `scanf` o `gets` para vaciar el buffer de teclado y evitar problemas en la introducción de 
datos.

* Se valida el formato del correo electrónico controlando que contenga al menos un **'@'** y un **'.'** en el orden correcto, tanto en alta de usuario como
en su modificación.

* En los distintos listados que tiene el programa se muestra un encabezado que permite identificar los campos que se muestran.

![](https://github.com/aigora/twE105_1920-engine_failure_corporation/blob/master/Images/LISTADO_VEHICULOS_MARCA.png)

**Uso de vectores a estructuras para usuarios y vehículos:**

* Los recorridos por los vectores de estructuras de usuarios y vehículos se realizan con bucles FOR. La condición de finalización del recorrido es que el **nickname** sea nulo(el campo **modelo** en el caso de los vehículos).
Es frecuente tener que realizar el recorrido completo para contabilizar el número de registros de ese tipo.

* En los listados de vehículos, los vectores se muestran ordenados según diferentes criterios (por ejemplo el listado de vehículos por marca). Para realizar esto nos hemos ayudado del algoritmo 
de la burbuja, que aunque no es un algoritmo muy rápido, es sencillo de implementar.

* Las funciones de búsqueda de usuarios o vehículos funcionan gracias a la función `strstr` de la librería `<string.h>` que nos indica si el literal introducido pertenece a alguna otra cadena 
(por ejemplo marca de un vehículo). Si hay alguna cadena que coincida con el literal introducido, se muestra el registro.

* Se utiliza a menudo la función `strcmp` de la librería `string.h`, que permite comparar dos cadenas de caracteres.

**Alta de usuarios(o vehículos):**

* Los nuevos registros se añaden al final del vector de la estructura de usuarios(o vehículos). Para ello se hace un recorrido del vector hasta el final.

* Se utiliza una variable como número de registro o número de vehículo, que es un identificador único. Este número de registro sirve para seleccionar el usuario/vehículo cuando se
quiere modificar o dar de baja, por ejemplo.

* Al querer dar de alta un usuario, no se permite duplicar el campo **nickname**, por lo que da un mensaje de error (bucle DO-WHILE hasta que se introduce un valor no repetido).


**Modificación y baja de usuarios (o vehículos):**

* Tanto en la modificación como en la baja de usuario(o vehículo), se invoca a la función de búsqueda de usuario (o vehículo), que permite visualizar previamente todos los registros
que cumplen una condición (contiene una cadena de caracteres introducida por el teclado).

* Las funciones de modificación de usuarios(o vehículos), permiten modificar cualquier campo introducido durante el alta.

* En las funciones de modificación, si no se introduce un nuevo literal y se pulsa ENTER, se mantiene el antiguo. En cualquier caso, se muestra el valor actual del campo antes
de ser modificado.

* En el caso de usuarios, se verifica que el EMAIL tenga un formato válido si se modifica.

* En la baja de usuarios(o vehículo), siempre se pide confirmación de si se quiere eliminar el registro.

* La baja de un usuario(o vehículo), consiste en el recorrido del vector de la estructura correspondiente, desde el registro a eliminar y hasta el final, machacando cada registro con
la información del siguiente.

