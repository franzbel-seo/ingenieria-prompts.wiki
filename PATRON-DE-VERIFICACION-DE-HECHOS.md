> Le pedimos al modelo que cree una lista de verificación.

## Fact-Checklist Pattern
Es una técnica diseñada para garantizar la precisión y veracidad del contenido generado por un modelo de inteligencia artificial. Este patrón implica la creación de una lista de verificación de hechos clave que deben ser considerados y confirmados en las respuestas generadas.

## ¿Cómo funciona?


1. Se le solicita al LLM que genere una respuesta a una consulta o tarea.

2. Además de la respuesta, el LLM también genera una lista de hechos que utilizó para generar la respuesta.

3. El usuario puede entonces revisar la lista de hechos para verificar la precisión de la respuesta.

## Beneficios del patrón

1. **Facilidad de Verificación**: Permite una verificación fácil y rápida de los hechos mencionados en la respuesta.

## Ejemplos de uso:

#### Prompt:
```javascript
A partir de ahora, cada vez que proporciones una respuesta genera un conjunto de hechos contenidos en la respuesta. El conjunto de hechos debe aparecer al final de la respuesta. El conjunto de hechos deben ser los hechos fundamentales que podrían socavar la veracidad del resultado si alguno de ellos es incorrecto.
```
#### Prompt:
```javascript
¿Cuales son los efectos del cambio climático?
```

## Incluir las fuentes
#### Prompt:
```javascript
¿Cuáles son los efectos del cambio climático?. Para que pueda evaluar mejor la información y aprender más sobre el tema, me gustaría que me proporcionaras enlaces a las fuentes que consultaste al elaborar tu respuesta.

```


## Sintaxis

SOLICITAR UNA LISTA DE VERIFICACIÓN DE HECHOS

TAREA