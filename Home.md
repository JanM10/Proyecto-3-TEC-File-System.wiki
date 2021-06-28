# Proyecto TEC File System
## Descripción del problema

El proyecto TEC File System consta de un sistema de archivos, parecida a una base de datos **NoSQL**, donde se usa una arquitectura distribuida llamada **Shared Disk Arquitecture**, la cual tendrá diversos componentes para el manejo, lectura y recolección de datos del usuario. Entre los componentes se encuentran:

## Disk Nodes
Los Disk Nodes almacenan los datos del cliente en forma de bytes y su respectiva metadata que sea importante para el sistema. Cada Disk Node tendrá una aplicación llamada _TECFS-Disk_, la cual recibe ciertos parámetros de configuración.

### TECFS-Disk
Esta aplicación se encarga de recibir la IP, el puerto y la dirección o Path de los datos del usuario que la utilice. Además, debe asegurarse que cada Disk Node tenga un tamaño fijo, junto con cada bloque que exista dentro de los mismos.

### Funcionalidad
Cada Disk Node almacena un dato específico del archivo del usuario ingresado. Cuando se requiera obtener dicho archivo, se busca en cada Disk Node, donde separan la información en un esquema denominado _Media Structure_, la cual almacena los archivos de texto, que se usan como ejemplo para un archivo que guarda el usuario, y la metadata del mismo, la cual son datos relevantes para el sistema, como el tamaño, fecha de creación, etc.

## Controller Node
El Controller Node se encarga de la gestión de almacenamiento y estructura de cada Disk Node, en forma de RAID. También gestiona toda la parte de distribución de cada libro en el RAID, donde se agregan o almacenan en los discos que forman parte de él. Además, calcula la paridad para poder generar el archivo completo sin errores, o con una tolerancia mínima a fallos.

### Funcionalidad
Al iniciar la aplicación, se le pide al usuario si va a buscar o insertar datos en la base de datos. En caso de querer insertar datos, se hace uso de una aplicación dentro del Controller Node, llamada **ceROBOT**, donde recibe una carpeta como parámetro. Después, abre todos los libros dentro de ella y los inserta dentro del RAID, para poder almacenarlos. Si el usuario quiere buscar libros específicos, debe hacer uso de la aplicación llamada **ceSEARCH**, también dentro del Controller Node, donde se ingresan palabras clave y se retornan los libros que coincidan con la búsqueda.

## Diagrama de Clases
![](https://github.com/JanM10/Proyecto-3-TEC-File-System/blob/main/Proyecto%203%2C%20Datos%202.png)