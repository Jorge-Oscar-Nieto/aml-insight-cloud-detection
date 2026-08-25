# 🧠 Pipeline de Auditoría Forense Cloud: ML, SQL & Business Intelligence (AML)

Este proyecto implementa un sistema automatizado de **Detección de Anomalías Contables y Prevención de Lavado de Activos (AML)**. Combina técnicas de **Machine Learning No Supervisado**, procesamiento de datos relacionales en la nube y diseño de dashboards forenses interactivos. El objetivo es identificar riesgos financieros severos que suelen pasar desapercibidos en auditorías tradicionales, tales como la **Ruptura de Ecuación Contable** y el **Fraccionamiento de Fondos (Pitufeo)**.

---

## 🛠️ Arquitectura Tecnológica y Componentes

La solución se divide en tres capas fundamentales integradas en un pipeline continuo de datos:

1. **Backend & Cloud Data (Neon Tech):** Almacenamiento y estructuración relacional en un clúster PostgreSQL en la nube (AWS), optimizando consultas analíticas mediante la creación de `VIEWs` permanentes con control de sensibilidad a mayúsculas (`"nameOrig"`).
2. **Core de Inteligencia Artificial (Python):** Procesamiento multidimensional, codificación de categorías (*One-Hot Encoding*) y entrenamiento de algoritmos avanzados de aislamiento geométrico en Google Colab.
3. **Capa Analítica y Visualización (Power BI):** Consola forense interactiva con lógica de negocio integrada mediante el lenguaje de expresiones DAX.

---

## 🔬 Aplicación de la Inteligencia Artificial: Isolation Forest

El núcleo preventivo de este sistema radica en la utilización del algoritmo de aprendizaje no supervisado **Isolation Forest (Bosque de Aislamiento)**. 

* **El Desafío del Fraude:** El lavado de dinero es un delito encubierto; las operaciones fraudulentas no tienen etiquetas previas uniformes y representan una fracción marginal del volumen transaccional total.
* **La Solución Core IA:** En lugar de intentar modelar patrones de transacciones legítimas, el algoritmo aísla de forma explícita las anomalías midiendo la distancia de separación de los datos en un entorno hiperdimensional (cruzando simultáneamente montos, canales, saldos iniciales y saldos finales).
* **Parámetros de Riesgo:** El modelo fue calibrado con una tasa de contaminación estricta del **2.00%** (`contamination=0.02`), aislando con máxima precisión las **6.000 operaciones más anómalas** de la base de datos, equivalentes a un **Monto en Riesgo IA de $4,14 mil millones**.

---

## 📂 Estructura del Repositorio

* `notebooks/`: Cuaderno de Google Colab (`.ipynb`) con el pipeline completo de ingeniería de datos, consultas mágicas `%%sql` y el modelo predictivo Scikit-Learn.
* `sql_scripts/`: Consultas nativas de creación y optimización de las vistas analíticas contables.
* `powerbi/`: Archivo del reporte interactivo (`.pbix`) parametrizado con esquemas de datos oscuros y simetría forense.

---

## 📊 Consola Analítica y Resultados del Tablero

El frontend del reporte (Power BI) valida milimétricamente las métricas inyectadas desde el backend de Neon mediante la estrategia de carga industrial **Truncate and Append**, dividiendo el análisis de forma simétrica:

### 🔴 Flanco Izquierdo: Integridad Contable y Desviación de Saldos
* **Mapeo del Perjuicio:** Identificación de una pérdida económica global de **$35,10 mil millones** mediante la ecuación forense: `Saldo Inicial - Egreso ≠ Saldo Final`.
* **Componentes:** Incluye el *Buscador de Clientes Bajo Investigación*, la distribución de desvíos según el canal (*Transferencias* y *Extracciones de Efectivo*) y el *Ranking de Clientes con Desviaciones Críticas*.

### 🔵 Flanco Derecho: Alertas de Cumplimiento Normativo (UIF)
* **Control de Pitufeo:** Detección de operaciones de fraccionamiento transaccional estructurado (montos repetitivos al límite de control entre $9.500 y $9.999).
* **Componentes:** Expone de forma rápida e intuitiva un recuento exacto de **157 Casos Detectados**, un **Monto Total Pitufeado de $1,53 millones** y la tabla con el *Top Clientes Bajo Alerta de Pitufeo*.

---

## 🚀 Requisitos y Guía de Ejecución

### 💾 Origen de Datos Obligatorio
Para ejecutar el pipeline completo en el entorno de desarrollo (Google Colab), es indispensable descargar y subir a la sesión el siguiente dataset original:
* **Archivo requerido:** `PS_20174392719_1491204439457_log.csv`
*  **Link de descarga**  https://www.kaggle.com/datasets/ealaxi/paysim1
* **Naturaleza de los Datos:** Son datos financieros sintéticos a gran escala generados mediante simuladores basados en patrones y transacciones reales de un servicio comercial de dinero móvil en África. El dataset es ampliamente reconocido en la comunidad internacional de Ciencias de Datos para el entrenamiento de modelos de prevención del delito financiero.

### 🏁 Pasos para Replicar el Entorno
1. Clona este repositorio en tu máquina local:
   ```bash
   git clone https://github.com
   ```
2. Carga tus variables de entorno seguras (`NEON_DB_URL`) dentro de la sección de *Secrets* (icono de candado) de tu Google Colab.
3. Sube el archivo de transacciones simuladas `PS_20174392719_1491204439457_log.csv` al almacenamiento temporal de la sesión.
4. Ejecuta el cuaderno de Python de forma secuencial; el script procesará la información, entrenará el modelo de IA e inyectará los datos limpios en la base de datos cloud.
5. Abre el archivo de Power BI (`.pbix`) y haz clic en *Actualizar* para sincronizar las métricas con tu propio clúster de Neon PostgreSQL.
