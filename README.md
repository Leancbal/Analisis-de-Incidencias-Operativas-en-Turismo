# Análisis de Incidencias Operativas en Turismo

*Dashboard en Power BI para una agencia de turismo receptiva de la Patagonia · Temporada 2025/26*

## Resumen

Proyecto de análisis de datos que transforma la bitácora de incidencias operativas de una agencia receptiva en información útil para los equipos de **Operaciones y Reservas**: qué incidencias son más frecuentes, qué servicios y proveedores las concentran, en qué períodos ocurren y qué impacto tienen. Es un análisis descriptivo y exploratorio, guiado por la metodología CRISP-DM.

*\[Dashboard final\](`Archivos/Da``shboard_final``.``j``p``g``)`*

## Preguntas de negocio

1. ¿Qué tipos de incidencias son más frecuentes?
2. ¿Qué servicios o proveedores concentran mayor cantidad de incidencias?
3. ¿En qué períodos se registran más incidencias?
4. ¿Qué impacto tienen estas situaciones?

## Datos

|  |  |
| --- | --- |
| **Origen** | Bitácora de registros operativos de la agencia |
| **Período** | 02/10/2025 – 29/05/2026 |
| **Registros** | 287 (270 incidentes únicos) |
| **Formato** | CSV |
| **Tratamiento** | Transformación y anonimización (los proveedores figuran como códigos, por ejemplo P-010) |

El uso de los datos fue autorizado por la empresa para fines académicos.

Cada fila es una línea de la bitácora. Hay 15 incidentes que involucran a más de un servicio o proveedor y por eso tienen más de una línea. Todos los números del dashboard cuentan registros, por lo que son coherentes entre sí.

## Procesamiento de los datos

La limpieza se hizo en Power Query, en la consulta base `incidencias_turisticas`. Esa consulta no se carga al modelo: es el punto de partida del que salen todas las tablas.

1. Importación del CSV y promoción de la primera fila como encabezados.
2. Separación de "Marca de tiempo" en fecha y hora; se conserva solo la fecha.
3. Asignación de tipos de datos y renombrado de las columnas a snake\_case.
4. Reemplazo de valores vacíos (y del valor ambiguo "SI/NO" en `pax_cambio_cxl`) por `sin_informacion` en agencia, proveedor, servicio, referencia TourPlan y `pax_cambio_cxl`.
5. Eliminación de las filas sin fecha.
6. Recorte de espacios en las columnas de texto, para que "Agencia A" y "Agencia A " no cuenten como valores distintos.

*\[Pasos aplicados de `incidencias_turisticas`\](`Archivos/PowerQuery/Transform_tabla.``p``n``g`)*

## Del CSV plano al modelo en estrella

El CSV es una tabla plana de 287 filas en la que cada fila repite el texto de agencia, proveedor, servicio, tipo e impacto. Para filtrar y contar de forma coherente, se separó en una tabla de hechos y seis dimensiones.

*\[Dependencias de las consultas (todas las tablas parten de `incidencias_turisticas`, que tiene la carga deshabilitada)\](`Archivos/PowerQuery/Dependencias.png`)*

1. **Dimensiones por referencia.** Cada dimensión (agencia, proveedor, servicio, tipo de incidente e impacto) es una consulta que parte de la base. Se conserva solo su columna de texto, se quitan los duplicados y se agrega una columna de índice desde 1 que funciona como pk (`id_agencia`, `id_proveedor`, `id_servicio`, `id_tipo_incidente`, `id_impacto`).
2. **Tabla de hechos.** También parte de la base. Para cada dimensión se usa Combinar consultas (unión por el texto, izquierda externa), se expande solo el ID y se elimina la columna de texto. La tabla queda con los datos propios de cada incidencia y las cinco claves.
3. **Calendario.** `dim_calendario` sale de las fechas de la base sin duplicados, con año, mes, día, nombre del mes e inicio de mes. Inicio de mes ordena los meses para el grafico de líneas que mide las incidencias en el tiempo.
4. **Relaciones.** Cada dimensión se conecta con la tabla de hechos por su clave pero calendario lo hace con `fecha`. Son relaciones de uno a muchos con filtro en una sola dirección.
5. **Medidas.** Se agrupan las medidas DAX en una tabla `_Medidas`.

Decisión de diseño: las claves son índices propios de cada dimensión, no el ID de la incidencia. `id_incidencia` identifica una fila de la tabla de hechos, no a una agencia ni a un proveedor.

Verificación: ninguna fila de hechos quedó sin clave y cada dimensión tiene valores únicos.

| Tabla | Filas | Clave |
| --- | --- | --- |
| `hechos_incidencias` | 287 | Las cinco claves de dimensiones y `fecha` |
| `dim_agencia` | 36 | `id_agencia` |
| `dim_proveedor` | 55 | `id_proveedor` |
| `dim_servicio` | 67 | `id_servicio` |
| `dim_tipo_incidente` | 4 | `id_tipo_incidente` |
| `dim_impacto` | 3 | `id_impacto` |
| `dim_calendario` | 126 | `fecha` |

*\[Transformación de una dimensión (`dim_tipo_incidente`)\](`Archivos/PowerQuery/Transform_dim.png`)*

*\[Transformación de la tabla de hechos\](`Archivos/PowerQuery/Transform_hechos.png`)*

*\[Transformación de calendario\](`Archivos/PowerQuery/Transform_calendar.png`)*

## Modelo de datos

Modelo en estrella: una tabla de hechos (`hechos_incidencias`) conectada a seis dimensiones mediante relaciones de uno a muchos con filtro en una sola dirección.

- **Dimensiones:** `dim_agencia`, `dim_proveedor`, `dim_servicio`, `dim_tipo_incidente`, `dim_impacto` y `dim_calendario`.
- **Claves:** cada dimensión tiene un ID único (`id_agencia`, `id_proveedor`, etc.), excepto calendario que se relaciona por `fecha`.
- **Medidas:** agrupadas en la tabla `_Medidas`.

*\[Vista de modelo con las relaciones\](`Archivos/PowerQuery/Modelado_de_datos.png`)*

## Medidas DAX

| Medida | Qué hace |
| --- | --- |
| `total_incidencias` | Cuenta las filas de la tabla de hechos. |
| `incidencia_mas_frecuente` | Devuelve el tipo de incidencia con más registros según los filtros activos. |
| `proveedor_top` | Devuelve el proveedor con más incidencias, sin contar "sin\_informacion". |
| `inciden_alto_impac` | Cuenta los registros de impacto Alto. Usa `KEEPFILTERS` para respetar el filtro del segmentador de impacto. |
| `porcen_altoimpac` | Porcentaje de alto impacto sobre el total. Con filtros Medio o Bajo muestra 0,0 %. |
| `servicios` | Total de incidencias por servicio excluyendo "sin\_informacion"; alimenta el gráfico de servicios. |

## Hallazgos principales

- **Tipos:** la cancelación es el tipo más frecuente (146 registros, 50,9 %), seguida por modificación (75), informativo (47) y queja (19). Cancelaciones y modificaciones suman el 77 % del total.\
*\[Tipos de incidencias\](`Archivos/Graficos/``T``i``p``os``.``p``n``g`)*
- **Servicios y proveedores:** los tres servicios con más registros son trekkings; "Trek Laguna de Los Tres SIB" lidera con 48. El proveedor con más incidencias es P-010 (45), pero entre las de alto impacto (43), el que más aparece es P-001 (6 casos contra 4 de P-010).\
*\[Servicios y proveedores\](`Archivos/Graficos/``Servis_y_Proveed``.``png`)*\
*\[Top proveedor con alto impacto\](`Archivos/Graficos/*`*`P``r``o``veedo``r_a``l``t``o``_``i``m``pacto``.png`)*
- **Períodos:** los picos son enero (64) y marzo (63). Enero, febrero y marzo concentran el 61 % de los registros.\
*\[Periodos\](`Archivos/Graficos/``P``e``riodo``s.p``ng`)*
- **Impacto:** Bajo 125 (43,6 %), Medio 119 (41,5 %) y Alto 43 (15,0 %).\
*\[Impacto\](`Archivos/Graficos/``I``m``pac``to.p``ng`)*

## Decisiones y limitaciones

- 83 registros (28,9 %) no tienen proveedor y 65 (22,6 %) no tienen servicio informado. Se excluyen de los rankings, pero sí cuentan en los totales.
- El calendario contiene solo los días con incidencias, por lo que no se analiza el detalle diario.
- La baja de abril (17) y mayo (1) podría deberse al fin de temporada o a menor registro; con estos datos no se puede confirmar.
- Es un análisis descriptivo: los resultados no establecen causas. Los registros miden frecuencia, no la calidad de un proveedor.

## Cómo usar este proyecto

1. Descargá el archivo `.pbix` de la carpeta `PBI/` y abrilo con Power BI Desktop.
2. Usá los filtros del panel izquierdo (fecha, tipo, impacto, proveedor y servicio) para explorar.
3. Opcional: importá el tema desde **Vista → Temas → Examinar temas** (carpeta `Tema/``Tema - JSON`).

## Estructura del repositorio

```
├── PBI/                       # archivo .pbix del dashboard
├── Tema/                      # tema JSON y fondo del dashboard
├── Archivos/
│   ├── (CSV de la bitácora)
│   ├── Dashboard_final.jpg    # captura del dashboard final
│   ├── Graficos/              # capturas de los gráficos que respaldan los hallazgos
│   │   ├── Tipos.png
│   │   ├── Servis_y_Proveed.png
│   │   ├── Proveedor_alto_impacto.png
│   │   ├── Periodos.png
│   │   └── Impacto.png
│   └── PowerQuery/            # capturas del modelo y de las transformaciones
│       ├── Dependencias.png
│       ├── Modelado_de_datos.png
│       ├── Transform_tabla.png
│       ├── Transform_dim.png
│       ├── Transform_hechos.png
│       └── Transform_calendar.png
└── README.md
```

## Herramientas

Power BI Desktop (Power Query, modelado de datos y DAX).

## Apoyo de IA

Usé un asistente de IA (Claude) como apoyo para revisar el modelado, corregir y documentar medidas DAX y preparar la presentación. Las preguntas de negocio, las decisiones sobre los datos y la interpretación de los resultados son propias.

## Autor

Leandro Elias Cabral - *\[<https://www.linkedin.com/in/leancbal/>\]*
