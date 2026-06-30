# Lab 6 - Fine-tuning de BERT

Este repositorio contiene la solución al Laboratorio 6 de Minería de Datos, donde se aborda el proceso de Fine-Tuning de modelos BERT para distintas tareas: Búsqueda con Sentence-BERT, Análisis de Sentimientos y Extracción de Entidades Nombradas (NER).

## Requisitos previos

Para poder ejecutar este proyecto, necesitas tener instalado Python 3.8 o superior. Además, se requiere disponer de un entorno de ejecución con GPU (se recomienda NVIDIA T4, por ejemplo en Google Colab) para poder correr el entrenamiento en un tiempo razonable.

## Pasos para ejecutar el proyecto de forma local

1.  **Crear un entorno virtual:**
    Abre tu terminal en la carpeta del proyecto y ejecuta:
    ```bash
    python -m venv venv
    ```

2.  **Activar el entorno virtual:**
    - En Windows (PowerShell/CMD):
      ```bash
      .\venv\Scripts\activate
      ```
    - En Linux/Mac:
      ```bash
      source venv/bin/activate
      ```

3.  **Instalar las dependencias:**
    Ejecuta el siguiente comando para instalar las librerías necesarias. (Nota: en Google Colab algunas ya vienen instaladas).
    ```bash
    pip install transformers sentence-transformers datasets seqeval accelerate torch numpy jupyter
    ```

4.  **Ejecutar el Jupyter Notebook:**
    Puedes abrir el entorno clásico de Jupyter ejecutando:
    ```bash
    jupyter notebook Lab6_FineTuning_BERT.ipynb
    ```
    Y desde ahí ejecutar las celdas, o bien abrirlo en tu editor de código de preferencia (como VS Code) teniendo el kernel de `venv` seleccionado.

## Notas importantes
- No modifiques los archivos `corpus_crudo.json` ni `corpus_procesado.json`.
- En caso de problemas de RAM de la tarjeta gráfica (VRAM), asegúrate de ejecutar las celdas de recolección de basura (`liberar_memoria()`) situadas al final de cada sección para vaciar la memoria de PyTorch.
- El notebook actual ya contiene las salidas de la ejecución sobre GPU.
