# Proyecto 1 - Organización de archivos 
## Integrantes
- Marcela Espinoza       100%
- Fernando Guillén       100%
- Sebastián Lizarraga    100%

## Descripción 
El proyecto involucra la creación de una base de datos que integra diversas técnicas de indexación para gestionar dos dominios de datos distintos: un conjunto de juegos (games.csv) y un conjunto de empleados (employee_data.csv). Cada uno de estos archivos tiene múltiples campos y representan casos de uso comunes para la gestión de datos estructurados.
* Games Dataset (games.csv): index, Rank, Game Title, Platform, Year, Genre, Publisher, North America, Europe, Japan, Rest of World, Global, Review.
* Employee Dataset (employee_data.csv):EmpID, FirstName, LastName, StartDate, ExitDate, Title, Supervisor, ADEmail, BusinessUnit, EmployeeStatus, EmployeeType, PayZone, EmployeeClassificationType, TerminationType, TerminationDescription, DepartmentType, Division, DOB, State, JobFunctionDescription, GenderCode, LocationCode, RaceDesc, MaritalDesc, Performance Score, Current Employee Rating.

INCLUIR LOS RESULTADOS ESPERADOS DE LAS TECNICAA:
Sequential O(log n) insert, search y O(n) rebuild
Extendible O(1) //VERIFICAR
AVL //COMPLETAR


## Objetivos
Desarrollar un sistema de base de datos que combine el modelo relacional basado en tablas con técnicas avanzadas de recuperación de información para optimizar el manejo de grandes volúmenes de datos textuales y multimedia.
### Objetivos específicos 
* Entender el funcionamiento del extendible hashing, AVL Tree, Sequential File como técnica de indexación.
* Implementar el hashing extensible para optimizar la inserción y búsqueda de registros, adaptando dinámicamente el tamaño del índice.
* Minimizar colisiones y asegurar tiempos de búsqueda constantes en grandes volúmenes de datos.
* Implementar un árbol AVL para asegurar un equilibrio dinámico que mantenga las operaciones de búsqueda, inserción y eliminación en tiempo logarítmico.
* Garantizar un acceso eficiente a datos ordenados, optimizando las consultas y recuperaciones.
* Aplicar archivos secuenciales para mejorar la eficiencia en la búsqueda de rangos específicos de datos.
* Optimizar la gestión de datos almacenados de manera ordenada, facilitando la recuperación rápida en conjuntos de datos extensos.

## Técnicas de indexación 
## Sequential File

### Registro search(T key)
### vector<Registro> rangeSearch(T begin-key, T end-key)
### bool add(Registro registro)
### bool remove(T key)

## AVL Tree
### Registro search(T key)
### vector<Registro> rangeSearch(T begin-key, T end-key)
### bool add(Registro registro)
### bool remove(T key)

## Extendible Hash
Técnica de indexación utilizada para gestionar eficientemente grandes volúmenes de datos en memoria secundaria, como discos duros. Se basa en una función de hash que distribuye los registros en buckets (contenedores), los cuales se expanden dinámicamente cuando se llenan. Cada bucket tiene un número de bits que determina su posición, y cuando un bucket se llena, se duplica el espacio de direccionamiento y los registros se redistribuyen entre los nuevos buckets.

Una ventaja clave del extendible hashing es que, a diferencia de otros métodos de hash, no requiere reestructurar la tabla completa cuando aumenta el tamaño de los datos, lo que lo hace eficiente en términos de tiempo para operaciones de inserción y búsqueda. Sin embargo, debido a que los registros no están ordenados, no es adecuado para búsquedas por rango, ya que los datos están dispersos y no pueden recuperarse secuencialmente.

### Registro search(T key)
- Utiliza la función `getBucket` para localizar el bucket donde se espera que esté el registro, basado en su hash.
- Una vez localizado el bucket, lee su contenido desde el archivo.
- Si encuentra el registro buscado en ese bucket, lo devuelve en el vector de resultados.
- En caso de buckets de overflow, la función sigue buscando en los buckets encadenados hasta que encuentra el registro o agota las 

### bool add(Registro registro)
- Se localiza el bucket donde debería ir el registro a través de la función `getBucket`, que usa el hash del registro para asignarlo a un bucket.
     - Si el bucket tiene espacio suficiente, el registro se inserta directamente en él.
     - Si el bucket está lleno:
       - Si la profundidad del índice es menor que la profundidad máxima permitida, se realiza un **split** (división) del bucket:
         1. Se crea un nuevo bucket.
         2. Los elementos del bucket original y el nuevo registro se redistribuyen entre el bucket original y el nuevo.
         3. El índice se actualiza para reflejar estos cambios.
       - Si la profundidad máxima ya ha sido alcanzada, se trata como un bucket de **overflow**, donde se crea un nuevo bucket vinculado (en caso de que el bucket actual también esté lleno).
     - Se actualizan los buckets en el archivo después de cualquier modificación.

### bool remove(T key)
1. Identificación del Bucket: Utiliza la función `getBucket(record)` para identificar el bucket donde se encuentra el registro a eliminar, obteniendo un par compuesto por la clave binaria y el número del bucket.
2. Lectura del Bucket: Lee el bucket correspondiente desde el archivo con la función `readBucket`.
3. Eliminación del Registro: Si el registro está presente en el bucket, la función `deleteInBucket` lo elimina. El bucket se actualiza removiendo el registro específico.
4. Verificación de Tamaño del Bucket: Si, después de eliminar el registro, el bucket tiene menos de la mitad de su capacidad ocupada (<= `DF/2`), es posible que el bucket sea eliminado o fusionado con un bucket vecino (`nextBucket` o "bucket hermano").
5. Consolidación o Eliminación: 
- Fusión con `nextBucket`: Si el bucket tiene un `nextBucket`, se intenta fusionar ambos si el `nextBucket` también tiene menos de la mitad de su capacidad ocupada. Se actualiza el índice para que apunte al nuevo bucket fusionado, y el bucket actual se marca como eliminado en el `set` de buckets eliminados (`deletedBuckets`).
- Fusión con el "bucket hermano": Si no hay `nextBucket`, se verifica el "bucket hermano", cuya clave binaria tiene un bit invertido. Si ambos pueden fusionarse, el índice se actualiza para reflejar esta consolidación y reducir la profundidad del árbol.
- Fusión con `prevBucket`: Si existe un `prevBucket`, se intentará fusionar con este, y también se actualizará el índice.
6. Actualización del Archivo: Una vez que se haya consolidado o eliminado el bucket, el resultado se escribe de nuevo en el archivo mediante `writeBucket`.
7. Eliminación Recursiva en la Cadena de Overflow: Si el bucket tenía un `nextBucket`, la función se llama de manera recursiva para continuar eliminando el registro en la cadena de overflow.

## Parse SQL

Interfaz Gráfica:

La ventana tiene un combo box para seleccionar el tipo de índice (AVL, extendible, secuencial).
Un campo de texto donde el usuario puede escribir una consulta SQL.
Un botón para ejecutar la consulta.
Una etiqueta que muestra "Cargando..." mientras se espera la respuesta del servidor.
Una tabla donde se muestran los resultados de la consulta.
Una etiqueta que muestra el tiempo que tomó obtener los datos.

Ejecución de Consultas:

Al hacer clic en el botón "Ejecutar", se extrae la consulta escrita y se verifica que sea una sentencia SELECT.
Si hay una cláusula WHERE con una condición key=valor, se construye una URL para hacer una petición a una API local.
Si no hay cláusula WHERE, se hace una petición para obtener todos los registros de la tabla seleccionada.
Los resultados se muestran en la tabla si la respuesta de la API es exitosa.

Manejo de Errores:

El código maneja errores de conexión y problemas en el procesamiento de la respuesta de la API, mostrando mensajes en la interfaz.
Visualización de Resultados:

Los datos obtenidos se muestran en una tabla y se indica el tiempo que tomó obtenerlos.

<img width="595" alt="Screenshot 2024-10-01 at 5 45 22 PM" src="https://github.com/user-attachments/assets/f9e6da4b-18cc-4640-80eb-330d14ebbc5b">

<img width="590" alt="Screenshot 2024-10-01 at 5 47 39 PM" src="https://github.com/user-attachments/assets/bab9f1c7-d072-4277-ae7c-5d078a2145e6">


## Experimentación 

## Sequential File - Game
### Time
### Accesos a memoria secundaria

## Sequential File - Employees
### Time
### Accesos a memoria secundaria

## AVL Tree - Game
### Time
### Accesos a memoria secundaria

## AVL Tree - Employees
### Time
### Accesos a memoria secundaria

## Extendible Hash - Game
Los parámetros usados para esta experimentación fueron los que se muestran en la imagen.
![Screenshot 2024-09-30 at 4 27 32 PM](https://github.com/user-attachments/assets/51e67437-2038-42cd-ac9f-3e2f1a7ecac6)

Donde:
- Total es la cantidad de Records usados para la experimentación.
- DF es la cantidad máxima de Records que puede tener un bucket.
- Depth es la cantidad máxima de bits que puede tener el índice, su tamaño se define como 2^DEPTH = DF.
- READ init index es la cantidad de leídas iniciales que se usan para traer el índice a memoria principal.
### Time
![Screenshot 2024-09-30 at 4 21 44 PM](https://github.com/user-attachments/assets/31a9e1ff-f02b-4bb8-b93e-4d31d0d2f2c3)


### Accesos a memoria secundaria
![Screenshot 2024-09-30 at 4 45 29 PM](https://github.com/user-attachments/assets/3ce07985-160f-45b7-a3cd-e66e43e8bc02)



## Extendible Hash - Employees
Los parámetros usados para esta experimentación fueron los que se muestran en la imagen.
![Screenshot 2024-09-30 at 4 32 20 PM](https://github.com/user-attachments/assets/a5786448-a2fa-4f4c-9495-8f20e041cd71)

Donde:
- Total es la cantidad de Records usados para la experimentación.
- DF es la cantidad máxima de Records que puede tener un bucket.
- Depth es la cantidad máxima de bits que puede tener el índice, su tamaño se define como 2^DEPTH = DF.
- READ init index es la cantidad de leídas iniciales que se usan para traer el índice a memoria principal.
### Time
![Screenshot 2024-09-30 at 4 33 10 PM](https://github.com/user-attachments/assets/cc074c51-218f-43a9-a43e-ac47199f1012)


### Accesos a memoria secundaria
![Screenshot 2024-09-30 at 4 41 12 PM](https://github.com/user-attachments/assets/5f12e87c-a8b1-43a6-b9bc-e7adc2955436)



## Análisis 

## Sequential File


## AVL Tree


## Extendible Hash


## Resultados

## Conclusiones

