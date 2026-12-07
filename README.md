# 🏦 Big Data bancario con Python y MongoDB

Proyecto educativo para explorar un flujo de trabajo de análisis de datos bancarios: generación y limpieza de datos, almacenamiento en una base NoSQL y creación de visualizaciones. También permite practicar el uso de Git y GitHub en un entorno de desarrollo colaborativo.

> **Aviso:** los datos y procesos de este proyecto son de carácter educativo. No se deben incluir datos bancarios personales o reales.

## 🎯 Objetivos de aprendizaje

- Comprender conceptos básicos de Big Data y bases de datos NoSQL.
- Crear, limpiar y analizar datos con Python, Pandas y NumPy.
- Conectar Python con MongoDB y manipular documentos.
- Explorar y comunicar resultados con Seaborn y Matplotlib.
- Usar Visual Studio Code, Git y GitHub en un flujo colaborativo.

## 🧰 Requisitos

- Python 3 (se recomienda una versión compatible con las dependencias del proyecto).
- MongoDB local en ejecución, con la dirección predeterminada `mongodb://localhost:27017/`.
- Visual Studio Code (opcional) y las extensiones **Python**, **MongoDB for VS Code** y **GitLens**.

Las dependencias de Python están listadas en [`requirements.txt`](requirements.txt): Pandas, NumPy, PyMongo y Seaborn.

## 🚀 Preparación del entorno

Desde la terminal integrada de Visual Studio Code o Codespaces, ejecuta desde la raíz del proyecto:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

En Windows, activa el entorno con:

```powershell
.venv\Scripts\Activate.ps1
```

Si trabajas en VS Code, selecciona el intérprete de Python ubicado en `.venv` para que los notebooks y scripts utilicen estas dependencias.

## 🗺️ Fases del proyecto

1. **Preparación del entorno:** configurar Python, las dependencias y MongoDB.
2. **Generación y limpieza de datos:** crear datos de ejemplo y preparar los archivos para el análisis.
3. **Almacenamiento en MongoDB:** cargar y consultar los datos mediante PyMongo.
4. **Visualización:** explorar los resultados con Seaborn y Matplotlib.

## 🗂️ Estructura prevista

La siguiente es la organización propuesta para los materiales del proyecto:

```text
BancoDigital_2026/
├── data/
│   ├── bancos.csv
│   └── base.csv
├── database/
│   └── bancos_clean.csv
├── docs/
│   ├── cuentas_por_tipo.png
│   ├── distribucion_saldos.png
│   └── promedio_saldo_sucursal.png
├── scripts/
│   ├── 1_Create_files.ipynb
│   ├── 2_Create_base_files.ipynb
│   ├── 3_Random_data_banco.ipynb
│   ├── 4_ETL_bank.ipynb
│   ├── 5_Integrated_NoSQL.ipynb
│   └── 6_Visualization_report.ipynb
├── main.ipynb
├── README.md
└── requirements.txt
```

## 🌿 Flujo de trabajo con Git

Ejemplo para crear una rama de trabajo y luego integrar sus cambios en `main`:

```bash
git switch -c dev/data_cleaning
git add .
git commit -m "Limpia los datos bancarios"
git switch main
git merge dev/data_cleaning
git push origin main
```

Si todavía no configuraste el repositorio remoto, agrega la URL de tu repositorio y comprueba la configuración:

```bash
git remote add origin <URL_DEL_REPOSITORIO>
git remote -v
```

## 👨‍🏫 Autor

**Juan Roimer Bautista Huingo**

Proyecto educativo sobre Big Data, Python y bases de datos NoSQL.

Fecha: 07.12.2026
