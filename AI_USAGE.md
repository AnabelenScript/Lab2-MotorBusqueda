# Uso de Inteligencia Artificial — Lab 2

## Herramienta utilizada
- **Claude (Anthropic)** — Asistente de codificación con capacidades agénticas

## Generado con asistencia de IA

### Celdas: `tf()`, `idf()`, `tfidf()`
- **Qué dio la IA:** Guía para implementar las fórmulas de clase desde cero.
- **Qué se cambió:** Se implementó `tf` con `dict.get()` en vez de `Counter`, `idf` con un diccionario manual recorriendo sets por documento, y `tfidf` construyendo el diccionario de pesos con un loop explícito. La lógica matemática es la misma (fórmulas de clase) pero el estilo de código es propio.

### Celda: `vectorizar_consulta()`
- **Qué dio la IA:** Orientación para separar los pasos de preprocesar, calcular tf, y multiplicar por el IDF global.
- **Qué se cambió:** Se implementó filtrando explícitamente términos que no están en el IDF del corpus con un `if palabra in IDF`, en vez de depender del `idf_.get(term, 0)`.

### Celdas: `coseno()` y `buscar()`
- **Qué dio la IA:** Explicación de la fórmula de similitud coseno para vectores dispersos.
- **Qué se cambió:** Se implementó usando intersección de claves (`set & set`) para el producto punto, y un loop con `enumerate` para `buscar` en vez de `zip`. El manejo de norma 0 se hace con un early return si no hay claves comunes.

## Realizado por el estudiante

- Reutilización del pipeline `preprocesar` del Lab 1 para mantener consistencia corpus-consulta
- Implementación con diccionarios nativos (`dict.get`) en vez de `Counter`
- Filtrado explícito en `vectorizar_consulta` de términos fuera del vocabulario del corpus
- Uso de intersección de sets para el producto punto en `coseno`

### Análisis
- Verificación del sanity check (términos top de d04 son temáticos)
- Selección de 2 consultas fallidas que ilustran limitaciones distintas: sinonimia y falta de contexto semántico
- Redacción de explicaciones de las causas de falla con referencia al corpus
