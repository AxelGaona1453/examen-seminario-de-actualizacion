# Examen Tema 1 - Guía de Ejecución

Este repositorio contiene la resolución del examen del Tema 1, incluyendo las respuestas a las preguntas teóricas, el servidor backend de regresión lineal corregido, la interfaz de usuario con gráfico de pérdida, el diagrama de ejecución síncrona/asíncrona y la aplicación de clima.

## Estructura del Proyecto

- `Gaona-Axel.txt`: Contiene las respuestas detalladas a las preguntas teóricas al examen (Preguntas 1 a 4).
- `diagrama.jpg`: Diagrama conceptual de alta calidad que ilustra la diferencia entre funciones síncronas y asíncronas (requerido por la Pregunta 4).
- `sistema.js`: Servidor de backend construido en Node.js que entrena una red neuronal con TensorFlow.js para aprender la fórmula $y = 2x - 9$. Corre en el puerto `8080` (corregido y adaptado).
- `index.html`: Interfaz web premium que se conecta al backend, permite iniciar el entrenamiento, visualiza en tiempo real la pérdida (loss) utilizando Chart.js y calcula predicciones de $Y$ a partir de un valor de $X$.
- `clima.html`: Aplicación web interactiva que consulta el clima de cualquier ciudad en tiempo real utilizando la API gratuita de Open-Meteo (sin necesidad de API keys).

---

## Instrucciones de Ejecución

### 1. Servidor Backend de Regresión Lineal (`sistema.js`)

El servidor requiere tener Node.js instalado y el módulo `@tensorflow/tfjs-node`.

1. Abre una terminal en la carpeta del proyecto.
2. Si no tienes TensorFlow.js para Node instalado en tu entorno global o local, instálalo ejecutando:
   ```bash
   npm install @tensorflow/tfjs-node
   ```
3. Ejecuta el servidor con el siguiente comando:
   ```bash
   node sistema.js
   ```
4. El servidor iniciará correctamente en el puerto `8080` y mostrará en consola:
   ```text
   Servidor A1 (y = 2x - 9) en http://localhost:8080
   Rutas: POST /train   POST /predict
   ```

### 2. Interfaz del Modelo Lineal (`index.html`)

1. Abre el archivo `index.html` en cualquier navegador web moderno (simplemente haz doble clic sobre el archivo).
2. Haz clic en el botón azul **"Entrenar modelo"**.
3. El frontend enviará una solicitud al backend para iniciar el proceso de entrenamiento. Al terminar, la UI mostrará un mensaje de éxito y renderizará una **gráfica de pérdida interactiva** (gracias a Chart.js) que muestra cómo disminuye el error medio cuadrático a lo largo de las 450 épocas.
4. Ingresa un valor en el campo de texto (ej. `10`) y haz clic en **"Predecir Y"**.
5. Verás el valor calculado por el modelo entrenado y su comparación con el valor teórico de la fórmula $y = 2(10) - 9 = 11$.

### 3. Aplicación del Clima (`clima.html`)

1. Abre el archivo `clima.html` en tu navegador web.
2. Ingresa el nombre de cualquier ciudad (ej. `Madrid`, `Buenos Aires`, `Tokyo`, `New York`) en el buscador y presiona **Enter** o haz clic en el botón **"Buscar"**.
3. La aplicación obtendrá automáticamente las coordenadas de la ciudad y descargará la temperatura actual, sensación térmica y descripción meteorológica desde la API pública de Open-Meteo, mostrándolo en una elegante interfaz con animaciones.

---

## Detalles Teóricos Resumidos

Todas las respuestas a las preguntas teóricas se encuentran redactadas en [Gaona-Axel.txt](file:///c:/Users/axelg/Downloads/Tema-1/Gaona-Axel.txt).
El diagrama conceptual explicativo de funciones Síncronas vs Asíncronas está guardado como [diagrama.jpg](file:///c:/Users/axelg/Downloads/Tema-1/diagrama.jpg) en este mismo directorio.
