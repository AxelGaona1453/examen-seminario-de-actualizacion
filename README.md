# Examen Tema 1 - Guía de Ejecución

**Alumno:** Axel Gaona  
**Proyecto:** Resolución de Examen - Seminario de Actualización (Tema 1)

Este repositorio contiene la resolución del examen del Tema 1, incluyendo las respuestas a las preguntas teóricas, el servidor backend de regresión lineal corregido, la interfaz de usuario con gráfico de pérdida, el diagrama de ejecución síncrona/asíncrona y la aplicación de clima.

---

## 📁 Estructura del Proyecto

* 📝 **`Gaona-Axel.txt`**: Contiene las respuestas detalladas y fundadas a las preguntas teóricas del examen (Preguntas 1 a 4).
* 📊 **`diagrama.jpg`**: Diagrama conceptual explicativo que ilustra el flujo y las diferencias entre funciones síncronas y asíncronas (requerido en la Pregunta 4).
* ⚡ **`sistema.js`**: Backend en Node.js que implementa una red neuronal de regresión lineal con TensorFlow.js para aprender la fórmula $y = 2x - 9$. Corre en el puerto `8080` (corregido y adaptado).
* 💻 **`index.html`**: Frontend interactivo premium que se conecta al backend, inicia el entrenamiento, dibuja una gráfica de pérdida (loss/MSE) dinámica mediante Chart.js y realiza predicciones.
* 🌦️ **`clima.html`**: Aplicación web del clima moderna y responsiva que consulta la temperatura, sensación térmica y estado meteorológico de cualquier ciudad en tiempo real utilizando la API pública de Open-Meteo.
* 📦 **`Tema-1.zip`**: Archivo comprimido listo para la entrega que incluye únicamente los archivos de código fuente, imágenes y documentación requeridos (excluyendo `node_modules`).

---

## 🚀 Instrucciones de Ejecución

### 1. Iniciar el Servidor Backend (`sistema.js`)

El servidor backend utiliza Node.js y requiere la biblioteca TensorFlow.js.

1. Abre una terminal (CMD o PowerShell) en la carpeta del proyecto:
   ```bash
   cd (en donde se haya descomprimido el archivo, en mi caso es) c:\Users\axelg\Downloads\Tema-1
   ```
2. Instala la versión de TensorFlow.js pura para evitar errores de compilación binaria en versiones recientes de Node (como Node 24):
   ```bash
   npm install @tensorflow/tfjs
   ```
   *(Alternativamente, si tu entorno cuenta con las herramientas de compilación de Visual Studio C++, puedes usar `npm install @tensorflow/tfjs-node`).*
3. Ejecuta el servidor backend:
   ```bash
   node sistema.js
   ```
4. Verás la confirmación de inicio en consola:
   ```text
   Servidor A1 (y = 2x - 9) en http://localhost:8080
   Rutas: POST /train   POST /predict
   ```

### 2. Probar el Modelo Lineal (`index.html`)

1. Abre el archivo **`index.html`** haciendo doble clic sobre él en tu navegador web.
2. Haz clic en el botón **"Entrenar modelo"**.
3. El frontend enviará una petición al servidor, el cual entrenará durante 450 épocas. Al finalizar, verás el mensaje de éxito y la **gráfica de la pérdida** (error medio cuadrático) descendiendo exponencialmente.
4. Ingresa un valor numérico para $X$ (ej. `10`) y presiona **"Predecir Y"** para ver el resultado de la predicción calculado por la red neuronal y comparado contra el valor teórico.

### 3. Consultar el Clima (`clima.html`)

1. Abre **`clima.html`** en tu navegador.
2. Escribe el nombre de la ciudad que deseas consultar (ej. `Madrid`, `Buenos Aires`, `Tokyo`) y presiona **Enter** o haz clic en **"Buscar"**.
3. La interfaz presentará de forma animada la temperatura actual, la sensación térmica y el estado del clima mediante íconos y textos dinámicos.

---

## 🧠 Respuestas Teóricas y Diagrama

* Las respuestas teóricas a las preguntas del examen (incluyendo la gestión de memoria con `tf.tidy()` y `tf.dispose()`, y la diferencia entre aprendizaje supervisado y no supervisado) están guardadas en **[Gaona-Axel.txt](file:///c:/Users/axelg/Downloads/Tema-1/Gaona-Axel.txt)**.
* El diagrama conceptual que ilustra los flujos síncrono (bloqueante) y asíncrono (no bloqueante con callback/event loop) está guardado en **[diagrama.jpg](file:///c:/Users/axelg/Downloads/Tema-1/diagrama.jpg)**.
