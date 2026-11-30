# 📊 Northwind Sales & Product Analytics — Power BI

<p align="center">
  <a href="#español">🇪🇸 Español</a> •
  <a href="#english">🇬🇧 English</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI" />
  <img src="https://img.shields.io/badge/DAX-Data_Modeling-0078D4?style=for-the-badge" alt="DAX" />
  <img src="https://img.shields.io/badge/Business_Intelligence-KPI_Dashboards-2E7D32?style=for-the-badge" alt="Business Intelligence" />
  <img src="https://img.shields.io/badge/Data_Source-Northwind_DB-4A5568?style=for-the-badge" alt="Northwind" />
</p>

---

<a id="español"></a>
## 🇪🇸 Español

### Resumen del Proyecto
Solución de **Inteligencia de Negocios (BI)** desarrollada en **Microsoft Power BI Desktop** sobre la base de datos relacional **Northwind**. El proyecto transforma datos operacionales en dashboards interactivos orientados a la toma de decisiones comerciales, aplicando modelado de datos, medidas **DAX** personalizadas, seguimiento de metas (KPIs) y navegación dinámica con *drill-through*.

🔗 **[Explorar Dashboard Interactivo en Power BI Service](https://app.powerbi.com/links/zzHxxGY6t7?ctid=38a1e0a1-b6b1-42e9-b3a9-597626670b17&pbi_source=linkShare&bookmarkGuid=8de2a9d0-fae7-4ca3-9979-92a8c99dc0f2)**

### Módulos y Paneles Analíticos

#### 1. Panel de Productos y Categorías
- **Segmentación dinámica:** filtrado interactivo por categorías de producto (Bebidas, Condimentos, Verduras, entre otras).
- **Medidas DAX personalizadas:** tarjetas KPI que calculan el total de productos del catálogo independientemente del filtro activo, en paralelo con el conteo filtrado dinámicamente.
- **Control contra metas:** comparación de resultados reales frente a objetivos fijos (ej. meta de 70 unidades).
- **Análisis visual:** gráfico de rectángulos (*Treemap*) para evaluar promedios por categoría y país de origen del cliente.

#### 2. Panel Interactivo de Ventas
- **Análisis geográfico:** segmentación por países de clientes (Austria, Francia, México, España, entre otros).
- **Evolución temporal con Drill-Through:** gráfico de columnas apiladas con exploración jerárquica por año y mes.
- **Seguimiento de KPI corporativo:** avance acumulado frente a la meta de **415.000** en ventas.
- **Desempeño comercial:** tabla detallada por vendedor con ingresos generados y porcentaje de contribución sobre el total.

### Estructura del Repositorio
```text
northwind-powerbi-analytics/
├── Eva3 Marcos Martinez.pbix   # Archivo fuente de Power BI Desktop (modelo, medidas DAX y visuales)
├── Northwind.accdb             # Base de datos relacional de origen
└── README.md                   # Documentación del proyecto
```

### Cómo Abrir el Proyecto Localmente
1. Instala [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/).
2. Clona este repositorio:
   ```bash
   git clone https://github.com/MarcosMartinezB/northwind-powerbi-analytics.git
   ```
3. Abre `Eva3 Marcos Martinez.pbix` en Power BI Desktop.
4. *(Opcional)* Si deseas refrescar la fuente local, actualiza la ruta hacia `Northwind.accdb` en **Transformar datos → Configuración de origen de datos**.

### Competencias Técnicas Aplicadas
- **Business Intelligence:** Power BI Desktop & Power BI Service.
- **Modelado de Datos:** esquemas relacionales, limpieza y preparación de tablas.
- **DAX:** medidas personalizadas, funciones de agregación y manejo de contexto de filtro.
- **Visualización de Datos:** diseño de KPIs, filtros cruzados y *drill-through* temporal.

---

<a id="english"></a>
## 🇬🇧 English

### Project Overview
**Business Intelligence (BI)** solution built in **Microsoft Power BI Desktop** using the **Northwind** relational database. This project transforms raw transactional data into interactive executive dashboards supporting commercial decision-making through relational data modeling, custom **DAX** measures, KPI target tracking, and temporal drill-through analysis.

🔗 **[Explore the Live Interactive Dashboard in Power BI Service](https://app.powerbi.com/links/zzHxxGY6t7?ctid=38a1e0a1-b6b1-42e9-b3a9-597626670b17&pbi_source=linkShare&bookmarkGuid=8de2a9d0-fae7-4ca3-9979-92a8c99dc0f2)**

### Dashboards & Analytical Modules

#### 1. Products & Categories Dashboard
- **Dynamic Slicing:** interactive filtering across product categories (Beverages, Condiments, Produce, etc.).
- **Custom DAX Measures:** KPI cards computing total catalog size independent of active filters alongside dynamically filtered counts.
- **Target Benchmarking:** comparison of actual metrics against fixed targets (e.g., 70-unit benchmark).
- **Visual Breakdown:** Treemap visualization comparing averages by category and customer country.

#### 2. Interactive Sales Dashboard
- **Geographic Segmentation:** filtering by customer country (Austria, France, Mexico, Spain, etc.).
- **Time-Series Drill-Through:** stacked column chart with drill-through exploration by year and month.
- **Corporate KPI Tracking:** real-time progress toward the **415,000** sales target.
- **Sales Rep Performance:** detailed table displaying revenue per representative and percentage contribution to total sales.

### Repository Structure
```text
northwind-powerbi-analytics/
├── Eva3 Marcos Martinez.pbix   # Power BI Desktop source file (data model, DAX measures & visuals)
├── Northwind.accdb             # Source relational database
└── README.md                   # Project documentation
```

### How to Run Locally
1. Install [Microsoft Power BI Desktop](https://powerbi.microsoft.com/desktop/).
2. Clone this repository:
   ```bash
   git clone https://github.com/MarcosMartinezB/northwind-powerbi-analytics.git
   ```
3. Open `Eva3 Marcos Martinez.pbix` in Power BI Desktop.
4. *(Optional)* To refresh data locally, point the data source path to `Northwind.accdb` under **Transform data → Data source settings**.

### Technical Skills Demonstrated
- **Business Intelligence:** Power BI Desktop & Power BI Service.
- **Data Modeling:** relational schema organization, data cleaning, and transformation.
- **DAX Expressions:** custom measures, aggregations, and filter context control.
- **Data Visualization:** KPI tracking, cross-filtering, and time-based drill-through.

---

### Autor / Author
**Marcos Sebastián Martínez Bravo** — Analista Programador | Data Analytics & Backend Development  
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/marcos-martinez-098955271/)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/MarcosMartinezB)
