![Generalitat](./images/generalitat.png) ![Calidad](./images/calidad.png) &nbsp;&nbsp;![Union europea](./images/unioneuropea.png) &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  ![Mare Nostrum](./images/iesmarenostrum.png)


<br>

# Instrucciones generales

- **Entorno:** Visual Studio 2022 (Community). Proyectos **Windows Forms y Consola** en C#.
- **Alcance del Tema 9:** POO, Bases de Datos, Persistencia en la Nube.
- **Estilo de código (Microsoft):**
  - Variables y parámetros: *camelCase* (p. ej., precioNeto).
  - Constantes/propiedades: *PascalCase* (p. ej., Iva, TipoCambio).
  - Controles en Forms: `txtNombre`, `lblResultado`, `btnCalcular`, etc.
  - Funciones: *PascalCase* (p. ej. `CalcularPrecioTotal()`);
	POO:
  - Nombres de clases: *PascalCase* (p.ej. Clase `Profesor`). Uso de sustantivos.
  - Nombres de campos: *camelCase* anteponiendo un guión bajo (p.ej. `_nombreProfesor`) Uso de sustantivos o adjetivos.
  - Nombres de métodos: *PascalCase* (p.ej.  `CalcularDescuento`) Uso de verbos.
  - Nombres de propiedades: *PascalCase* (p.ej. `Edad`) Mismo nombre del campo que encapsula.

- Buenas prácticas exigidas:
  - Evita duplicar código: modulariza lectura, impresión, cálculo y validación cuando tenga sentido
  - Valida entradas (TryParse) cuando se pida lectura segura.
  - Salidas con **cadenas interpoladas y formato** (C2, P1, N0, …) cuando aplique.


<br>

## Ejercicio 1. Implementación de la persistencia de una tabla de Studiantes en Supabase (Consola)

Realizar, siguiendo las indicaciones del tema 9, una aplicación de Consola que trabaje con una tabla de estudiantes. 

Hacer el registro en Supabase, crear la tabla students, el modelo de datos, conexión a supabase, repositorio y controlador, así como un pequeño programa Main para hacer las pruebas básicas.

<br>

## Ejercicio 2. Programa menú para trabajar con la tabla estudiantes. (Consola)

Realizar un nuevo programa que permita trabajar **con un menú** para acceder a la tabla de supabase de estudiantes. 

Vamos a **añadir el campo dni** a la tabla para que guardemos también ese dato de cada estudiante (podéis hacer una nueva tabla en supabase o modificar la tabla `students` ya creada).

El menú puede tener las siguientes opciones:

![Ejercicio2](./images/imagen02.jpg)


<br>

## Ejercicio 3. Programa menú para trabajar con una tabla de tu elección. (Consola)

Con el objetivo de repasar los conceptos vistos durante el tema y el ejercicio 2, crea en Supabase una nueva tabla a tu elección (con los campos que pienses que pueden resultar interesantes) y realizar un programa similar al ejercicio 2 que permita trabajar **con un menú** para acceder a esa tabla. 

Posibles ideas para tablas: Libros, Videojuegos, Discos, Empleados, Productos...

<br>

## Ejercicio 4. Formulario para trabajar con la tabla de estudiantes.

Realizar un programa de Formulario en el que tengamos las mismas opciones que se nos presentan en el ejercicio 2 y nos permitan trabajar con la tabla de estudiantes, con las opciones que aparecen en la siguiente imagen:

<br>

![Ejercicio4](./images/imagen04a.jpg)


<br>

## Ejercicio Integrador 5. 

### Primera parte (2p.)

Modificar el ejercicio implementado en el ejercicio 4 para que los estudiantes aparezcan en un listBox en vez de en un label.

<br>

![Ejercicio5a](./images/imagen05a.jpg)

De momento la introducción de los datos la vamos a hacer **mediante InputBox**.  

Se tendrá en cuenta la comprobación de los datos introduccidos (dni, edad, nombre, no repetición de dnis...).

Aquí os dejo un pequeño vídeo en el que podéis ver la ejecución del programa hasta este momento:

[Ejercicio 5 primera parte](https://gvaedu-my.sharepoint.com/:v:/g/personal/d_gonzalezarco_edu_gva_es/IQAKED7Q0y8aS6dMDR4RDMRrAWyYX7V4d_ZSMDrhRczbU2Y)

<br>

### Segunda parte (2 p.)

Vamos a modificar nuestro programa para que la **introducción de un nuevo estudiante y la edición de un estudiante existente se haga a través de un formulario** (preferiblemente el mismo formulario para las dos cosas).  
En el caso de añadir mostraremos el formulario vacío, mientras que al editar elegiremos mediante id el estudiante a editar y mostraremos en el formulario los datos de ese estudiante.

Se valorará la validación de los datos introducidos en el formulario.  
Aquí os dejo un pequeño vídeo en el que se muestra este funcionamiento:

[Segunda parte](https://gvaedu-my.sharepoint.com/:v:/g/personal/d_gonzalezarco_edu_gva_es/IQDdAbpopT5JR63F0k54GV19Af6A9jpiHmScHgoq2QFKoCw)


<br>

### Tercera parte (2 p.)

Vamos a añadir una serie de botones con iconos, que nos van a permitir realizar estas operaciones CRUD mediante **el objeto que se encuentre en la posición** que tengamos seleccionada en el ListBox:

<br>

![Ejercicio5b](./images/imagen05b.jpg)

<br>

![Ejercicio5c](./images/imagen05c.jpg)

<br>

### Cuarta parte (1 p.)

Añadir unos botones que permitan navegar por los elementos del ListBox (Primero, Último, Siguiente, Anterior).

<br>

![Ejercicio5d](./images/imagen05d.jpg)

<br>

No es necesario implementar todos los apartados.


## Ejercicio Integrador 6. 

Vamos a ampliar el ejercicio 5 (os recomiendo hacer una copia del mismo), para que nuestra aplicación pueda gestionar los cursos del centro escolar, así como sus estudiantes.

Tendremos una nueva tabla `courses` en Supabase que tendrá los campos `id`, `name` y `hours`. 

Por otro lado la tabla `students` tendrá un nuevo campo `id_course` que será una clave ajena al campo `id` de `courses`, y que nos permitirá reflejar la relación **1 a N** entre `courses` y `students`.

<br>

### Primera parte. Formulario de Cursos (1 p.)

Nuestra aplicación tendrá como pantalla inicial un simple formulario en el que tendremos dos botones:

![Ejercicio6a](./images/imagen06a.jpg)

Al pulsar sobre el botón **Gestión Alumnos** nos aparecerá el formulario que hemos ido trabajando en el ejercicio 5, en el que gestionamos la lista de todos los alumnos del centro:

![Ejercicio6b](./images/imagen06b.jpg)

<br>

Al pulsar el botón de **Gestión Cursos** nos aparecerá el siguiente formulario que nos permite gestionar la creación, edición y eliminación de cursos de nuestro centro.

![Ejercicio6c](./images/imagen06c.jpg)

<br>

### Segunda parte. Asignación de alumnos a cursos. (1p.)

Vamos a gestionar ahora la asignación de alumnos para cursos.

Esto, de momento, lo vamos a hacer en el formulario de Añadir/Editar Alumno.  
En ese formulario vamos a añadir un ComboBox que nos va a permitir seleccionar o mostrar el curso al que pertenece el alumno. 

Vemos en el siguiente vídeo el funcionamiento descrito:

[Vídeo](https://gvaedu-my.sharepoint.com/:v:/g/personal/d_gonzalezarco_edu_gva_es/IQAKkYnzHLpnTrDloOXj2rROAe19pUv5uVWwp852X2KW25s)

<br>

### Tercera parte. Mejora del formulario de cursos. (1p.)

Vamos a desarrollar una mejora en el formulario de cursos, que nos permita, cada vez que seleccionamos un curso, mostrar en otro listBox los alumnos pertenecientes a ese curso:

![Ejercicio6d](./images/imagen06d.jpg)

<br>

Además, podemos añadir dos botones mas.  

- Un botón que nos permitirá "desmatricular" a un alumno de un curso. Al pulsarlo preguntaremos si estamos seguros y ese alumno pasará a no estar asignado a ningún curso.

- Un botón que nos permitirá matricular a un alumno al curso. Nos aparecerá un formulario con la lista total de alumnos y podremos "matricularlo".

![Ejercicio6e](./images/imagen06e.jpg)

<br>

Aquí os dejo un vídeo con el funcionamiento final de este ejercicio 6. 

[Vídeo apartado 3](https://gvaedu-my.sharepoint.com/:v:/g/personal/d_gonzalezarco_edu_gva_es/IQCD_IVF-YIZS6TRXlTReEb2Abt2K5X-iUNRzVJ8OysU0fE)

No es necesario implementar todos los apartados.










