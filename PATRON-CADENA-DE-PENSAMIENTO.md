> Le enseñamos a razonar al modelo

## Chain-of-thought prompting
Los prompts con cadena de pensamiento (o Chain-of-thought prompts en inglés) son aquellos en donde se le dan al modelo instrucciones con ejemplos de tareas de razonamiento intermedio, para resolver tareas que requieran un razonamiento complejo. Estos prompts se pueden ver como combinaciones de prompts con pocos ejemplos (Few-Shot) para obtener una respuesta a una tarea más compleja

## ¿Cómo funciona?
1. Descomponer el Problema: Divide la tarea o pregunta en una serie de pasos lógicos y secuenciales.

2. Proporcionar Pasos Intermedios: Incluye estos pasos en el prompt para guiar al modelo a través del proceso de razonamiento.

3. Generación de Respuesta: El modelo utiliza los pasos intermedios para generar una respuesta final que sea lógica y bien fundamentada.

## Beneficios del patrón
1. Claridad y Coherencia: Ayuda a asegurar que el modelo siga un proceso lógico y estructurado, mejorando la claridad y coherencia de las respuestas.

2. Manejo de Tareas Complejas: Permite al modelo abordar tareas complejas de manera más efectiva al descomponerlas en partes más simples.

3. Reducción de Errores: Al guiar el proceso de razonamiento, se reduce la probabilidad de errores o respuestas incorrectas.

## Ejemplos de uso:
### Sin cadena de pensamiento
```javascript
¿Cuánto tardará en secarse una línea de 10 metros pintada en el asfalto?
```

### Con cadena de pensamiento
#### Prompt:
```javascript
Pregunta: ¿Cuánto tardará en secarse una línea de 1 metro pintada en el asfalto?
Respuesta: 1 hora
Pregunta: ¿Cuánto tardará en secarse una línea de 3 metros pintada en el asfalto?
Respuesta: 1 hora
Pregunta: ¿Cuánto tardará en secarse una línea de 7 metros pintada en el asfalto?
Respuesta: 1 hora
Pregunta: ¿Cuánto tardará en secarse una línea de 10 metros pintada en el asfalto?
Respuesta:
```
### Con cadena de pensamiento de ChatGPT
#### Prompt:
```javascript
Resuelve el siguiente enigma lógico usando 'Chain-of-thought prompting':

Enigma: Tres amigos compran un pastel por $15. Cada uno da $5 al encargado, quien pasa el dinero al dueño. El dueño dice que el pastel cuesta $10 y envía $5 de vuelta con el encargado. El encargado no sabe cómo dividir los $5 y da $1 a cada amigo, quedándose con $2. Ahora, cada amigo ha pagado $4, lo que suma $12. Con los $2 del encargado, eso suma $14. ¿Dónde está el dólar faltante?

Desglosa el enigma en pasos intermedios y proporciona razonamientos detallados para cada paso
```


## Sintaxis
TAREA
RAZONAMIENTO 1
RAZONAMIENTO 2
RAZONAMIENTO 3
