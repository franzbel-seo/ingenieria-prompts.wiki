> Le vamos a pedir al modelo que nos pregunte todo lo que quiere saber antes de responder

## Flipped Interaction Pattern

En el ámbito de la ingeniería de prompts, el Flipped Interaction Pattern (Patrón de Interacción Invertida) representa un enfoque alternativo para la interacción entre humanos y modelos de lenguaje. En lugar de que el usuario formule preguntas o proporcione instrucciones directas al modelo, el patrón invertido permite que el modelo tome la iniciativa y haga preguntas al usuario para comprender mejor sus necesidades y objetivos.
## ¿Cómo funciona?
1. **Inicio**: El usuario inicia la interacción con el modelo, proporcionando una descripción general de su objetivo o tarea.

2. **Preguntas del modelo**: El modelo comienza a hacer preguntas al usuario para obtener información más detallada sobre sus necesidades y preferencias.

3. **Respuestas del usuario**: El usuario responde a las preguntas del modelo, proporcionando información adicional y aclarando sus expectativas.

4. **Iteración**: El modelo puede continuar haciendo preguntas adicionales o solicitar información específica en función de las respuestas del usuario.

5. **Solución**: Una vez que el modelo tenga una comprensión clara de los requisitos del usuario, puede generar una solución, completar una tarea o proporcionar la información solicitada.

## Beneficios del patrón
1. **Reducción de la carga cognitiva del usuario**: El usuario no necesita formular preguntas o instrucciones complejas, lo que simplifica la interacción.

2. **Mayor precisión y relevancia**: El modelo puede enfocarse en preguntas específicas y relevantes, lo que aumenta la probabilidad de obtener una solución precisa.

3. **Personalización**: El modelo puede adaptar su estilo de interacción y lenguaje a las preferencias del usuario.

4. **Descubrimiento de necesidades ocultas**: El modelo puede identificar necesidades o deseos que el usuario no haya expresado explícitamente.

5. **Aprendizaje continuo**: El modelo puede aprender de las interacciones con diferentes usuarios, mejorando su capacidad para comprender y responder a las necesidades de forma general.

## Ejemplos de uso:
### Prompt inicial:
```javascript
1. Hazme preguntas sobre MIS NECESIDADES Y OBJETIVOS DE APRENDER INGLÉS
2. Repite las preguntas hasta  que tengas suficiente información  para CREAR UN PLAN DE ESTUDIOS PERSONALIZADO
3. Hazme la primera pregunta.
```
### Prompt:
```javascript
1. Hazme preguntas para PLANIFICAR UN VIAJE A FRANCIA
2. Repite las preguntas hasta  que tengas suficiente información  para CREAR UN PLAN DE VIAJE
3. Hazme la primera pregunta.
```

## Prueba los siguientes prompts
### Escribir diferentes tipos de contenido creativo
|Mi tarea|Tarea del modelo|
|---|---|
|Crear una canción infantil sobre la importancia de la amistad| Escribir la canción |
|Crear un correo electrónico informal a un compañero de trabajo para coordinar una reunión| Escribir un correo|


## Sintaxis
**1. Hazme preguntas para | sobre** \[PLANIFICAR UN VIAJE A FRANCIA\]

**2. Repite las preguntas hasta**  \[que tengas suficiente información  para CREAR UN PLAN DE VIAJE\]

**3. Hazme la primera pregunta.**