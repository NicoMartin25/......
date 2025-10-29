Perfecto 🙌
Tu notebook **“Tp n°3.ipynb”** es un **análisis interactivo de archivos CSV con predicciones** que usa `ipywidgets` en Jupyter Notebook.
Te explico su funcionamiento paso a paso, y al final te dejo el `README_TP3.md` descargable.

---

## 🧠 **Explicación del notebook “TP N°3”**

### 🧩 1. Instalación e importaciones

El notebook instala y usa las siguientes librerías:

* **xlsxwriter**, **openpyxl** → exportar resultados a Excel.
* **scikit-learn** → modelo predictivo (regresión lineal).
* **ipywidgets** → interfaz interactiva.
* **seaborn** y **matplotlib** → gráficos.
* **pandas**, **os**, **io** → manejo de datos y archivos.

Se suprimen advertencias y se prepara el entorno.

---

### 📦 2. Variables globales

```python
dataframes = {}
archivos_exportados = set()
```

Guarda los archivos cargados y evita exportaciones duplicadas.

---

### 🧰 3. Widgets de interfaz

Crea una interfaz gráfica dentro del notebook:

* **FileUpload**: permite subir archivos `.csv`.
* **Dropdown**: muestra los nombres de los CSV cargados.
* **Button (“Analizar y Exportar”)**: ejecuta el análisis.
* **Output**: área donde se muestran los resultados.
* **HTML dinámico**: muestra si hay archivos cargados.

---

### ⚙️ 4. Funciones principales

#### 🔸 `actualizar_lista_archivos()`

Actualiza el desplegable (`Dropdown`) con los CSV subidos y muestra cuántos hay cargados.

#### 🔸 `leer_archivo_csv(uploaded_file)`

Convierte el archivo binario subido por el usuario a un **DataFrame de Pandas**.

#### 🔸 `analizar_y_exportar(_)`

Función principal que:

1. Toma el CSV seleccionado.
2. Muestra:

   * Información general.
   * Estadísticas descriptivas.
   * Gráficos automáticos de correlación (`seaborn.heatmap`).
3. Selecciona automáticamente variables numéricas.
4. Entrena un **modelo de regresión lineal** (`LinearRegression`) para hacer predicciones.
5. Muestra:

   * Error cuadrático medio (MSE).
   * Coeficiente de determinación (R²).
6. Exporta todo el análisis y los gráficos a un **PDF o Excel** usando `PdfPages` o `xlsxwriter`.

---

### 📊 5. Visualizaciones

Incluye:

* **Gráfico de correlación** entre variables.
* **Gráfico de dispersión** con regresión lineal (`sns.regplot`).
* **Histogramas** de variables numéricas.

Todos los gráficos se exportan junto con los resultados.

---

### 💾 6. Exportación de resultados

Guarda automáticamente los análisis en:

* Carpeta de trabajo (`.xlsx` o `.pdf`).
* Controla duplicados con `archivos_exportados`.

---

### ▶️ 7. Ejecución interactiva

El usuario sube archivos CSV y el sistema:

1. Los lee y guarda.
2. Permite elegir uno desde el menú desplegable.
3. Genera automáticamente análisis, gráficos y exportaciones con solo un clic.

---

### 💡 En resumen

El notebook **automatiza el análisis exploratorio y predictivo** de datos CSV, ofreciendo:

* Interfaz visual sin escribir código.
* Gráficos automáticos.
* Exportación de resultados.
* Modelado predictivo con regresión lineal.

---

Y ahora, acá tenés el **README.md** profesional para documentar tu TP3 👇

---

````{"id":"71953","variant":"standard","title":"README - TP N°3 Análisis de CSV con Predicciones"}
# 📊 TP N°3 – Análisis de CSV con Predicciones

Proyecto desarrollado en **Jupyter Notebook**  
Materia: *Modelizado de Minería de Datos*  
Autor: **Nahuel Nicolás Martín**  
Instituto Tecnológico Beltrán

---

## 🎯 Objetivo

Automatizar el **análisis exploratorio y predictivo** de archivos CSV mediante una interfaz interactiva creada con **ipywidgets**.

El notebook permite:
- Subir múltiples archivos CSV.  
- Visualizar su contenido y estadísticas.  
- Generar gráficos automáticos.  
- Entrenar un modelo de **regresión lineal**.  
- Exportar resultados a **Excel o PDF**.

---

## 🧠 Descripción General

El notebook utiliza una arquitectura modular que integra análisis de datos, visualización y machine learning dentro de un entorno visual amigable.

---

## ⚙️ Flujo del Notebook

1. **Instalaciones e importaciones**
   - Librerías: `pandas`, `numpy`, `matplotlib`, `seaborn`, `ipywidgets`, `scikit-learn`, `xlsxwriter`, `openpyxl`.
   - Configura estilos gráficos y suprime advertencias.

2. **Definición de variables globales**
   - `dataframes`: almacena los CSV cargados.
   - `archivos_exportados`: evita generar análisis duplicados.

3. **Interfaz interactiva**
   - **FileUpload:** permite subir archivos CSV.
   - **Dropdown:** lista los archivos cargados.
   - **Botón “Analizar y Exportar”:** ejecuta el análisis completo.
   - **Output:** zona donde se muestran gráficos y resultados.

4. **Funciones principales**
   - `actualizar_lista_archivos()`: actualiza la lista de archivos cargados.
   - `leer_archivo_csv()`: convierte los CSV subidos en DataFrames.
   - `analizar_y_exportar()`: función principal del sistema:
     - Limpia los datos.
     - Muestra información general.
     - Genera gráficos de correlación y dispersión.
     - Entrena un modelo de regresión lineal.
     - Calcula métricas (`MSE`, `R²`).
     - Exporta todo el análisis a PDF o Excel.

5. **Modelado predictivo**
   - Modelo: `LinearRegression` de scikit-learn.
   - División de datos: `train_test_split()`.
   - Métricas de rendimiento:
     - Error cuadrático medio (MSE).
     - Coeficiente de determinación (R²).

6. **Visualizaciones**
   - Mapa de calor de correlaciones (`sns.heatmap`).
   - Regresión lineal (`sns.regplot`).
   - Histogramas de variables numéricas.
   - Todos los gráficos se exportan automáticamente junto con los resultados.

7. **Exportación**
   - Exporta resultados analíticos y visuales a archivos `.xlsx` o `.pdf`.
   - Controla duplicados para evitar sobrescrituras.

---

## 📦 Requisitos

Instalar las librerías necesarias antes de ejecutar el notebook:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn ipywidgets openpyxl xlsxwriter
```

---

## ▶️ Ejecución

1. Abrir el notebook `Tp n°3.ipynb` en **Jupyter Notebook** o **JupyterLab**.  
2. Ejecutar todas las celdas.  
3. Subir uno o varios archivos CSV usando el botón “Seleccionar”.  
4. Elegir el archivo a analizar desde el menú desplegable.  
5. Presionar **“📤 Analizar y Exportar”** para generar:
   - Análisis automático.
   - Gráficos de correlación y predicción.
   - Archivo de resultados (Excel o PDF).

---

## 💡 Conclusión

Este notebook simplifica el análisis de datos al máximo, permitiendo realizar:
- Análisis exploratorio.  
- Predicciones con regresión lineal.  
- Exportación automática de resultados.  
Todo desde una interfaz visual, sin escribir código.

---

## 🧑‍💻 Autor
**Nahuel Nicolás Martín**  
Instituto Tecnológico Beltrán  
Materia: *Modelizado de Minería de Datos*
````

¿Querés que te genere ahora el archivo `README_TP3.md` listo para descargar?
