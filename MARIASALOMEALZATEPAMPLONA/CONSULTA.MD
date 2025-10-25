# Cuestionario: Asincronismo y Consumo de APIs en JavaScript

*A continuación, responde cada una de las siguientes preguntas. Recuerda hacer un commit por cada pregunta principal que completes.*

### Pregunta 1: El Call Stack

* **1.1.** ¿Qué es el **Call Stack** en JavaScript? Explícalo con una analogía del mundo real que facilite su comprensión.


* **1.2.** ¿Qué significa el famoso error `Maximum call stack size exceeded` y cómo podrías provocarlo intencionalmente con un pequeño y simple fragmento de código? (Incluye el código de ejemplo).

**[ESPACIO PARA TU RESPUESTA 1]**

1.1 El callstack es una pila potenciada por JavaScript para llevar el registro de las funciones que se están ejecutando, además es una estructura de tipo último en netrar, primero en salir. 
Analogía: Supongamos que tenemos una lista de tareas para completar en un escritorio, imaginemos que cada tarea requiere que pausemos la actual para concentrarse en la nueva, el escritorio representa el callstack y cada tarea por completar representa una función que invocamos y debe ser completada, es decir, digamos que debemos completar la tarea C, luego nos damos cuenta que pra completarla debemos tener lista la tarea D, retiramos la C y continuamos con la D, pero haciendo la D nos damos cuenta que debemos completar primero la E, así que realizamos la E, luego la D y finalmente la C.

1.1.Maximum call stack size exceed significa que la pila que tenemos del callstack se llenó o se desbordó, tiende a ocurrir cuando las invocaciones superan el límite de memoria asignado por JavaScript, que sucede por recursión infinita sin tener condición de corte. 

Ejemplo: 

function invocacionInfinita () {
    return invocacionInfinita ();
}
 invocacionInfinita();
### Pregunta 2: Los Callbacks

* **2.1.** ¿Qué es un **"callback"** en JavaScript? Explica con tus propias palabras para qué se utilizaban principalmente en el contexto asíncrono.
* **2.2.** Investiga en internet sobre el término **"Callback Hell"** o **"Pyramid of Doom"**. Pega un ejemplo de código que lo ilustre y explica por qué esa estructura es problemática para la legibilidad y el mantenimiento del código a largo plazo.

**[ESPACIO PARA TU RESPUESTA 2]**
2.1. Un callback es una función que se pasa a otra con la intenicón de que sea ejecutada después una vez que la función principal haya terminado su respectiva tarea o al ocurrir un evento específico para continuar con el proceso; en el proceso asíncrono (operaciones que tardan tiempo, como leer un archivo o con un timeout) los callbacks se usan principalmente para manejar la respuesta del programa (que se ejecute el código después que la operación asíncrona se haya completado) y garantizar el orden (asegurar que las operaciones sea el correcto).

2.2. Ambos términos se usan para describir el fenómeno en el que se anidan múltiples callbackstípicamente para manejar una serie de operaciones asíncronas secuenciales. Esta estructura crea un código que se va indentando hacia la derecha de manera excesiva, asemejándose a una pirámide invertida.

Ejemplo: 
function paso1(callback) {
  setTimeout(() => {
    console.log('Paso 1 completado.');
    callback(null, 'Resultado del Paso 1');
  }, 1000);
}

function paso2(data, callback) {
  setTimeout(() => {
    console.log('Paso 2 completado con:', data);
    callback(null, 'Resultado del Paso 2');
  }, 500);
}

function paso3(data, callback) {
  setTimeout(() => {
    console.log('Paso 3 completado con:', data);
    callback(null, 'Resultado Final');
  }, 300);
}

Problemas con esta estructura:

Legibilidad (La Pirámide): La anidación profunda hace que el código sea muy difícil de leer y seguir. La lógica de negocio queda oculta tras los muchos niveles de funciones anidadas.

Mantenimiento y Modificación: Si necesitas insertar un nuevo paso entre paso1 y pas2, o cambiar el manejo de errores, tienes que deshacer y rehacer múltiples capas de anidación, lo cual es propenso a errores y lleva mucho tiempo.

Manejo de Errores Deficiente: El patrón de manejo de errores se vuelve repetitivo y engorroso. Tienes que verificar if (error) en cada nivel, lo que dispersa la lógica de manejo de errores y dificulta el debug (depuración).
---

### Pregunta 3: El Mundo de las APIs 

* **3.1.** ¿Qué es una **API** ? Explícalo de forma sencilla, como si se lo estuvieras explicando a alguien que no es programador.
* **3.2.** ¿Qué es una **API REST**? Describe brevemente sus características principales o principios.
* **3.3.** ¿Qué es un **Endpoint**? En el contexto de la API de Rick and Morty (`https://rickandmortyapi.com/api/character/2`), ¿qué parte de la URL representa el endpoint y qué información específica esperarías obtener de él?
* **3.4.** ¿Para qué sirve una herramienta como **Postman** o **Thunder Client** (la extensión de VS Code)? Describe su función principal en el desarrollo de software.
* **3.5. Códigos de Estado HTTP:** Investiga y explica qué representa cada una de las siguientes familias de códigos de estado. Para cada familia, menciona al menos un ejemplo de código específico y lo que significa. 🆕
    * **Codigos (100-199):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?
    * **Codigos (200-299):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?
    * **Codigos (300-399):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?
    * **Codigos (400-499):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?
    * **Codigos (500-599):** ¿Cuál es su propósito general?, ¿Qué indican este tipo de respuestas?

**[ESPACIO PARA TU RESPUESTA 3]**

3.1. Una API, por sus siglas Interfaz de Programación de Aplicaciones es un conjunto de reglas que permite que dos programas distintos se comuniquen entre si, definiendo as acciones que se pueden pedir, como se deben enviar esas solicitudes y el formato en el que se recibe la información a cambio, permite que por ejemplo una aplicación obtenga información o ejecute acciones de otra sin acceder directamente a su código interno, las API´s también permiten que distintos sistemas sean compatibles entre sí.

3.2. API rest es un principio para diseñar API´s usando HTTP de manera sencilla, entre sus características principales están: Recursos (URLs), verbos HTTP (GET, POST, PATCH, PUT, DELEETE), representaciones, códigoa de estado HTTP (indicar éxito o error)

3.3 Un endpoint es una ruta específica dentro de la API a la que se le hace la petición dentro de la url. 

en https://rickandmortyapi.com/api/character/2 el endpoint es la parte de /api/character/2 y se esperaría la información del personaje con id 2.

3.4 Postman y/o Thunder client son herramientas que permiten probar y depurar APIs sin tener que escribir código: Construir peticiones (GET, POST, headers, body). Ver la respuesta (status, headers, body JSON), repetir pruebas, crear colecciones de endpoints, autenticar peticiones (tokens), muy útiles durante el desarrollo y testing de APIs.

3.5. 100–199 (Informativos): Indican que la petición fue recibida y se continúa procesando.

Ejemplo: 100 Continue — el cliente puede continuar con la petición (usado en transferencias grandes).

200–299 (Éxito): La petición fue recibida, entendida y aceptada con éxito.

Ejemplo: 200 OK — la petición GET devolvió datos correctamente.

Ejemplo: 201 Created — POST que crea un recurso nuevo.

300–399 (Redirecciones): Indican que se requiere otra acción (normalmente una redirección).

Ejemplo: 301 Moved Permanently — recurso movido permanentemente a otra URL.

Ejemplo: 302 Found — redirección temporal.

400–499 (Errores del cliente): La petición contiene un error o no está autorizada.

Ejemplo: 400 Bad Request — la petición es inválida (payload mal formado).

Ejemplo: 401 Unauthorized — falta autenticación o token inválido.

Ejemplo: 403 Forbidden — autenticación válida pero no tiene permiso.

Ejemplo: 404 Not Found — el recurso solicitado no existe.

500–599 (Errores del servidor): El servidor falló al procesar una petición válida.

Ejemplo: 500 Internal Server Error — error genérico en el servidor.

Ejemplo: 503 Service Unavailable — servicio temporalmente no disponible (mantenimiento, sobrecarga).

---

### Pregunta 4: Las Promesas (La solución elegante)

* **4.1.** ¿Qué es una **Promesa (`Promise`)** en JavaScript? Describe detalladamente sus tres estados posibles: `pending`, `fulfilled` y `rejected`.
* **4.2.** ¿Cómo resuelven las promesas el problema del "Callback Hell"? Explica el papel que juegan los métodos `.then()`, `.catch()` y `.finally()` en el manejo de una promesa.

**[ESPACIO PARA TU RESPUESTA 4]**

---

### Pregunta 5: Async/Await (Azúcar sintáctico)

* **5.1.** ¿Qué son las palabras clave **`async`** y **`await`**? ¿Qué problema vienen a solucionar o mejorar en comparación con el uso de `.then()` y `.catch()`?
* **5.2.** A menudo se dice que `async/await` es "azúcar sintáctico" sobre las Promesas. ¿Qué significa esta afirmación? Explícalo con tus palabras.
* **5.3.** Tomando como base el código que creaste para la pregunta 4.3, reescríbelo utilizando la sintaxis `async/await` y un bloque `try...catch` para manejar tanto el caso de éxito como el de error.

**[ESPACIO PARA TU RESPUESTA 5]**