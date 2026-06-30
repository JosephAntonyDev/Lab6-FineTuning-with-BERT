# Uso de Inteligencia Artificial

## Herramienta utilizada
- **ChatGPT (OpenAI)** - Asistente de codificación y apoyo en la redacción

## Generado con asistencia de IA

### Pipeline de datos
- Lógica para recorrer el diccionario de `relevancias_lab` y transformarlo en los objetos `InputExample` requeridos por Sentence-BERT.
- Carga alternativa de datasets desde URL (JSONL) para evitar errores de compatibilidad y código para la partición (`select`) de los datos a un subconjunto más pequeño (`train_reducido`).
- Estructura del mapeo para alinear las etiquetas NER con las subpalabras del tokenizador de BETO, garantizando la correcta inserción del `-100` en tokens especiales y subpalabras continuas.

### Documentación
- `AI_USAGE.md` - registro del uso de IA en este laboratorio.

---

## Realizado por el estudiante
- Adaptación de la métrica `calcular_ndcg_promedio` y métodos del Lab 3 para que interactúen correctamente con los nuevos embeddings generados.
- Elección de la consulta de prueba `Tecnología e innovacion` (A.3) y mapeo del corpus chiapaneco.
- Limpieza y verificación de ejecución de celdas para prevenir saturación de VRAM (implementación de `liberar_memoria()`).

### Decisiones de diseño
- Incremento de la cantidad de épocas a 50 en la parte A para garantizar una mejor adaptación de Sentence-BERT a los pocos ejemplos disponibles.
- Uso de una semilla fija (`seed=42`) para garantizar la reproducibilidad de los resultados al hacer el muestreo de los 2000 ejemplos en el clasificador de sentimientos.
- Adaptación de la nomenclatura en variables (ej. `train_reducido`, `modelo_sbert`) para mejorar la legibilidad y comprensión personal del pipeline.

### Análisis
- Interpretación de la matriz de confusión en clasificación: identificación de la clase **neutral** como la de peor desempeño y mayor solapamiento.
- Justificación del uso de F1-macro en escenarios desbalanceados, ya que evalúa de forma justa sin importar la clase dominante.
- Conclusión sobre la dificultad inherente de la etiqueta **MISC** en el conjunto CoNLL-2002 (alcanzando solo 0.61 de F1-score) en contraste con el excelente desempeño en PER (0.94).
- Comprensión de por qué no se debe utilizar *accuracy* a nivel de token, dado que la masiva presencia de etiquetas 'O' infla articialmente el resultado.

### Documentación académica
- Redacción justificada en las preguntas del notebook (A.2: impacto logarítmico del fine-tuning en el nDCG; B.4: por qué la métrica neutral fue la más baja; C.4: la importancia de `seqeval` a nivel de entidad).
