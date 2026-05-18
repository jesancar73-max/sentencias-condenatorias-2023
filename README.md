# ⚖️ Análisis Operativo de Sentencias Condenatorias — España 2023 (Power BI)

## 📌 Problema de negocio

El sistema judicial español genera grandes volúmenes de datos públicos que rara vez se analizan de forma visual y accesible. ¿Dónde se concentra la actividad judicial? ¿Qué tipos de juzgados dictan más sentencias? ¿Existe estacionalidad en la actividad condenatoria?

Este proyecto responde a esas preguntas a partir de datos oficiales del Estado.

## 🎯 Objetivo

Diseñar un dashboard analítico en Power BI a partir de datos públicos oficiales del Registro Central de Penados, que permita identificar patrones territoriales, operativos y temporales en las sentencias condenatorias dictadas en España durante enero–agosto de 2023.

## 📊 Dataset

- **Fuente:** Portal oficial datos.gob.es — Registro Central de Penados y Rebeldes
- **Período:** Enero–Agosto 2023
- **Variables:** Fecha, Comunidad Autónoma, Tipo de Unidad Funcional, Sentencias Condenatorias, Personas Condenadas
- **Formato original:** Excel (.xlsx) descargado directamente del portal oficial

## 🔧 Proceso técnico

| Fase | Descripción |
|------|-------------|
| Extracción | Descarga directa desde datos.gob.es en formato Excel |
| Carga | Importación en Power BI Desktop sin transformaciones previas |
| Modelado | Tabla de hechos + Tabla Calendario DAX + Tabla de medidas organizada |
| Relaciones | Relación activa 1 a muchos entre Calendario y tabla de hechos |
| Medidas DAX | Total Sentencias, Total Personas, Media por Unidad, Ratio Personas/Sentencia, Variación % Mensual |

## 📋 Páginas del dashboard

| Página | Insight principal |
|--------|------------------|
| Concentración Territorial | Andalucía y Cataluña lideran el volumen nacional. Distribución territorial desigual |
| Concentración por Unidad Funcional | Juzgados de Instrucción y de lo Penal concentran la mayor actividad condenatoria |
| Evolución Temporal | Estabilidad en el primer semestre con picos en marzo y mayo. Desaceleración notable en agosto |
| Relación Sentencias vs Personas | Relación prácticamente lineal: proporcionalidad estructural estable en el sistema judicial |

## 💼 Valor analítico

Este análisis demuestra la capacidad de extraer valor de fuentes de datos abiertas gubernamentales, identificar patrones territoriales y temporales en datasets reales, y comunicar hallazgos complejos de forma clara y visual para audiencias no técnicas.

## 🛠️ Stack tecnológico

`Power BI Desktop` `DAX` `Power Query` `datos.gob.es` `Open Data`

## 📁 Estructura del repositorio

- README.md
- data/ → 2023_Registro_Central_Penados.xlsx
- report/ → Reto2_Sentencias.pbix
- docs/ → Documentacion_Reto2.docx, Presentacion_Reto2.pptx
