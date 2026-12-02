# Dashbord_RTI — Dashboard de Riesgo Tecnológico

Herramienta web de un solo archivo (`index.html`) para el monitoreo de **riesgo tecnológico y resiliencia operacional** a partir de un registro de incidentes de interrupción.

**Demo en línea:** https://primeconsulting-int.github.io/Dashbord_RTI/

## Módulos
Dashboard ejecutivo · Importación y calidad de datos · Tipologías de incidente · Aplicaciones y servicios · Procesos de negocio y tecnológicos · Criticidad y prioridad · Continuidad y resiliencia (RTO / MTPD / RPO) · Indicadores KPI, KRI y KCI · Estadística avanzada · Impacto económico · Simulación de escenarios · Mitigación y controles · AI Risk Analyst · Parametrización · Exportación e informes.

## Uso
1. Abrir `index.html` en el navegador (no requiere servidor ni instalación).
2. Importar el registro de incidentes en CSV o Excel con las columnas: Fecha de Interrupción, Hora de Inicio, Hora de Culminación, Duración, Aplicación Interrumpida, Categoría de Incidente, Proceso de Negocio Afectado, Proceso Tecnológico Afectado, Criticidad, Prioridad.
3. Los datos y la parametrización se guardan localmente en el navegador (IndexedDB); se pueden exportar como respaldo JSON.

Incluye datos de ejemplo ilustrativos (2025). En [`datos-demo/`](datos-demo/) hay un archivo adicional de **500 incidentes ficticios (ene–nov 2026)** en [Excel](datos-demo/Incidentes_RTI_demo_500.xlsx) y [CSV](datos-demo/Incidentes_RTI_demo_500.csv), listo para cargar en *Importación y calidad* (modo *Reemplazar* para ver solo ese periodo).

## Librerías incluidas
Chart.js 4.5.1 (MIT) · Papa Parse 5.5.3 (MIT) · SheetJS (Apache 2.0).

---
© Prime Consulting International
