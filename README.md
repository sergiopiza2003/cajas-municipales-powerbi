# Cajas Municipales del Perú: dashboard financiero en Power BI

Dashboard interactivo para evaluar la solidez de las cajas municipales del
Perú: capital, morosidad, eficiencia, rentabilidad y liquidez.

### [▶ Ver dashboard interactivo](https://app.powerbi.com/view?r=eyJrIjoiNjYwZTQ1ODYtNjE2YS00YTExLTg0ZDMtZGQ3MDQ4NTQzZGQ1IiwidCI6IjJjYzFiNjExLTk4N2YtNDQ4Mi05OGE5LWIwY2NhZTdmNDA2MiIsImMiOjR9)

![Página Panorama del dashboard](docs/panorama.png)

**Datos:** SBS, reporte C-1301, de enero de 2024 a octubre de 2026.

## Qué hice
- Reuní 29 archivos Excel de la SBS y los limpié con Power Query.
- Armé un modelo en estrella con 22 indicadores y 12 cajas.
- Implementé medidas DAX para comparar cada caja con el sistema y con el año
  anterior.
- Diseñé 3 páginas: Panorama, Comparativo y Calidad de cartera.

## Qué muestran los datos (octubre de 2026)
- La morosidad del sistema bajó de 5,77 % a 4,98 % en un año.
- El ROE subió de 15,84 % a 24,46 %.
- Hay grandes diferencias: la morosidad va de 4,10 % en Cusco a 15,14 % en
  Del Santa.

## Cómo integré la IA
No la usé como un chat aparte: conecté Claude Code directamente al modelo de
Power BI mediante **MCP** (Model Context Protocol), y también a los archivos del proyecto. Así:
- **Validó las medidas** por MCP, con consultas DAX sobre el modelo, comparando los
  resultados con los archivos de la SBS.
- **Automatizó cambios repetitivos** del reporte editando los archivos del
  proyecto (PBIP), con control de versiones en Git.
- **Escribió código** de Power Query y DAX según lo que yo necesitaba.

Yo definí el enfoque y las reglas de trabajo, construí el reporte en Power BI,
probé cada paso y tomé las decisiones.

## Más detalle
- [Glosario de los 22 indicadores](docs/GLOSARIO.md)
- Para abrir el proyecto: descargarlo, abrir el archivo `.pbip` con Power BI
  Desktop y cambiar el parámetro `RutaDatos` por la ruta de la carpeta
  `Datos_SBS`, terminada en `\`. Requiere Access Database Engine (64 bits).

*Proyecto académico e independiente, con datos públicos de la SBS. No es un
reporte oficial ni una recomendación financiera.*
