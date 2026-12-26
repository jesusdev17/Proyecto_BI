# EcoBI — Gestión de Residuos Sólidos (Lima Norte)

Sistema de **Business Intelligence (BI)** e **IA predictiva** desarrollado para la gestión, análisis y monitoreo de la recolección de residuos sólidos en Lima Norte. Integra un Data Warehouse en **SQL Server** (esquema copo de nieve), una API REST en **Flask**, un flujo web de 7 capas BI, modelos predictivos con **scikit-learn** y tableros en **Power BI**.

![Dashboard EcoBI](Dashboard/Dashboard.png)

## Arquitectura de 7 Capas

| Capa | Ruta | Descripción |
| :--- | :--- | :--- |
| **1. Fuentes de Datos** | `/capa1` | Carga de archivos `.csv` / `.xlsx` o dataset de demostración. |
| **2. Staging** | `/capa2` | Inspección y listado de archivos temporales cargados en `Uploads/`. |
| **3. Proceso ETL** | `/capa3` | Extracción, transformación y carga hacia el Data Warehouse. |
| **4. Data Warehouse** | `/capa4` | Métricas y estadísticas del modelo copo de nieve (`DW_ResiduosLimaNorte`). |
| **5. IA Predictiva** | `/capa5` | Predicciones de toneladas, tiempo de recolección y saturación. |
| **6. Capa Semántica** | `/capa6` | KPIs, métricas y reglas de negocio estandarizadas. |
| **7. Dashboard Ejecutivo** | `/capa7` | Visualización analítica interactiva con filtros dinámicos. |

## Estructura del Proyecto

```text
Proyecto_BI/
├── Backend/
│   ├── Clase_BD/
│   │   └── conexion_bd.py            # Conexión pyodbc a SQL Server
│   └── Clase_ML/
│       └── modelo_residuos.py        # Regresión Lineal + Random Forest
├── BaseDeDatos/
│   ├── 1-db+tablas.sql               # Creación de DW y esquema copo de nieve
│   ├── 2-poblardimensiones.sql       # Carga inicial de dimensiones
│   ├── 3-1000_registrossimulados.sql # Generación de registros simulados
│   ├── 4-consultas_kpis+reportes.sql # Consultas SQL para KPIs y reportes
│   ├── 5-consulta_exportar_csv.sql   # Consulta para exportación a CSV
│   └── DBCompleto.sql                # Script SQL consolidado
├── Dashboard/
│   ├── Dashboard.png                 # Captura del dashboard en Power BI
│   ├── ProyectoBI.pbix               # Informe de Power BI
│   ├── ProyectoBI.pbit               # Plantilla de Power BI
│   └── ProyectoBI - copia.pbix       # Respaldo del informe
├── DatosGenerados/
│   └── fact_recoleccion.csv          # Dataset exportado (1,000 registros)
├── Frontend/
│   ├── static/
│   │   ├── app.js
│   │   └── style.css
│   └── templates/
│       └── capa1.html ... capa7.html # Vistas HTML de las 7 capas
├── GoogleCollab/
│   └── ejecutarenpowerbi.txt         # Script de predicciones para Google Colab
├── Uploads/
│   └── fact_recoleccion.csv          # Área de staging para archivos cargados
└── app.py                            # Servidor Flask y endpoints REST
```

## Tecnologías Utilizadas

- **Backend:** Python, Flask, Flask-CORS, Werkzeug
- **Base de Datos:** SQL Server (SQLEXPRESS) y `pyodbc` (ODBC Driver 17 for SQL Server)
- **Análisis e IA:** Pandas, NumPy, scikit-learn (`LinearRegression`, `RandomForestRegressor`)
- **Frontend:** HTML5, CSS3, JavaScript
- **Visualización:** Power BI Desktop (`.pbix` / `.pbit`) y Google Colab

## Requisitos Previos

- Python 3.10 o superior
- SQL Server / SQL Server Express
- **ODBC Driver 17 for SQL Server**
- Power BI Desktop *(opcional, para abrir los archivos en `Dashboard/`)*

## Instalación y Uso

1. **Clonar el repositorio**
   ```bash
   git clone https://github.com/JesusStudio/Proyecto_BI.git
   cd Proyecto_BI
   ```

2. **Crear y poblar el Data Warehouse en SQL Server**

   Ejecuta `BaseDeDatos/DBCompleto.sql` o corre los scripts en orden numérico (`1-db+tablas.sql` a `5-consulta_exportar_csv.sql`) en SQL Server Management Studio (SSMS).

3. **Configurar la conexión a la base de datos**

   Verifica los parámetros en `Backend/Clase_BD/conexion_bd.py` según tu instancia local:
   ```python
   DB_CONFIG = {
       'server': 'localhost\\SQLEXPRESS',
       'database': 'DW_ResiduosLimaNorte',
       'driver': '{ODBC Driver 17 for SQL Server}',
       'trusted_connection': 'yes'
   }
   ```

4. **Crear entorno virtual e instalar dependencias**
   ```bash
   python -m venv .venv
   # Windows PowerShell
   .venv\Scripts\Activate.ps1

   pip install flask flask-cors pyodbc pandas numpy scikit-learn werkzeug
   ```

5. **Ejecutar la aplicación**
   ```bash
   python app.py
   ```
   Abre tu navegador en `http://localhost:5000`.

## Endpoints Principales de la API

| Método | Endpoint | Descripción |
| :--- | :--- | :--- |
| `GET` | `/` y `/capa1` .. `/capa7` | Vistas web de las 7 capas del sistema BI |
| `GET` | `/test-db` | Verifica la conexión y versión de SQL Server |
| `GET` | `/db-status` | Estado de conexión y conteo de registros en `Fact_Recoleccion` |
| `POST` | `/upload` | Sube un archivo `.csv` o `.xlsx` a `Uploads/` |
| `POST` | `/load-demo` | Carga los datos de demostración |
| `GET` | `/staging-files` | Lista los archivos disponibles en staging |
| `POST` | `/run-etl` | Ejecuta el proceso ETL hacia el Data Warehouse |
| `GET` | `/dw-stats` | Retorna métricas y conteos del Data Warehouse |
| `GET` | `/run-predictions` | Entrena y ejecuta los 3 modelos predictivos de IA |
| `GET` | `/semantic-layer` | Devuelve los KPIs y reglas de la capa semántica |
| `POST` | `/dashboard-analytics` | Retorna datos filtrados para el dashboard ejecutivo |

## Modelos Predictivos

El módulo `Backend/Clase_ML/modelo_residuos.py` (`MotorPredictivoResiduos`) consulta `Fact_Recoleccion` y sus dimensiones para generar tres pronósticos usando **Regresión Lineal** y **Random Forest**:

- **Toneladas futuras** de residuos recolectados
- **Tiempo promedio de recolección**
- **Porcentaje de saturación** de contenedores

> El archivo `GoogleCollab/ejecutarenpowerbi.txt` contiene un script adicional orientado a pruebas de predicción en Google Colab.

## Repositorio

- [https://github.com/JesusStudio/Proyecto_BI](https://github.com/JesusStudio/Proyecto_BI)
