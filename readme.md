# Proyecto: Análisis de Medallas Olímpicas [Español / English (down below)]

Este proyecto está desarrollado en Python utilizando Jupyter Notebook. Puedes ejecutar el archivo `analisis_de_medallas.ipynb` de las siguientes formas:

- Usando la extensión de Jupyter para VS Code.
- Desde Jupyter Notebook, que viene integrado en la distribución de Anaconda.


## Descripción breve
Este proyecto realiza un análisis exploratorio de datos (EDA) sobre medallas olímpicas usando Python y pandas en Jupyter Notebook. El análisis incluye:
- Carga y visualización de los datos.
- Limpieza de datos (relleno de valores nulos).
- Conversión de tipos de datos.
- Identificación de los 3 países con más medallas de oro.
- Obtención de un dataframe con países que ganaron más de 10 medallas en total.

#### Objetivos particulares
- Identificar cuáles fueron los 3 países con más medallas de Oro en total
- Obtener un dataframe que contenga sólo los países que ganaron más de 10 medallas en total.


### Requisitos previos
- Tener instalado Python 3.7 o superior.
- Instalar pandas (ver sección de instalación).
- Conocimientos básicos de Jupyter Notebook (cómo abrir y ejecutar celdas).

### Ejemplo de estructura de los datos
El archivo *medallas.csv* tiene una estructura como se muestra a continuación:

| Oro | Plata | Bronce | Total | País   |
|-----|-------|--------|-------|--------|
|  5  |   3   |   2    |  10   | País A |
|  8  |   4   |   6    |  18   | País B |
|  0  |   1   |   0    |   1   | País C |

### Cómo abrir el notebook
1. Abre VS Code y asegúrate de tener instalada la extensión de Jupyter.
2. Haz doble clic en `analisis_de_medallas.ipynb` y ejecuta las celdas una por una.
3. Alternativamente, abre Anaconda Navigator, selecciona Jupyter Notebook y navega hasta el archivo para abrirlo en el navegador.

### Solución de problemas comunes
- Si pandas no está instalado, sigue las instrucciones de la sección de instalación.
- Si tienes errores al abrir el notebook, verifica que el archivo *medallas.csv* esté en la misma carpeta que el notebook.
- Si ves errores de importación, asegúrate de que el entorno virtual esté activado.

### Recursos adicionales
- [Documentación de pandas](https://pandas.pydata.org/docs/)
- [Guía oficial de Jupyter Notebook](https://jupyter-notebook.readthedocs.io/en/stable/)
- [Tutorial de Jupyter en VS Code](https://code.visualstudio.com/docs/datascience/jupyter-notebooks)

## Instalación del proyecto

### Opción 1: Usar Anaconda (recomendado)
Se recomienda utilizar el ambiente virtual "base" de Anaconda para facilitar la gestión de dependencias y el entorno de trabajo.

1. Descarga e instala Anaconda desde el sitio oficial:
	- [Descargar Anaconda](https://www.anaconda.com/products/distribution)
	- [Guía de instalación de Anaconda](https://docs.anaconda.com/free/anaconda/install/)
2. Abre Anaconda Prompt y activa el ambiente base:
	```sh
	conda activate base
	```
3. Instala pandas si no está instalado:
	```sh
	conda install pandas
	```

### Opción 2: Usar entorno virtual con venv y pip
Si prefieres no usar Anaconda, puedes crear un entorno virtual con venv y luego instalar pandas usando pip.

1. Abre una terminal y navega a la carpeta del proyecto.
2. Crea el entorno virtual:
	```sh
	python -m venv venv
	```
3. Activa el entorno virtual:
	- En Windows:
	  ```sh
	  .\venv\Scripts\activate
	  ```
	- En macOS/Linux:
	  ```sh
	  source venv/bin/activate
	  ```
4. Instala pandas:
	```sh
	pip install pandas
	```
5. Para salir del entorno virtual:
	```sh
	deactivate
	```

---

**Nota sobre los bloques de código:**
El prefijo ```sh``` que aparece en los bloques de código indica que los comandos están escritos para ser ejecutados en una terminal o consola ("sh" es la abreviatura de "shell"). Esto ayuda a resaltar que las instrucciones corresponden a comandos de sistema y no a código Python.

---

# Olympic Medals Analysis Project

This project is developed in Python using Jupyter Notebook. You can run the `analisis_de_medallas.ipynb` file in the following ways:

- Using the Jupyter extension for VS Code.
- From Jupyter Notebook, which is included in the Anaconda distribution.

## Brief Description
This project performs an exploratory data analysis (EDA) of Olympic medals using Python and pandas in Jupyter Notebook. The analysis includes:
- Loading and visualizing the data.
- Data cleaning (filling missing values).
- Data type conversion.
- Identifying the top 3 countries with the most gold medals.
- Obtaining a dataframe with countries that won more than 10 medals in total.

#### Specific Objectives
- Identify the top 3 countries with the most gold medals in total.
- Obtain a dataframe containing only the countries that won more than 10 medals in total.

### Prerequisites
- Python 3.7 or higher installed.
- pandas installed (see installation section).
- Basic knowledge of Jupyter Notebook (how to open and run cells).

### Example Data Structure
The *medallas.csv* file should have a structure similar to the following:

| Gold | Silver | Bronze | Total | Country |
|------|--------|--------|-------|---------|
|  5   |   3    |   2    |  10   | Country A |
|  8   |   4    |   6    |  18   | Country B |
|  0   |   1    |   0    |   1   | Country C |

### How to Open the Notebook
1. Open VS Code and make sure you have the Jupyter extension installed.
2. Double-click on `analisis_de_medallas.ipynb` and run the cells one by one.
3. Alternatively, open Anaconda Navigator, select Jupyter Notebook, and navigate to the file to open it in your browser.

### Common Troubleshooting
- If pandas is not installed, follow the instructions in the installation section.
- If you encounter errors opening the notebook, make sure the *medallas.csv* file is in the same folder as the notebook.
- If you see import errors, ensure your virtual environment is activated.

### Additional Resources
- [pandas Documentation](https://pandas.pydata.org/docs/)
- [Official Jupyter Notebook Guide](https://jupyter-notebook.readthedocs.io/en/stable/)
- [Jupyter in VS Code Tutorial](https://code.visualstudio.com/docs/datascience/jupyter-notebooks)

## Project Installation

### Option 1: Using Anaconda (recommended)
It is recommended to use the "base" virtual environment in Anaconda to simplify dependency and environment management.

1. Download and install Anaconda from the official site:
	- [Download Anaconda](https://www.anaconda.com/products/distribution)
	- [Anaconda Installation Guide](https://docs.anaconda.com/free/anaconda/install/)
2. Open Anaconda Prompt and activate the base environment:
	```sh
	conda activate base
	```
3. Install pandas if it is not already installed:
	```sh
	conda install pandas
	```

### Option 2: Using a virtual environment with venv and pip
If you prefer not to use Anaconda, you can create a virtual environment with venv and then install pandas using pip.

1. Open a terminal and navigate to the project folder.
2. Create the virtual environment:
	```sh
	python -m venv venv
	```
3. Activate the virtual environment:
	- On Windows:
	  ```sh
	  .\venv\Scripts\activate
	  ```
	- On macOS/Linux:
	  ```sh
	  source venv/bin/activate
	  ```
4. Install pandas:
	```sh
	pip install pandas
	```
5. To exit the virtual environment:
	```sh
	deactivate
	```

---

**Note about code blocks:**
The ```sh``` prefix in code blocks indicates that the commands are written to be executed in a terminal or console ("sh" stands for "shell"). This highlights that the instructions are system commands and not Python code.
