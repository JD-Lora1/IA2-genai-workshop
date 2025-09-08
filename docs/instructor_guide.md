# Guía del Instructor (Instructor Guide)

*Este documento está en español, pero las palabras clave se incluyen entre paréntesis en inglés.*

## Objetivos de la clase

Explicar a estudiantes los conceptos fundamentales de evaluación de sistemas generativos de lenguaje natural, incluyendo métricas automáticas (automatic metrics) y evaluación humana (human evaluation).  El taller utiliza **python**, **Jupyter**, y una aplicación **Gradio** interactiva para permitir que los alumnos experimenten con métricas como **BLEU**, **ROUGE**, **BERTScore**, y **BLEURT**, así como con la rúbrica **MQM**.

## Conceptos clave

- **Métrica (metric)**: Una función que asigna un número para evaluar la calidad de un texto generado en comparación con uno o más textos de referencia.  Ejemplos: BLEU, ROUGE.
- **n-grama (n-gram)**: Secuencia de *n* palabras consecutivas en un texto.  Las métricas como BLEU se basan en la coincidencia de *n*-gramas【810535653982499†L62-L140】.
- **Embeddings (embeddings)**: Representaciones vectoriales de palabras o frases que capturan su significado contextual.  Las métricas como BERTScore y BLEURT utilizan embeddings para comparar textos【183871803919365†L39-L58】.
- **Correlación (correlation)**: Medida estadística que indica qué tan bien una métrica automática está alineada con la evaluación humana.  Por ejemplo, las competiciones WMT buscan maximizar la correlación entre métricas y evaluaciones humanas【310327802452845†L10-L18】.
- **Sesgo (bias)**: Tendencia de una métrica a favorecer ciertos estilos o estructuras, lo cual puede llevar a evaluaciones injustas.  Por ejemplo, métricas basadas en *n*-gramas penalizan paráfrasis y cambios en el orden de las palabras【183871803919365†L31-L62】.
- **Evaluación humana (human evaluation)**: Proceso de pedir a personas que juzguen la calidad de un texto generado.  Suele ser costoso y lento, pero es más confiable en casos ambiguos【579992067769569†L47-L55】.
- **MQM (Multidimensional Quality Metrics)**: Marco de evaluación analítica que utiliza una tipología de errores y modelos de puntuación para medir la calidad de una traducción【884654263888007†L76-L90】.

## Preguntas de comprensión

1. ¿Por qué las métricas basadas en *n*-gramas pueden no reflejar correctamente la calidad semántica de una traducción?  
2. ¿Qué ventajas ofrecen los *embeddings* sobre las coincidencias exactas de palabras?  
3. ¿Cuál es la diferencia entre precisión (precision) y recuerdo (recall) en el contexto de BLEU y ROUGE?  
4. ¿Cómo puede la evaluación humana complementar a las métricas automáticas?  
5. ¿Qué dimensiones incluye la rúbrica MQM-lite propuesta en la aplicación?  

## Trampas comunes

- **Metric absolutism**: Creer que una métrica automática representa la verdad absoluta.  Ninguna métrica captura todos los aspectos de calidad; siempre se recomienda combinar varias métricas y evaluación humana.【579992067769569†L12-L30】
- **Pequeño tamaño de muestra**: Evaluar sistemas con muy pocos ejemplos puede llevar a conclusiones erróneas.  Utilizar al menos 10–20 ejemplos en los ejercicios.
- **Ignorar sesgos**: Las métricas entrenadas (p. ej., BLEURT) pueden estar sesgadas hacia ciertos dominios; hay que reconocer sus limitaciones.

## Glosario

| Término | Definición |
|--------|-----------|
| *Metric* | Función que cuantifica la calidad de un texto generado. |
| *n-gram* | Secuencia de n palabras consecutivas en un texto. |
| *Embedding* | Vector numérico que representa el significado contextual de una palabra o frase. |
| *BERT* | Modelo de lenguaje contextual utilizado como base para BERTScore y BLEURT. |
| *MQM* | Marco de evaluación de traducción con tipologías de errores y modelos de puntuación. |
| *Adequacy* | Dimensión de MQM relacionada con cuánta información del texto original está presente en la traducción. |
| *Fluency* | Dimensión de MQM que mide corrección gramatical y naturalidad del texto. |
| *Consistency* | Dimensión de MQM que evalúa la coherencia interna y terminológica. |

## Consejos para el instructor

- Alternar teoría y práctica: mostrar primero la definición de cada métrica y luego ejecutar los notebooks para calcularla.  
- Usar la aplicación Gradio para que los estudiantes experimenten con la rúbrica MQM y comparen sus anotaciones.  
- Promover discusiones sobre cuándo las métricas discrepan y por qué.

