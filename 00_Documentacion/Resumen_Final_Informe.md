# Resumen para corregir `Informe.docx` — Northwind RFM

**Criterio:** describir lo que contiene `Dashboard.pbix` y lo que corroboran `09_Exportacion/csv/` y `Northwind_DW.xlsx`. Los resultados SQL divergentes son referencias históricas, **no** correcciones ya aplicadas. Cifras en USD; corte RFM: **07/05/1998**. Fuente de contraste: `00_Documentacion/Auditoria_Final_Proyecto.md` (§§2–7 y 10). Este documento orienta la edición del Word; no modifica el informe ni el PBIX.

## 1. Arquitectura y cifras verificadas

| Componente | Implementación existente |
|---|---|
| Origen | Base operacional `Northwind` (backup existente, SQL Server); tablas de clientes, productos, pedidos y detalle de pedidos. |
| Staging | `Northwind_Staging`: tablas `STG_Customers`, `STG_Products`, `STG_Orders` y `STG_OrderDetails`; transformación a `TRF_*` y registro de rechazados en `TRF_Rechazados`. |
| ETL utilizado para la reconstrucción documentada | Scripts **T-SQL** de extracción, transformación, carga y validación (`02_Staging/`, `03_Transformacion/`, `04_DataWarehouse/`, `06_Validacion/`), coordinados por `00_Ejecutar_Reconstruccion.sql` mediante `sqlcmd`. Hay proyectos SSIS conservados, pero **no** se verificó su ejecución actual ni deben presentarse como la ruta de carga comprobada. |
| Transformación | Limpieza de identificadores y texto; rechazo de cantidades no positivas, precios negativos, descuentos fuera de 0–1 y fechas inválidas; deduplicación por `(OrderID, ProductID)`; `Monto_Total = ROUND(Precio_Unitario × Cantidad × (1 − Descuento), 4)`. Carga de hechos transaccional e idempotente en T-SQL. |
| DW | Modelo estrella `Northwind_DW`: `Dim_Cliente` (PK `ID_Cliente`), `Dim_Producto` (PK `ID_Producto`), `Dim_Tiempo` (PK `ID_Tiempo`, fecha `AAAAMMDD` en el **DDL versionado**) y `Hechos_Ventas` (PK `ID_Hecho_Venta`, FK hacia las tres dimensiones; grano: línea de pedido, clave natural única `(OrderID, ProductID)`). |
| Salida y análisis | Exportación a cuatro hojas de `09_Exportacion/Northwind_DW.xlsx` y CSV. **Power Query importa el XLSX** en cuatro consultas; el PBIX conserva datos importados y calcula `Cliente_RFM` con DAX. No se conecta directamente al DW SQL en el estado auditado. Modelo PBIX: tres relaciones hechos→dimensiones **M:1**; **no existe** relación 1:1 `Cliente_RFM`–`Dim_Cliente`. `Dim_Cliente[Segmento]` usa `LOOKUPVALUE`. |
| Tecnologías | SQL Server y T-SQL; `sqlcmd`; PowerShell/Python para exportación y comprobación; Excel (XLSX/CSV), Power Query, Power BI y DAX; SSIS como artefacto existente no revalidado. |

| Indicador corroborado entre PBIX y exportaciones | Valor |
|---|---:|
| `Dim_Cliente` | 91 clientes: 89 con compras y 2 sin compras |
| `Dim_Producto` | 77 productos |
| `Dim_Tiempo` | 672 fechas, del **04/07/1996 al 06/05/1998**, calendario continuo |
| `Hechos_Ventas` | 2 155 líneas de pedido |
| Pedidos distintos | 830 |
| Unidades | 51 317 |
| Ventas netas (`SUM(Monto_Total)`) | **USD 1 265 793,0395** |
| Ticket promedio por pedido | USD 1 525,05 |

**Salvedad obligatoria:** son cifras recalculadas sobre datos importados en el PBIX y CSV/XLSX, coherentes con las evidencias SQL históricas. En la instancia SQL auditada, `Northwind_DW` existe pero sus cuatro tablas tienen **0 filas**; `Northwind` y `Northwind_Staging` no están restauradas. El esquema local anterior usa `Dim_Tiempo.ID_Tiempo IDENTITY` y carece de `CK_Dim_Tiempo_ID`, a diferencia del DDL versionado. No afirmar que el DW actual fue reconstruido o que los KPI se reejecutaron allí.

## 2. RFM que realmente implementa el PBIX

**Definiciones:** `R = días entre 07/05/1998 y última compra`; `F = COUNT(DISTINCT OrderID)` por cliente; `M = SUM(Monto_Total)` en USD. Clientes sin compras: segmento propio, sin puntajes. `Score_RFM = Score_R + Score_F + Score_M` para clientes con compras. **Actividad** significa `R ≤ 60`; es distinta del umbral de puntuación R2 (`R ≤ 70`).

| Puntaje | Recencia R | Frecuencia F | Monto M (USD) |
|---:|---|---|---|
| 5 | R ≤ 8 | F ≥ 14 | M ≥ 20 000 |
| 4 | 9–16 | F 11–13 | 11 500 ≤ M < 20 000 |
| 3 | 17–31 | F 8–10 | 5 200 ≤ M < 11 500 |
| 2 | 32–70 | F 6–7 | 3 000 ≤ M < 5 200 |
| 1 | R ≥ 71 | F 1–5 | 0 < M < 3 000 |

**Orden efectivo de `Cliente_RFM[Segmento]` en el PBIX:** `Sin compras` → `VIP` (`SR≥4 ∧ SF≥4 ∧ SM≥4`) → `Frecuente` (`R≤60 ∧ SF≥3`) → `Ocasional` (`R≤60 ∧ SF≤2 ∧ SM≤2`) → `Activo` (resto con `R≤60`) → `En riesgo` (`SF≥3 ∨ SM≥4`) → `Inactivo`. Las condiciones se evalúan en ese orden; por ello `Frecuente` del PBIX **no** equivale a “frecuente no activo” de la regla aprobada en SQL y la documentación.

| Segmento | Clientes **PBIX** | Ventas **PBIX**, USD | Participación ventas | Referencia de regla aprobada/SQL: clientes |
|---|---:|---:|---:|---:|
| VIP | 17 | 598 199,89 | 47,26 % | 17 |
| Frecuente | **25** | **414 746,03** | **32,77 %** | **2** |
| En riesgo | **7** | **115 544,80** | **9,13 %** | **5** |
| Activo | **3** | **32 288,32** | **2,55 %** | **28** |
| Ocasional | 22 | 69 797,28 | 5,51 % | 22 |
| Inactivo | 15 | 35 216,71 | 2,78 % | 15 |
| Sin compras | 2 | — | — | 2 |

Los porcentajes de ventas se calculan sobre los 89 compradores. La regla aprobada clasifica como `Activo` a **25** clientes que el PBIX llama `Frecuente`; además, **2** `Frecuente` aprobados pasan a `En riesgo` en el PBIX. El puntaje `Score_R` del PBIX **sí coincide** con los cortes aprobados (hasta 70); la divergencia de segmentación está en el orden y en las condiciones. El script `07_Etapa3_RFM/segmentacion_rfm/02_propuesta_umbrales.sql` usa R2 hasta 60 y está desalineado en ese puntaje, sin alterar estos conteos de segmentos.

## 3. Los siete KPI: comparación para el Word

**Clave:** “PBIX” = resultado calculable con sus medidas/datos importados, **no** necesariamente la cifra visible de una tarjeta mal configurada. “SQL” = referencia histórica o recálculo de su fórmula sobre los mismos datos, **no** consulta reejecutada en el DW vacío. Metas académicas: no atribuir causalidad a comparaciones históricas.

| KPI | Fórmula, población y periodo | Meta | PBIX / datos exportados | Referencia SQL y límite de interpretación |
|---|---|---|---|---|
| **1. Recencia** | `AVG(R)` de clientes **activos** (`R≤60`), corte 07/05/1998. | < 60 días. | Medida `Recencia Promedio Activa`: **67 activos; 19,64 días**. Tarjeta visible de Resumen usa **otra medida**: 52,56 días para 89 compradores. | **67; 19,64 días**. No presentar 52,56 como el KPI 1; es media de otra población. |
| **2. Clientes recurrentes trimestrales** | `COUNT(clientes con ≥3 pedidos distintos en Q1)`; variación `(Q1 1998 − Q1 1997)/Q1 1997`; trimestres enero–marzo. | +10 %. | **8 → 30 clientes; +275 %** (92 → 182 pedidos totales de esos trimestres). | **8 → 30; +275 %**. La medida se titula “Crecimiento Clientes Frecuentes”, pero esta cohorte trimestral **no** es el segmento RFM `Frecuente`; crecimiento histórico, no atribuible a una campaña. |
| **3. Monto de «Frecuentes»** | `(Monto reciente − Monto previo)/Monto previo`, cohorte según `Cliente_RFM[Segmento]="Frecuente"`; ventanas **11/07/1996–06/05/1997** y **11/07/1997–06/05/1998**, 300 días cada una. | +15 %. | Cohorte PBIX **25**: USD **137 353,475 → 236 086,995; +71,88 %**. | SQL selecciona **6** no VIP con `R>60 ∧ SF≥3` (2 Frecuentes + 4 En riesgo): USD **51 380,02 → 38 656,6275; −24,76 %**. Cohorte estricta de **2** Frecuentes aprobados: USD **3 831,92 → 8 030,75; +109,58 %**. **No concluir cumplimiento:** tres cohortes incompatibles; el informe actual atribuye erróneamente el valor SQL de 6 a 2 clientes. |
| **4. Ticket promedio** | `SUM(Monto_Total)/COUNT(DISTINCT OrderID)`, todo el periodo. | ≥ USD 500 por pedido (meta **reformulada**, no conversión desde S/). | **USD 1 525,05** (monto 1 265 793,0395 / 830 pedidos). | **USD 1 525,05**; coincide. |
| **5. Porcentaje VIP** | `17 VIP / 89 clientes con compras` al 07/05/1998. | ≥ 15 %. | **19,10 %** (17 VIP); la tarjeta “Clientes VIP” de Resumen usa el **porcentaje**, no el conteo. | **19,10 %** (17/89); coincide pese a otras diferencias de segmento. |
| **6. Reducción de riesgo** | Variación `(riesgo 1997 − riesgo 1996)/riesgo 1996`; ventanas comparables **05/07–31/12/1996** y **05/07–31/12/1997** (180 días). Riesgo: última compra hace >60 días al cierre y F≥3 o M≥USD 3 000 en la ventana. | Reducir 20 %. | **7 → 6; −14,29 %**. | **7 → 6; −14,29 %**; no alcanza −20 %. Es riesgo calculado por ventana, **no** el conteo actual de 7/5 segmentos `En riesgo`. |
| **7. Reactivación proxy** | `clientes elegibles con recompra tras 61–120 días / clientes elegibles`; pedidos hasta 06/05/1998 y seguimiento mínimo de 60 días. | Reactivar ≥10 % por campaña (meta original). | **69/89 = 77,53 %**. | **69/89 = 77,53 %**. Es un **proxy retrospectivo**, no tasa causada por campañas: sin exposición, control ni comparación causal; no declarar que se cumplió la meta de campaña. |

## 4. Análisis exploratorio y predictivo

| Resultado EDA calculado con PBIX/CSV | Cifra útil para el informe |
|---|---|
| Ventas anuales | 1996: USD **208 083,97** (desde julio); 1997: USD **617 085,20**; 1998: USD **440 623,87** (hasta 06/05). No comparar años incompletos como si fueran completos. |
| Máximo mensual | Abril de 1998: USD **123 798,68**, frente a abril de 1997: USD **53 032,95**. Julio de 1996 y mayo de 1998 son meses parciales. |
| Concentración | Top 3 clientes: **25,24 %** de ventas; top 5: **33,23 %**; top 10: **45,04 %**. |
| Categorías | Bebidas: **21,16 %**; lácteos: **18,53 %**; juntas: **39,69 %** de ventas. |
| Geografía | Estados Unidos: **19,40 %**; Alemania: **18,19 %**; juntos: **37,59 %**. |
| Pedidos y descuentos | Ticket promedio **USD 1 525,05**, mediana **USD 943,25**, pedido máximo **USD 16 387,50**. **38,89 %** de líneas con descuento; descuento efectivo global **6,55 %**. |
| Segmentos | Si se describe **el dashboard**, usar 25 Frecuentes y 7 En riesgo; la tabla SQL del Word usa 2 y 5 y **no corresponde al PBIX**. Los 17 VIP aportan USD **598 199,89** (**47,26 %**) en ambos. |

**Predictivo:** el `Informe.docx` describe una regresión lineal simple de ventas mensuales (USD) contra índice de mes, ajustada con **21 meses completos, agosto de 1996–abril de 1998**; excluye julio de 1996 y mayo de 1998 por parciales. La auditoría reprodujo **pendiente +USD 3 562,76/mes**, intercepto **USD 22 448,43** si agosto de 1996 es mes 0, y **R² = 0,6854**. Proyecciones: mayo de 1998 **USD 97 266,48**, junio **USD 100 829,25**, julio **USD 104 392,01**. Error **en los mismos 21 meses usados para ajustar**: MAE **USD 11 836,43**, RMSE **USD 14 616,03**, MAPE **21,72 %**; abril de 1998 real **USD 123 798,68** versus ajustado **USD 93 703,72**. No hay validación fuera de muestra, intervalos de confianza, estacionalidad ni script/serie entregados para reproducir el ajuste: **el pronóstico no está implementado en el PBIX**. Estas métricas de error proceden del recálculo de la auditoría, no del informe original.

## 5. Power BI implementado

| Página del PBIX | Visuales | Contenido y filtros identificados |
|---|---:|---|
| `Resumen Ejecutivo` (visible) | **16** | Tarjetas de ventas, clientes, pedidos, ticket, recencia, crecimiento Q1, crecimiento del monto, porcentaje VIP (rotulado “Clientes VIP”), riesgo y reactivación; columnas de clientes con ≥3 pedidos; donut de distribución; navegación de páginas. **Sin slicers ni filtros de página** registrados. |
| `Segmentación RFM` (visible) | **16** | Tarjetas VIP, Frecuentes, En riesgo e Inactivos; barras de ventas, columnas de recencia/frecuencia y dispersión de comportamiento RFM; slicers **país**, **segmento** y **ciudad**; navegación. El slicer de ciudad usa `Dim_Cliente`, los otros `Cliente_RFM`: sin relación 1:1, no afirmar filtrado idéntico entre visuales. |
| `Análisis de clientes` (visible) | **13** | Tarjetas de ventas, clientes, recencia y pedidos por cliente; top 10 por ventas; tabla de clientes; slicers **país**, **empresa cliente** y **segmento**; navegación. |
| `Validación técnica`, `Validación RFM`, `Validación KPI 1-3`, `Validación KPI 4-7` | **2 + 4 + 3 + 4** | Tablas de contraste y botones en algunas páginas; las **cuatro están ocultas en modo lectura** y el navegador de páginas no las muestra. |
| **Total** | **58** | **7 páginas**, **34 medidas DAX**. |

**Advertencia para capturas y descripciones del Word:** las definiciones de algunos visuales están mal agregadas en el archivo actual. Donut y **seis** visuales visibles usan `Sum(Cliente_RFM.ID_Cliente)` en vez de contar clientes; la suma de los 91 IDs da **4 186**, no 91. En Segmentación, tarjetas VIP/Frecuentes/En riesgo/Inactivos sumarían IDs **768/1 266/280/549**, no **17/25/7/15**; el donut también suma IDs. En Análisis, “Recencia promedio” suma **4 678** días y “Pedidos por cliente” suma **830**, en lugar de promedios (52,56 días de compradores y 830/89 = 9,33 pedidos por comprador). Dos gráficos por segmento suman días/pedidos donde un promedio sería más interpretable. No describir estas tarjetas como conteos/promedios correctos ni cambiar sus resultados solo en el texto sin aclarar que el PBIX no fue corregido. El renderizado y la interacción real en Power BI Desktop **no se probaron**.

## 6. Cambios concretos en el Word

| Apartado o afirmación actual | Texto sugerido para reemplazar o añadir |
|---|---|
| Arquitectura: “Power BI se conecta directamente al DW”; relación `Cliente_RFM`–`Dim_Cliente` 1:1 con filtro bidireccional. | “El Data Warehouse se exportó a XLSX/CSV y las cuatro consultas Power Query del archivo Power BI importan el XLSX. El modelo contiene tres relaciones muchos-a-uno de `Hechos_Ventas` con las dimensiones. `Cliente_RFM` es una tabla calculada sin relación física con `Dim_Cliente`; el segmento en la dimensión se obtiene mediante `LOOKUPVALUE`.” |
| Reconstrucción SQL o evidencia presentada como estado actual. | “Las cifras de carga corresponden a las exportaciones y a evidencias históricas de reconstrucción; en la instancia auditada el DW está vacío y no se reejecutó el ETL ni la validación de KPI contra SQL.” |
| “SSIS ejecuta el ETL” como resultado comprobado. | “Se conservaron proyectos SSIS como artefactos; la ruta de reconstrucción documentada usa scripts T-SQL. Los paquetes SSIS no fueron validados en la instancia actual.” |
| Segmentos aprobados (2 Frecuentes, 5 En riesgo, 28 Activos) descritos como visualización actual. | “El PBIX embebido clasifica **25 Frecuentes, 7 En riesgo y 3 Activos**; la referencia SQL aprobada clasifica **2, 5 y 28**, respectivamente. La divergencia de DAX no está corregida y afecta la lectura por segmento.” Conservar las cifras SQL en una tabla **rotulada como referencia**, no como resultado del dashboard. |
| KPI 3: “−24,76 % de 2 clientes Frecuentes”. | “La consulta SQL histórica obtiene **−24,76 %** sobre **6** clientes (2 Frecuentes + 4 En riesgo); el PBIX obtiene **+71,88 %** sobre **25** clientes que etiqueta Frecuentes; la cohorte estricta aprobada de **2** produce **+109,58 %**. El KPI no es conciliable y **no se concluye cumplimiento**.” |
| KPI 1: tarjeta “Recencia promedio” = 19,64 días. | “La medida del KPI 1 calcula **19,64 días** para **67 activos** y figura en una página de validación oculta. La tarjeta visible del Resumen calcula **52,56 días** entre **89 compradores**; no representa exactamente el KPI 1.” |
| KPI 2 como incremento causado por fidelización o equivalente al segmento `Frecuente`. | “Entre Q1 de 1997 y Q1 de 1998, los clientes con tres o más pedidos trimestrales pasaron de **8 a 30 (+275 %)**; es una comparación histórica, no una prueba de efecto de campaña ni el conteo del segmento RFM.” |
| KPI 4 con meta S/ 500 presentada como USD 500 convertido. | “El ticket es **USD 1 525,05 por pedido**. La meta **USD 500** es una **reformulación académica** de la meta en soles, sin tipo de cambio ni conversión aplicada.” |
| KPI 5 “Clientes VIP” interpretado como conteo de la tarjeta principal. | “Existen **17 VIP entre 89 compradores (19,10 %)**. La tarjeta principal titulada ‘Clientes VIP’ muestra la medida porcentual, no el conteo.” |
| KPI 6 presentado como meta alcanzada; KPI 7 como resultado de campaña. | “El riesgo de la ventana bajó de **7 a 6 (−14,29 %)**, por debajo de la meta de reducción del 20 %. La tasa de reactivación **77,53 % (69/89)** es un proxy histórico de recompra, **no** el resultado atribuible a una campaña.” |
| Secciones del dashboard con conteos de visuales previos o páginas de validación accesibles en lectura. | “El PBIX tiene **7 páginas y 58 visuales**: tres visibles de 16/16/13 y cuatro de validación ocultas de 2/4/3/4. Estas últimas no aparecen en el navegador en modo lectura. Algunas tarjetas y el donut agregan incorrectamente IDs; sus cifras no son conteos.” |
| Pronóstico descrito como modelo implementado y validado. | “La regresión lineal mensual se describe en el informe y sus cifras son reproducibles desde los datos exportados, pero **no está implementada como script o visual predictivo del PBIX**; sus estimaciones no cuentan con validación fuera de muestra y deben tratarse como exploratorias.” |

## 7. Limitaciones que deben quedar en las conclusiones

1. El DW local está vacío y conserva un esquema anterior: los resultados de negocio se verifican **en PBIX/CSV/XLSX**, no como consultas SQL ejecutadas actualmente. Los backups de origen/staging son válidos por cabecera, pero falta el backup del DW y no se restauraron bases.
2. El PBIX implementa segmentos distintos de la regla aprobada: **25/7/3** Frecuente/En riesgo/Activo frente a **2/5/28** en SQL. El KPI 3 compara cohortes incompatibles; no afirmar que fue corregido ni escoger silenciosamente un valor favorable.
3. Existen errores de agregación en visuales visibles y diferencias entre título y medida; el texto del Word no debe presentar esos visuales como métricas correctas. Las interacciones y el renderizado no se comprobaron en Power BI Desktop.
4. La actualización de Power Query depende de una **ruta absoluta de un equipo anterior**; el PBIX conserva datos importados, pero no se confirmó que pueda actualizarse en otro equipo. La falta de relación física con `Cliente_RFM` puede dar filtros no equivalentes.
5. Ventas de 1996 y 1998 abarcan años incompletos. Los KPI de variación y reactivación son históricos, sin diseño causal. El pronóstico usa 21 meses, carece de estacionalidad y validación fuera de muestra y no dispone de artefacto reproducible dentro del proyecto.

## 8. Anonimización editorial antes de entregar el Word

| Eliminar o sustituir en cuerpo, encabezados, pies, captions, capturas y metadatos | Sustitución segura |
|---|---|
| Nombres de equipos como `STG_PERU`, `DESKTOP-*` o el equipo personal; nombre de instancia y de servicio ligado al equipo. | “equipo de reconstrucción”, “instancia local de SQL Server” o `<instancia-configurada>`. Si se necesita una instrucción técnica, usar un parámetro, no el nombre de una PC. |
| Usuarios Windows como `STG_PERU\STG`, `DESKTOP-*\HP` y el login personal; perfiles de `C:\Users\...`. | “autenticación de Windows”, `<usuario-local>` y `<ruta-local>`. |
| Rutas absolutas de backups, XLSX, SQLCMD, paquetes SSIS y Power Query; capturas con barra de título, Explorador, SSMS o Power BI mostrando PC/usuario. | Rutas relativas del proyecto (`09_Exportacion/Northwind_DW.xlsx`) **solo para describir el archivo**; aclarar que la consulta PBIX actual aún requiere repuntar su ruta. Recortar u ocultar identificadores en capturas sin cambiar los resultados. |
| Empresa/organización real, marca de empleador o departamento si aparece en capturas, metadatos o firmas personales. | “equipo del proyecto” o “institución” según corresponda. **Conservar `Northwind`** como nombre del caso académico y nombres de empresas cliente (p. ej., QUICK-Stop) cuando sean datos analíticos del dataset, no una empresa real del equipo. |
| Autor y último editor automáticos en propiedades internas de `Informe.docx` que identifican cuentas de otros colaboradores. | Inspeccionar propiedades de Word y limpiar metadatos de edición antes de publicar. **Conservar la autoría académica legítima en el cuerpo** según las reglas de entrega. |

**Nota final para la redacción:** no añadir al informe académico nombres de máquina, cuentas, correos o rutas personales citados en la auditoría. Este resumen no presume que se hayan anonimizado capturas, metadatos ni el propio `Informe.docx`.
