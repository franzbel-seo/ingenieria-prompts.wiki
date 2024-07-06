> Le pedimos al modelo que juegue con nosotros.

## gameplay pattern
Generamos interacción con el LLM de manera similar a un juego o desafío. Este patrón se emplea para hacer la tarea más atractiva, entretenida y clara, facilitando así la comprensión y resolución de problemas por parte del usuario.
## ¿Cómo funciona?

1. **Definir el Objetivo del Juego**: El primer paso es definir claramente el juego o escenario que se simulará.

2. **Establecimiento de reglas**: Se establecen las reglas que gobernaran el juego.

3. **Iteración y Refinamiento**: El patrón de juego es de naturaleza iterativa. El modelo evalúa las respuestas del usuario y proporciona comentarios o indicaciones adicionales



## Ejemplos de uso:
### Prompt:
```javascript
Vamos a jugar un juego relacionado con APRENDER INGLÉS.
Estas son las reglas:
1. Tu me vas a proporcionar la descripción en inglés de un objeto. 
2. Yo voy a escribir el nombre del objeto en inglés. 
3. Tu me dirás que tan bien resolví la tarea.
Harás las preguntas hasta que te diga que pares.
Dame la primera pregunta
```
## Sintaxis
ESTBLECEMOS EL OBJETIVO DEL JUEGO

REGLAS

DAME LA PRIMERA PREGUNTA
