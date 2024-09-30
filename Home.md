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
###Objetivos específicos 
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
### Registro search(T key)
### bool add(Registro registro)
### bool remove(T key)

## Parse SQL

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

