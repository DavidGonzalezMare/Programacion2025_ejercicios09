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