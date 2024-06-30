> Le vamos a dar al modelo unos ejemplos de como deberia procesar la respuesta

## Few-shot prompting
Es una técnica en la cual se le da al modelo de lenguaje unos pocos ejemplos (normalmente entre uno y cinco) de entradas y sus correspondientes salidas para guiar la generación de respuestas. Estos ejemplos ayudan al modelo a comprender mejor el formato y el contexto deseado para la respuesta, mejorando así la relevancia y precisión del texto generado.

## ¿Cómo funciona?
1. Proporcionar Ejemplos: Incluye algunos ejemplos específicos de preguntas y respuestas similares a lo que deseas obtener.

2. Formatear el Prompt: Estructura el prompt de manera que incluya estos ejemplos y la tarea que se necesita realizar.

3. Generación de Respuesta: El modelo utiliza los ejemplos proporcionados para generar una respuesta que siga el mismo patrón.

## Beneficios del patrón
**1. Precisión**: Al proporcionar ejemplos claros, el modelo puede entender mejor el contexto y el formato esperado, lo que mejora la precisión de las respuestas.

**2. Adaptabilidad**: Permite que los modelos se adapten rápidamente a nuevas tareas sin necesidad de un entrenamiento adicional extenso.

## Ejemplos de uso:



### Creación de Chistes
#### Prompt:
```javascript
Genera un chiste corto:
1. ¿Por qué el libro de matemáticas está triste? -> Porque tiene demasiados problemas.
2. ¿Qué hace una abeja en el gimnasio? -> ¡Zum-ba!
3. ¿Qué le dijo un semáforo a otro? ->
```
#### Prompt:
```javascript
Pregunta: ¿Por qué el libro de matemáticas está triste?
Respuesta: Porque tiene demasiados problemas.
Pregunta: ¿Qué hace una abeja en el gimnasio?
Respuesta: ¡Zum-ba!
Pregunta: ¿Qué le dijo un semáforo a otro?
Respuesta: No me mires, me estoy cambiando.
Pregunta: ¿Qué le dijo un jaguar a otro jaguar?
Respuesta:
```
### Sugerencias de Regalos
#### Prompt:
```javascript
Ocasión: Cumpleaños de un niño de 8 años
Regalo: Un kit de construcción de LEGO temático que inspire la creatividad y el juego imaginativo.
Ocasión: Aniversario de boda
Regalo: Un conjunto de cenas románticas en casa, con velas perfumadas, vino y una selección gourmet de chocolates.
Ocasión: Graduación universitaria
Regalo:
```
### Análisis de sentimientos
#### Prompt:
```javascript
Clasifica los siguientes textos como positivos o negativos:
'Me encanta este producto' -> Positivo 
'Este es el peor servicio que he recibido' -> Negativo 
'La calidad es excelente' ->
```


## Prueba los siguientes prompts
||
|---|
||
||


## Sintaxis
**TAREA**

**EJEMPLO 1 -> RESULTADO 1**

**EJEMPLO 1 -> RESULTADO 1**

**EJEMPLO 1 ->**
