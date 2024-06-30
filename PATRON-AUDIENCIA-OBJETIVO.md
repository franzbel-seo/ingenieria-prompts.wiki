> Le vamos a pedir al modelo que actúe como si estuviera hablando con una determinada audiencia

## Audience Persona Pattern
El Audience Persona Pattern es una técnica de ingeniería de prompts utilizada para instruir a un gran modelo de lenguaje (LLM) como Gemini o ChatGPT a generar respuestas adaptadas a un público específico. Este patrón se basa en la idea de que el LLM debe "actuar como si estuviera hablando con" la audiencia objetivo, utilizando un lenguaje, tono y estilo apropiados para ese grupo de personas.
## ¿Cómo funciona?
El Audience Persona Pattern se implementa típicamente al proporcionar al LLM información sobre la audiencia objetivo, como:

1. Edad: ¿Son niños, adolescentes, adultos jóvenes, adultos o personas mayores?

2. Nivel educativo: ¿Tienen un bajo nivel de educación, educación secundaria, educación superior o un título avanzado?

3. Conocimientos técnicos: ¿Están familiarizados con el tema en cuestión o necesitan una explicación más básica?

4. Intereses: ¿Qué les apasiona o les interesa?

5. Objetivos: ¿Qué quieren aprender o lograr con la interacción?

Basándose en esta información, el LLM puede ajustar su estilo de comunicación para adaptarse a las necesidades y expectativas de la audiencia objetivo. Por ejemplo, al hablar con niños, el LLM puede usar un lenguaje más simple, oraciones más cortas y ejemplos más concretos. Al hablar con expertos en un campo técnico, el LLM puede usar un lenguaje más especializado, terminología técnica y referencias a investigaciones relevantes.

## Beneficios del patrón
1. Mayor claridad y comprensión: Al adaptar su estilo de comunicación a la audiencia objetivo, el LLM puede aumentar la claridad y la comprensión de sus respuestas. Esto puede ser especialmente útil en situaciones donde el tema es complejo o la audiencia tiene diferentes niveles de conocimiento.

2. Mayor compromiso: Al utilizar un lenguaje y un tono atractivos para la audiencia objetivo, el LLM puede aumentar su compromiso y hacer que la interacción sea más agradable.

3. Mayor eficacia: Al adaptar sus respuestas a las necesidades específicas de la audiencia objetivo, el LLM puede ser más eficaz en el logro de los objetivos de la interacción.


## Ejemplos de uso:
### ChatGPT
### Prompt inicial:
```javascript
Explica de donde obtiene su información ChatGPT.  Asume que no tengo formación en ciencias computacionales y tengo 10 años
```

### Prompt:
```javascript
Explica cómo funciona ChatGPT. Asume que soy Cristóbal Colón
```
## Gemini
### Prompt:
```javascript
Explica cómo funciona Gemini. Asume que soy Cristóbal Colón
```

### Prompt:
```javascript
¿ Cómo crear un curso online de cocina que permita a mi público objetivo aprender nuevas recetas, mejorar sus habilidades culinarias, descubrir diferentes gastronomías del mundo, impresionar a  sus amigos y familiares con mis platos?

Asume que el público objetivo son aficionados a la cocina de entre 12 y 15 años interesados en aprender nuevas recetas y técnicas culinarias.
```

## Prueba los siguientes prompts
|Preguntas|
|---|
||
||
||
||


## Sintaxis
TAREA
Asume que... 
