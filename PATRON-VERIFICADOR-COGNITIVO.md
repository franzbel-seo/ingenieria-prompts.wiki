> Le vamos a pedir al modelo que nos haga todas las preguntas que el considera necesarias para poder responder de manera adecuada a nuestros pedidos (tareas o preguntas)  

## Cognitive Verifier Pattern
El Cognitive Verifier Pattern (Patrón de Verificador Cognitivo) es una técnica de Ingeniería de Prompts que se utiliza para mejorar la calidad y la precisión de las respuestas de los modelos de lenguaje grande (LLM). Esta técnica funciona al instruir al LLM para que haga preguntas de seguimiento al usuario, con el fin de aclarar ambigüedades, obtener información adicional y asegurarse de que comprende correctamente la consulta del usuario.

## ¿Cómo funciona?
1. El usuario envía una consulta al LLM.

2. El LLM analiza la consulta y la procesa.

3. Si el LLM no está seguro de comprender la consulta o necesita más información, utiliza preguntas de seguimiento para aclararla.

4. El LLM utiliza la información obtenida de las preguntas de seguimiento para generar una respuesta más precisa y relevante.

## Beneficios del patrón
1. Mejora la precisión de las respuestas: Al obtener más información del usuario, el LLM puede generar respuestas más precisas y relevantes.

2. Reduce la ambigüedad: Las preguntas de seguimiento ayudan a aclarar ambigüedades en la consulta del usuario, lo que evita que el LLM genere respuestas incorrectas o irrelevantes.

3. Mejora la experiencia del usuario: El Cognitive Verifier Pattern puede mejorar la experiencia del usuario al proporcionar respuestas más precisas y relevantes, y al evitar malentendidos.

## Ejemplos de uso:
### Prompt inicial (ChatGPT):
```javascript
A partir de ahora, cuando le haga una pregunta, siga estas reglas:
1. Genere una serie de preguntas adicionales que le ayuden a responder con mayor precisión a mi pregunta.
2. Yo debo responder a las preguntas adicionales. 
3. Combine mis respuestas a las preguntas adicionales para producir la respuesta final a  mi pregunta.
```

### Prompt:
```javascript
¿Me puedes recomendar una buena película para ver este fin de semana?
```
## Gemini

### Prompt:
```javascript
A partir de ahora, cuando le haga una pregunta, siga estas reglas:
1. Genere una serie de preguntas adicionales que le ayuden a responder con mayor precisión a mi pregunta.
2. Yo debo responder a las preguntas adicionales. 
3. Combine mis respuestas a las preguntas adicionales para producir la respuesta final a  mi pregunta.
```

### Prompt:
```javascript
¿Me puedes recomendar un buen restaurante de comida italiana?
```

## Prueba los siguientes prompts
|Preguntas|
|---|
|Quiero hacer un viaje por carretera. ¿Qué debo tener en cuenta?|
| Quiero aprender a tocar un instrumento musical. ¿Cómo puedo empezar?|
|Estoy planeando una fiesta de cumpleaños. ¿Qué debo hacer?|
|¿Quiero aprender un nuevo idioma. ¿Cómo puedo empezar?|


## Sintaxis
A partir de ahora, cuando le haga una pregunta, siga estas reglas:
1. Genere una serie de preguntas adicionales que le ayuden a responder con mayor precisión a mi pregunta.
2. Yo debo responder a las preguntas adicionales. 
3. Combine mis respuestas a las preguntas adicionales para producir la respuesta final a  mi pregunta.

RESPUESTA

PROMPT

 
