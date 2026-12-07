<div align="center">
  <img src="assets/banco-digital-banner.svg" alt="Banco Digital: datos, análisis y visualización" width="100%">

  <p><strong>De datos bancarios a conocimiento accionable.</strong><br>
  Proyecto educativo de Big Data con Python, MongoDB y visualización.</p>

  <p>
    <img src="https://img.shields.io/badge/Python-3-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python 3">
    <img src="https://img.shields.io/badge/Pandas-analisis-150458?style=flat-square&logo=pandas&logoColor=white" alt="Pandas">
    <img src="https://img.shields.io/badge/NumPy-calculo-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy">
    <img src="https://img.shields.io/badge/PyMongo-driver-4B8BBE?style=flat-square" alt="PyMongo">
    <img src="https://img.shields.io/badge/MongoDB-NoSQL-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB">
    <img src="https://img.shields.io/badge/Seaborn-graficos-4C72B0?style=flat-square" alt="Seaborn">
    <img src="https://img.shields.io/badge/Estado-En%20desarrollo-F2A900?style=flat-square" alt="En desarrollo">
  </p>
</div>

## 🧭 Navegación

[Sobre el proyecto](#-sobre-el-proyecto) · [Flujo de trabajo](#-flujo-de-trabajo) · [Primeros pasos](#-primeros-pasos) · [Estructura](#-estructura-del-proyecto) · [Herramientas](#-herramientas-recomendadas) · [Autor](#-autor)

## 🏦 Sobre el proyecto

Este proyecto propone un recorrido práctico por un flujo de análisis de datos bancarios: generar y limpiar datos de ejemplo, almacenarlos en una base de datos NoSQL y presentar hallazgos mediante visualizaciones. También sirve para practicar el trabajo colaborativo con Git y GitHub.

> **Uso educativo:** utiliza únicamente datos ficticios o debidamente anonimizados. No subas información bancaria, personal ni confidencial al repositorio.

### Objetivos

- Entender conceptos fundamentales de Big Data y bases de datos NoSQL.
- Preparar y analizar datos con Python, Pandas y NumPy.
- Conectar con MongoDB y trabajar con PyMongo.
- Comunicar resultados con Seaborn y Matplotlib.
- Practicar un flujo de trabajo colaborativo con Git y GitHub.

## 🔄 Flujo de trabajo

| Etapa | Actividad |
| --- | --- |
| **01 · Preparar** | Configurar Python, las dependencias y MongoDB. |
| **02 · Transformar** | Generar, limpiar y preparar datos para el análisis. |
| **03 · Almacenar** | Cargar y consultar documentos en MongoDB con PyMongo. |
| **04 · Comunicar** | Explorar los resultados y crear visualizaciones. |

## 🚀 Primeros pasos

### Requisitos

- Python 3 instalado.
- MongoDB en ejecución. La conexión local predeterminada es `mongodb://localhost:27017/`.
- Git. Visual Studio Code es opcional, pero recomendado para trabajar con notebooks.

### Configurar el entorno

En Codespaces o Linux/macOS, abre una terminal en la raíz del proyecto y ejecuta:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

En Windows PowerShell:

```powershell
py -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Para registrar el kernel de Jupyter del proyecto en Codespaces, ejecuta con el entorno `.venv` activo:

```bash
python -m ipykernel install --user --name banco-digital-2026 --display-name "Python (.venv) BancoDigital_2026"
```

En VS Code, selecciona **Python (.venv) BancoDigital_2026** como kernel del notebook. Si reconstruyes el Codespace, vuelve a instalar las dependencias y registra otra vez el kernel con el comando anterior. Si añades una dependencia al proyecto, actualiza también `requirements.txt`.

## 🗂️ Estructura del proyecto

Esta es la **estructura objetivo** para organizar los materiales; las carpetas y notebooks se pueden incorporar a medida que avance el proyecto.

```text
BancoDigital_2026/
├── data/                 # Datos de entrada de ejemplo
├── database/             # Datos preparados para persistencia
├── docs/                 # Gráficos e informes
├── evidence/             # Evidencias del proyecto
├── scripts/              # Notebooks del flujo de análisis
│   └── 1_Create_files.ipynb
├── assets/               # Recursos visuales del README
├── main.ipynb            # Notebook principal (previsto)
├── requirements.txt      # Dependencias de Python
└── README.md             # Guía del proyecto
```

## 🌱 Flujo de trabajo con Git

El flujo de integración es `rama de trabajo → dev → main`. Crea cada rama de trabajo desde la versión más reciente de `dev`, no directamente desde `main`:

```bash
git switch dev
git pull origin dev
git switch -c data_cleaning
```

Cuando termines una tarea, publica tu rama y abre un pull request hacia `dev`:

```bash
git add .
git commit -m "Actualiza la guía del proyecto"
git push origin data_cleaning
```

Tras revisar y fusionar las ramas de trabajo en `dev`, abre un pull request de `dev` hacia `main` para promover los cambios. Si Jenkins tiene configurado el webhook de GitHub y puede recibir conexiones, un push puede iniciar la ejecución casi al instante; con consulta SCM, se iniciará en el siguiente sondeo. Comprueba el resultado en Jenkins: `SUCCESS` confirma que el job terminó correctamente, pero el despliegue solo ocurre si el job tiene pasos explícitos para publicarlo. Este repositorio no incluye actualmente un `Jenkinsfile`.

## 🧰 Herramientas recomendadas

Para editar y revisar este README en Visual Studio Code:

- [Markdown All in One](https://marketplace.visualstudio.com/items?itemName=yzhang.markdown-all-in-one): atajos, edición de listas y tabla de contenidos.
- [markdownlint](https://marketplace.visualstudio.com/items?itemName=DavidAnson.vscode-markdownlint): detecta problemas de formato y ayuda a mantener Markdown consistente.

También puedes abrir la vista previa integrada de Markdown con **Ctrl+Shift+V** (Windows/Linux) o **Cmd+Shift+V** (macOS). No es necesario instalar extensiones para ver el README en GitHub.

## 👨‍🏫 Autor

**Juan Roimer Bautista Huingo**

Proyecto educativo de Big Data, Python y bases de datos NoSQL · 07.12.2026
