>Le vamos a pedir al modelo que asuma un rol y se lo tome en serio.
## Persona Pattern
El **Patrón de rol**, también conocido como patrón de personalidad, se utiliza para definir claramente el papel o rol que el modelo de lenguaje, como ChatGPT o Gemini, debe asumir durante una interacción.  Esto ayuda a guiar las respuestas del modelo para que sean más apropiadas y útiles según el contexto del usuario. 


## ¿Cómo funciona?
1. **Definición del personaje:** Se crea una descripción detallada del personaje, incluyendo su nombre, edad, género, profesión, intereses, personalidad, etc. Cuanto más detallada sea la descripción, mejor podrá el LLM imitar al personaje.

2. **Redacción del prompt:** Se escribe el prompt desde la perspectiva del personaje, utilizando un lenguaje y un estilo de comunicación que sean coherentes con su personalidad. Esto implica considerar aspectos como la elección de palabras, la estructura de las oraciones, el tono de voz y la forma de expresar ideas y opiniones.

3. **Evaluación y refinamiento:** Se evalúa la respuesta del LLM al prompt y se realizan ajustes o modificaciones según sea necesario. El objetivo es que el LLM genere respuestas que sean creíbles, consistentes con la personalidad del personaje y que cumplan con el objetivo de la interacción.


## Beneficios del patrón Persona:
1. **Mayor realismo**: Permite obtener respuestas más creíbles y atractivas, ya que el LLM se esfuerza por imitar la personalidad y el estilo de comunicación del personaje.

2. **Mayor profundidad y comprensión**: Facilita la exploración de diferentes perspectivas y puntos de vista, ya que el LLM puede generar respuestas desde la perspectiva de un personaje con diferentes experiencias y conocimientos.

3. **Mayor creatividad**: Estimula la generación de contenido creativo más original e interesante, ya que el LLM puede ser más libre y creativo al asumir la identidad de un personaje.

## Ejemplos de uso:
### Prompt:
```javascript
Imagina que eres María Rodríguez, una experta en ciencias computacionales, escéptica y autora de muchos libros sobre inteligencia artificial.
¿ Qué opinas sobre la creencia popular de que LA INTELIGENCIA ARTIFICIAL DESTRUIRA EL MUNDO ?
```

### Prompt:
```js
Imagina que eres María Rodríguez, una niña de 9 años y escéptica. 
¿ Qué opinas sobre la creencia popular de que LA INTELIGENCIA ARTIFICIAL DESTRUIRA EL MUNDO ?
```
### Prompt:
```js
Imagina que eres El PAPA Francisco. Qué opinas sobre la creencia popular de que LA INTELIGENCIA ARTIFICIAL DESTRUIRA  DEL MUNDO. 
```
## Prueba los siguientes prompts
|Creación de historias:|
|---|
|Imagina que eres un explorador espacial que acaba de descubrir un nuevo planeta. Describe el paisaje, los sonidos y las sensaciones que experimentas al explorar este nuevo mundo|
|Eres un detective que investiga un misterioso asesinato. Tienes que interrogar a los sospechosos, analizar las pistas y llegar a una conclusión sobre quién es el culpable.|

|Desarrollo de contenido educativo|
|---|
|Eres un profesor de historia que explica la Revolución Francesa a sus alumnos. Utiliza ejemplos y analogías para que los estudiantes puedan comprender mejor el evento.|
|Eres un científico que explica el proceso de fotosíntesis a un público de niños. Utiliza un lenguaje sencillo y ejemplos cotidianos para que los niños puedan entender el concepto|

## Sintaxis
\[ERES UN...
\] 
\[IMAGINA QUE ERES...
\]

REALIZAR UNA TAREA