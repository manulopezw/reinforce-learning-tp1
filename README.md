# Ejecución local del notebook `lab_1_intro_rl.ipynb`

Este repositorio contiene la guía práctica del Lab 1 de Aprendizaje por Refuerzos. Para ejecutarlo sin depender de Google Colab, fue necesario realizar algunos ajustes en el notebook y preparar un entorno local de Python. A continuación se detallan los cambios y los pasos recomendados.

## Cambios aplicados en la notebook

1. **Ambiente CliffWalking-v1**  
   OpenAI Gym cambió la versión estable de `CliffWalking`, por lo que todas las instancias del entorno se actualizaron de `CliffWalking-v0` a `CliffWalking-v1`. Esta versión mantiene la API actualizada de Gymnasium y evita warnings o errores al lanzar el entorno localmente.

2. **Forzar `IN_COLAB = False`**  
   La notebook original detectaba si se corría en Google Colab para ejecutar `%pip install` y manejar el renderizado. Para evitar condicionales innecesarios en local, se fijó manualmente `IN_COLAB = False`, asegurando que las celdas de instalación/extra no se ejecuten y que el código utilice las dependencias instaladas en tu entorno local.

3. **Resto de celdas sin modificaciones de lógica**  
   Solo se ajustaron los puntos anteriores y los TODO pedidos por la guía (implementaciones de SARSA/Q-learning, etc.). Si abrís el notebook en Colab nuevamente, simplemente revertí los ajustes de entorno si necesitás usar las utilidades específicas de Colab.

## Preparar un entorno virtual

Se recomienda aislar las dependencias usando `venv`. Pasos sugeridos (Linux/macOS):

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install --upgrade pip
pip install -r requirements.txt
```

En Windows, reemplazá la línea de activación por:

```powershell
.venv\Scripts\activate
pip install --upgrade pip
pip install -r requirements.txt
```

El archivo `requirements.txt` incluido contiene todas las dependencias necesarias (Jupyter, Gymnasium, NumPy, Matplotlib, etc.) para ejecutar la notebook en local.

Con estos pasos deberías poder reproducir todo el TP en tu máquina sin depender de Colab.
