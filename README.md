# Movilidad urbana y productividad económica en ciudades de LATAM

**Pregunta de negocio:** ¿cómo se relaciona la congestión vehicular con la productividad económica de las ciudades latinoamericanas, y en cuál conviene invertir primero en infraestructura de transporte?

## Datos
- **TomTom Traffic Index:** 1,004,464 registros de tráfico en tiempo real de 387 ciudades del mundo.
- **OECD Cities:** PIB per cápita, desempleo, contaminación (PM2.5) y población por ciudad.
- Dataset final (2024): 15 ciudades latinoamericanas de 7 países → `ladb_mobility_economy_2024_clean.csv`.

## Herramientas
Python · pandas · NumPy · seaborn · matplotlib · Jupyter Notebook

## Proceso
1. Exploración de estructura, tipos de datos y valores faltantes.
2. Limpieza: nombres de columnas a *snake_case*, fechas a `datetime`, y formatos numéricos corregidos (separador de miles, coma decimal y símbolo `%`).
3. Filtro del año 2024 y promedio de métricas de tráfico por ciudad.
4. Unión de tráfico y economía (*inner join* por ciudad y año).
5. Visualización (boxplot, histograma, barras comparativas) y matriz de correlación.

## Hallazgos
- **Hecho:** Ciudad de México tiene el mayor retraso promedio por congestión de las 387 ciudades (2,833 minutos), por encima de Tokio, Nueva York y Londres.
- **Hecho:** la congestión casi no se relaciona con el PIB per cápita (correlación 0.28), pero sí con el tamaño de la ciudad (0.88 con la población).
- **Interpretación:** el ingreso no explica el tráfico: hay ciudades ricas con poco tráfico (Montevideo) y ciudades de ingreso medio con mucho (Bogotá, Lima).
- **Hipótesis (por validar):** la congestión depende más del tamaño, la densidad y la oferta de transporte público. Con 15 ciudades, las correlaciones son orientativas.

## Recomendación
**Bogotá es la ciudad prioritaria para invertir en transporte:** tiene el índice de tráfico más alto (37.6), el tercer mayor retraso (1,142 minutos) y un PIB per cápita por debajo de la mediana (11,442 USD), con 10% de desempleo. Lima queda en segundo lugar.

Antes de decidir, conviene validar el PIB de Santiago (2,277 USD, posible error de captura) y comparar el retraso por habitante, ya que el retraso total favorece a las ciudades grandes.

## Archivos
- `movilidad_urbana_economia_latam.ipynb`: notebook con el análisis completo.
- `ladb_mobility_economy_2024_clean.csv`: dataset limpio y unificado.

---
Proyecto del Bootcamp de Análisis de Datos de TripleTen · Autora: Nancy García Ortega
