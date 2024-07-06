> Le proporcionamos al modelo una plantilla para sus respuestas.

##  Template pattern
El Template Pattern es una técnica utilizada en la ingeniería de prompts para crear estructuras predefinidas que guían la generación de respuestas de modelos de lenguaje como ChatGPT.
## ¿Cómo funciona?

1. **Crea la plantilla**: Proporciona al modelo una plantilla que usara para responder. Usa placeholders(marcadores de posición) para identificar las áreas de la plantilla que el modelo de lenguaje debe completar con información específica.

2. **Define la tarea**: Determina qué tipo de contenido deseas generar, como un informe, un correo electrónico, una descripción de producto o un cuestionario.



## Beneficios 
1. **Consistencia**: Asegura un formato uniforme en múltiples solicitudes.

2. **Eficiencia**: Reduce el tiempo de formulación de prompts para tareas repetitivas.

3. **Claridad**: Estructura la información de manera organizada y fácil de entender para el modelo.
Escalabilidad: Facilita la generación de múltiples prompts similares rápidamente.

4. **Control**: Permite ajustar aspectos específicos del output manteniendo una estructura coherente.

## Ejemplos de uso:
### Prompt:
```javascript
Voy a darte una plantilla para que la uses en tus respuestas. Las PALABRAS EN MAYÚSCULA son mis marcadores de posición. Reemplaza mis marcadores de posición con tu respuesta. Mi plantilla es:

***Pregunta:***PREGUNTA
***Respuesta:***RESPUESTA

Voy a proporcionarte los datos a formatear en el siguiente prompt. Crea 10 preguntas usando mi plantilla

```

### Prompt:
```javascript
POR QUÉ FINLANDIA, EL PAÍS CON LA "MEJOR EDUCACIÓN DEL MUNDO", ESTÁ TRANSFORMANDO LA ARQUITECTURA DE SUS ESCUELAS


Desde hace años Finlandia parece haber encontrado la fórmula para obtener resultados educativos sobresalientes.

Los niños finlandeses inician la educación formal a los 7 años, tienen jornadas escolares más cortas, vacaciones más largas, muy pocas tareas y no hacen exámenes.

Y aunque su modelo ha demostrado ser un éxito, como lo prueba el estudio internacional PISA, el país no deja de innovar en su sistema educativo.

Hace un año, todos los centros de enseñanza del país nórdico introdujeron el método conocido como phenomenon learning, mediante el que las materias tradicionales son desplazadas por proyectos temáticos en los que los alumnos se apropian del proceso de aprendizaje.

Parte de las reformas vienen impuestas por la adaptación a la era digital, en la que los niños ya no dependen de los libros para aprender. Pero tampoco de las aulas, al menos no como las conocemos ahora.

ADIÓS A LAS PAREDES

Las escuelas finlandesas están en medio de una gran reforma siguiendo los principios del open-plan o espacio abierto.
¿De qué se trata esto?
Hay una palabra que lo podría resumir: flexibilidad.

Los tradicionales salones cerrados se transforman en espacios multimodales, que se enlazan unos con otros mediante paredes de cristal y divisiones movibles.
El mobiliario es ajustable e incluye sofás y pufs. Nada parecido a las escuelas de pupitres que la mayoría de nosotros conocemos.
"No hay una clara división o distinción entre los espacios de pasillo y las clases", le dice a BBC Mundo Reino Tapaninen, jefe de arquitectos de la Agencia Nacional de Educación de Finlandia.
De este modo, explica, los profesores y los estudiantes pueden elegir el espacio más adecuado para llevar a cabo un trabajo o un proyecto en función de si es individual, en equipo o en grupos más grandes.

"No se trata de espacios totalmente abiertos", le explica a BBC Mundo Raila Oksanen, consultora de la firma finlandesa FCG, sino que el open-plan se basa en crear áreas de estudio "flexibles y modificables".
"Los niños tienen diferentes formas de aprender", agrega, por lo que los espacios versátiles "hacen posible formar distintos equipos, basándose en la forma en que los niños aprenden, prefieren trabajar y pasan su tiempo de estudio".

APERTURA FÍSICA Y MENTAL

El concepto del open-plan debe ser entendido de forma amplia, no sólo arquitectónicamente, sino también pedagógicamente.

Cuando hablamos del open-plan no se trata tanto de un espacio abierto en sentido estricto, enfatizó la consultora, sino de algo como un "estado mental".
Tradicionalmente, los salones de clases "fueron diseñados para satisfacer las necesidades de los profesores", dijo Oksanen.

"La apertura apunta a que la escuela responda a las necesidades individuales de los alumnos, dejándoles tomar la responsabilidad de su aprendizaje e impulsándolos a aumentar su autorregulación", agrega la consultora.

Ese es precisamente uno de los objetivos del nuevo plan de estudios finlandés: aumentar la participación de los alumnos.

"Los propios alumnos establecen metas, resuelven problemas y completan su aprendizaje en base a objetivos".

DIFERENTES AMBIENTES PARA LA ENSEÑANZA

La idea del diseño abierto no es totalmente nueva en Finlandia.
Las primeras escuelas bajo el principio del plan o diseño abierto fueron desarrolladas en los años 60 y 70, y en esa época eran como grandes salones separados por paredes delgadas y cortinas, apunta el jefe de arquitectos de la Agencia de la Educación.
Pero, en ese momento la cultura de la enseñanza y los métodos de trabajo no estaban diseñados para ese tipo de ambiente de aprendizaje y había también problemas con el ruido y la acústica, así que las clases cerradas regresaron en los 80 y 90.
Uno de los objetivos particulares de la reforma del plan de estudios fue desarrollar nuevos ambientes de aprendizaje y métodos de trabajo.
Esos espacios deben inspirar el aprendizaje, pero no tienen que limitarse a la escuela, ni siquiera a un lugar físico.

"Deben usarse otros espacios, como salir a la naturaleza, visitar museos o empresas", dice Tapaninen.
"Los videojuegos y otros ambientes virtuales también se reconocen con frecuencia como ambientes para el aprendizaje.
"La tecnología juega un creciente y significante rol en las rutinas diarias de la escuela, permitiendo a los alumnos involucrarse más fácilmente en el desarrollo y selección de su propio ambiente".

FUERA ZAPATOS

Resuelta la cuestión del modelo de trabajo, el diseño abierto aún se enfrentaba a una serie de limitaciones.
Cuando se renueva el modelo de operación de una escuela, hay principalmente dos retos a los que hacer frente: el ruido y la luz, y ambos deben tenerse en cuenta para crear un buen ambiente de aprendizaje.
¿Cómo se resolvió esta cuestión?
"El uso de alfombras en el suelo en lugar de vinilo duro eliminó el ruido causado por el mobiliario y la gente caminando", dice el arquitecto.
Y algo menos costoso, las escuelas se han convertido en espacios "sin zapatos": los alumnos se quitan los zapatos cuando entran o usan calzado suave solo para interior.
Pero las preocupaciones no acabaron ahí. La cuestión de la seguridad también fue un motivo de debate en el modelo de las escuelas abiertas.
"En Finlandia hemos tenido casos en los que un intruso atacó una escuela y mató a estudiantes y profesores", cuenta Tapaninen.
En 2007, un estudiante de 18 años les disparó a sus compañeros y dejó ocho muertos en una escuela en Tuusula.
Así que se adoptaron varias medidas: cada escuela está obligada a hacer un plan de seguridad con base en el análisis de los riesgos, se llevan a cabo simulacros al inicio de cada curso y generalmente hay varias rutas de escape en cada espacio.


¿El hecho de que sean espacios abiertos convierte a las escuelas finlandesas en más vulnerables ante un ataque?
"La conclusión es que esa transparencia y apertura ayuda a la seguridad y fácil orientación hacia rutas de escape, más que las clases cerradas y los pasillos", agrega el jefe de arquitectos.


UN MODELO DE ÉXITO


En Finlandia hay 4.800 escuelas de enseñanza primaria, secundaria y superior. Anualmente se construyen o se reforman entre 40 y 50 establecimientos, explica Tapaninen.

En la mayor parte de esas obras se está aplicando el concepto del diseño abierto.

"Los proveedores, las escuelas y sus usuarios pueden elegir libremente su propio concepto de ambiente de aprendizaje dependiendo de la visión local, el plan de estudio, cultura de trabajo y métodos", afirma el arquitecto.

"Aparentemente, la tendencia de la apertura en los ambientes educativos se está convirtiendo en la favorita".

```
##### NOTA: 
**Fuente**
https://www.bbc.com/mundo/noticias-41232085

**Tema**

Finlandia esta transformando la arquitectura de sus escuelas.

### Prompt:
```javascript
Crea 10 preguntas usando el contenido de: https://platform.openai.com/docs/guides/prompt-engineering

```
##### NOTA: 
**Fuente**

https://platform.openai.com/docs/guides/prompt-engineering

**Tema**
Prompt engineering

## Sintaxis
PLANTILLA Y TAREA

DATOS
