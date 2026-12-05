# Auditoría Final del Proyecto Northwind RFM

**Proyecto:** Northwind RFM — Inteligencia de Negocios  
**Ruta auditada:** `C:\Users\Daniela\Documents\inteligencia`  
**Fecha de auditoría:** 2026-12-05  
**Modo:** solo lectura sobre el proyecto. No se modificó código, base de datos, `Dashboard.pbix`, CSV, XLSX ni otra documentación existente; esta versión solo actualiza este informe con la verificación complementaria de §10.  
**Entregable generado:** `00_Documentacion/Auditoria_Final_Proyecto.md` (este archivo).

## Convenciones

- **[E] Ejecutado:** verificado directamente en esta auditoría sobre el repositorio, la instancia SQL o el PBIX.
- **[D] Documentado:** cifra o afirmación tomada de la documentación del proyecto; no implica que se haya reejecutado.
- **[N] No verificable:** componente ausente, vacío o no inspeccionable con los medios disponibles.

La auditoría distingue en todo momento entre resultados **recalculados** desde los datos embebidos del PBIX y los CSV del repositorio, resultados **documentados** en evidencias históricas, y resultados que **no pudieron ejecutarse** contra el Data Warehouse actual.

## Resumen ejecutivo

1. **Los datos de negocio son reproducibles fuera del DW.** El PBIX contiene datos embebidos y los CSV/XLSX del repositorio coinciden: 91 clientes, 77 productos, 672 fechas, 2 155 líneas, 830 pedidos, 51 317 unidades y USD 1 265 793,0395. No se detectaron huérfanos, duplicados de clave ni descuadres de `Monto_Total` **[E]**.
2. **El Data Warehouse actual no reproduce el estado declarado.** `Northwind_DW` existe en la instancia `Daniela\SQLEXPRESS`, pero sus cuatro tablas tienen **0 filas**; no existen `Northwind` ni `Northwind_Staging`; no hay backup de `Northwind_DW`; y el esquema real de `Dim_Tiempo` conserva `IDENTITY` y no tiene `CK_Dim_Tiempo_ID`. Los backups `northwind2024.bak` y `Northwind_Staging.bak` sí existen en `Downloads`, son compatibles con Express y permiten reconstruir, pero no restaurar el DW exacto **[E]**.
3. **La segmentación RFM del PBIX no implementa la regla aprobada.** El PBIX asigna `Frecuente` a clientes activos con `R <= 60 AND SF >= 3` antes de evaluar `Ocasional`/`Activo`. Resultado: 25 `Frecuente`, 3 `Activo` y 7 `En riesgo`, frente a 2, 28 y 5 de la regla SQL/documentada **[E]**.
4. **El KPI 3 tiene tres resultados incompatibles.** Documentación: `−24,76 %` con una cohorte que dice tener 2 clientes pero que en SQL suma 6; regla estricta de 2 `Frecuente`: `+109,58 %`; PBIX: `+71,88 %` sobre 25 `Frecuente` **[E]**.
5. **El dashboard contiene errores de agregación visibles.** Varias tarjetas y el donut usan `Sum(ID_Cliente)` en lugar de conteo; la página de análisis muestra 4 186 clientes, 4 678 días de recencia y 830 pedidos como si fueran métricas por cliente; la tarjeta “Clientes VIP” muestra el porcentaje, no el conteo **[E]**.
6. **La documentación está desactualizada o contradice el estado real.** La carpeta local es una instantánea sin `.git`, pero el repositorio público sí existe y coincide con `main`; el README declara otra instancia y otro esquema, los conteos de visuales no coinciden, el informe Word ya contiene la Etapa 3 aunque el README la declara pendiente, y el informe afirma una relación 1:1 que no existe en el PBIX **[E]**.
7. **Los identificadores de entorno son un problema de portabilidad, no de identidad del proyecto.** `STG_PERU`, `DESKTOP-*`, `C:\Users\STG`, `localhost` y rutas absolutas aparecen en README, SSIS, PBIX, scripts y evidencias; se pueden parameterizar sin cambiar los resultados. La verificación complementaria de §10 separa **portabilidad** de **implementación** y propone un plan por fases **[E]**.

La auditoría inicial se mantiene; §10 agrega la verificación de correspondencia con GitHub, instancias, backups, viabilidad de reconstrucción, fórmulas exactas, visuales activos, identificadores y plan de corrección.

---

## 1. Inventario del proyecto

### 1.1 Estructura física

La carpeta auditada contenía **85 archivos** antes de generar este informe; con el entregable son **86**. No contiene `.git`: es una instantánea local. El repositorio público `https://github.com/danielaoxeda/northwind-rfm-bi.git` existe, su `main` está en `2eae680` y los 85 archivos coinciden con ese commit tras normalizar fin de línea **[E]**. La carpeta `01_Fuente/` no existe y `08_Backups/` solo contiene un `README.md`.

| Carpeta | Archivos | Tamaño aproximado | Contenido principal |
|---|---:|---:|---|
| `00_Documentacion/` | 6 | 5,22 MB | `Informe.docx`, `kpis_etapa1.md`, `decisiones.md`, `cambios_fase3.md`, `inventario_archivos.md`, este informe |
| `02_Staging/` | 2 | 6,9 KB | Creación del staging y extracción T-SQL |
| `03_Transformacion/` | 1 | 13,6 KB | `ETL_2_2_4_Transformacion.sql` |
| `04_DataWarehouse/` | 3 | 16,7 KB | DDL, carga de dimensiones y carga de hechos |
| `05_SSIS/` | 15 | 493,6 KB | Dos proyectos SSIS (`01_Extraccion_2.2.2`, `02_Carga_2.2.5`) |
| `06_Validacion/` | 6 | 18,5 KB | Scripts y evidencias de reconstrucción |
| `07_Etapa3_RFM/` | 33 | 81,9 KB | Reglas RFM, DAX, SQL de KPI, evidencias y documentación de Power BI |
| `08_Backups/` | 1 | 596 B | Solo `README.md`; **no hay `.bak`** |
| `09_Exportacion/` | 12 | 335,1 KB | CSV, XLSX, scripts de exportación y evidencias |
| `99_Archivo/` | 2 | 1,3 KB | Solo README; no hay artefactos binarios |
| Raíz | 5 | — | `README.md`, `.gitignore`, `.gitattributes`, `Dashboard.pbix`, `00_Ejecutar_Reconstruccion.sql` |

**Hallazgo de inventario [E]:** el inventario documental (`00_Documentacion/inventario_archivos.md`) describe `01_Fuente/northwind2024.bak`, `02_Staging/Northwind_Staging.bak` y `08_Backups/Northwind_DW.bak` como archivos locales del proyecto. En la ruta auditada no existen. Los dos primeros sí aparecen en `C:\Users\Daniela\Downloads\Proyecto BI - ETL Northwind\`; el backup del DW no aparece en ninguna ruta bajo `C:\Users\Daniela`.

### 1.2 `Dashboard.pbix`

| Elemento | Valor verificado |
|---|---|
| Tamaño | 245 895 bytes |
| Páginas | 7 |
| Visuales totales | 58 |
| Medidas DAX | 34 |
| Tablas del modelo | `Cliente_RFM`, `Dim_Cliente`, `Dim_Producto`, `Dim_Tiempo`, `Hechos_Ventas`, `Parametros`, `Medidas` y tres tablas de fechas automáticas |
| `Cliente_RFM` | 91 filas × 14 columnas (tabla calculada) |
| `Dim_Cliente` | 91 filas × 7 columnas |
| `Dim_Producto` | 77 filas × 4 columnas |
| `Dim_Tiempo` | 672 filas × 8 columnas |
| `Hechos_Ventas` | 2 155 filas × 10 columnas |
| `Parametros` | 1 fila (`Clave = "Corte RFM"`, `FechaCorte = 1998-05-07`) |
| Relaciones | 3 relaciones `M:1` desde `Hechos_Ventas` hacia las tres dimensiones |
| Consultas Power Query | 4 consultas a un archivo Excel externo |

**Páginas y visuales [E]:**

| Página | Tipo | Visuales | Visibilidad |
|---|---|---:|---|
| `Resumen Ejecutivo` | Negocio | 16 | Visible |
| `Segmentación RFM` | Negocio | 16 | Visible |
| `Análisis de clientes` | Negocio | 13 | Visible |
| `Validación técnica` | Validación | 2 | `HiddenInViewMode` |
| `Validación RFM` | Validación | 4 | `HiddenInViewMode` |
| `Validación KPI 1-3` | Validación | 3 | `HiddenInViewMode` |
| `Validación KPI 4-7` | Validación | 4 | `HiddenInViewMode` |
| **Total** | | **58** | |

El page navigator de las tres páginas funcionales tiene `showHiddenPages = false`, por lo que las cuatro páginas de validación no son accesibles desde el navegador en modo lectura; solo se ven en edición **[E]**.

### 1.3 Base de datos e instancia

| Elemento | Estado real **[E]** | Estado declarado en README **[D]** |
|---|---|---|
| Instancia | `Daniela\SQLEXPRESS` | Predeterminada `MSSQLSERVER`, servidor `STG_PERU` |
| Equipo / login | `DANIELA` / `DANIELA\Daniela` (sysadmin) | `STG_PERU\STG` |
| Versión | 17.0.1000.7, Express Edition (64 bits) | 17.0.1000.7, Developer Edition |
| Bases existentes | `master`, `model`, `msdb`, `Northwind_DW`, `tempdb` | `Northwind`, `Northwind_Staging`, `Northwind_DW` |
| `Northwind_DW.Dim_Cliente` | 0 filas | 91 filas |
| `Northwind_DW.Dim_Producto` | 0 filas | 77 filas |
| `Northwind_DW.Dim_Tiempo` | 0 filas | 672 filas |
| `Northwind_DW.Hechos_Ventas` | 0 filas | 2 155 filas |
| `SUM(Monto_Total)` | `NULL` (tabla vacía) | 1 265 793,0395 |
| Historial de backups en `msdb` | Vacío | Backup validado en `08_Backups/Northwind_DW.bak` |

`STG_PERU` no existe en esta máquina: fue el nombre del equipo donde se hizo la reconstrucción original. No es un nombre del proyecto ni de la base; las tablas `STG_*` sí son del staging y deben conservar su nombre. La instancia real es Express, suficiente para este dataset; la diferencia con Developer es de entorno, no de implementación.

### 1.4 Entorno y herramientas

- **Git:** la carpeta no contiene `.git`, por lo que `git status` y `git log` fallan localmente. El repositorio público sí existe: `main` = `2eae680`, 45 commits, dos PR fusionados y una rama `feature/consolidacion-dw` en `8f9b01a`; la instantánea local coincide con `main`. No se puede verificar el historial local, pero sí el remoto **[E]**.
- **SQL Server:** `sqlcmd` disponible en `C:\Program Files\Microsoft SQL Server\Client SDK\ODBC\180\Tools\Binn\SQLCMD.EXE`; autenticación Windows; collation `Modern_Spanish_CI_AS` **[E]**.
- **SSIS:** existe `DTExec.exe` en `C:\Program Files\Microsoft SQL Server\170\DTS\Binn\`, pero no existe la base `SSISDB`; los paquetes no se ejecutaron **[E]**.
- **Python usado para recálculos:** Python 3.13.6, pandas 2.3.1, numpy 2.3.2, scikit-learn 1.9.0; `pbixray` para inspeccionar el PBIX sin modificarlo **[E]**.
- **Power BI Desktop:** no se abrió el PBIX en la aplicación; la inspección fue estructural y de datos embebidos **[N]**.

---

## 2. Data Warehouse y ETL

### 2.1 Flujo previsto y estado actual

El flujo documentado es:

```text
Northwind (origen)
   -> Northwind_Staging (STG_*)
   -> Transformación (TRF_* + TRF_Rechazados)
   -> Northwind_DW (Dim_Cliente, Dim_Producto, Dim_Tiempo, Hechos_Ventas)
   -> Exportación XLSX/CSV
   -> Dashboard.pbix
```

Estado actual verificado:

```text
Northwind            -> NO EXISTE en la instancia
Northwind_Staging    -> NO EXISTE en la instancia
Northwind_DW         -> EXISTE, pero con 0 filas en las 4 tablas
Exportación CSV/XLSX -> EXISTE y es consistente con los datos embebidos del PBIX
Dashboard.pbix       -> EXISTE, con datos embebidos y modelo funcional
```

### 2.2 Esquema del DW: DDL del repositorio vs base real

El DDL versionado (`04_DataWarehouse/SQL_Hechos_Ventas.sql`) define `Dim_Tiempo.ID_Tiempo` como `INT NOT NULL` y agrega `CK_Dim_Tiempo_ID` para obligar el formato `AAAAMMDD`:

```sql
ID_Tiempo       INT NOT NULL,
...
CONSTRAINT CK_Dim_Tiempo_ID
    CHECK (ID_Tiempo = CONVERT(INT, CONVERT(CHAR(8), Fecha_Completa, 112)))
```

La base real, en cambio, tiene:

| Elemento | DDL del repositorio | `Northwind_DW` actual | Resultado |
|---|---|---|---|
| `Dim_Tiempo.ID_Tiempo` | `INT NOT NULL` | `INT IDENTITY(1,1) NOT NULL` | **Divergencia** |
| `CK_Dim_Tiempo_ID` | Existe | No existe | **Divergencia** |
| `CK_Dim_Tiempo_Dia` | Existe | Existe | Coincide |
| `CK_Dim_Tiempo_Mes` | Existe | Existe | Coincide |
| `CK_Dim_Tiempo_Trimestre` | Existe | Existe | Coincide |
| Claves primarias | 4 PK | 4 PK | Coincide |
| Claves foráneas de hechos | 3 FK | 3 FK | Coincide |
| `ID_Hecho_Venta` | `BIGINT IDENTITY` | `BIGINT IDENTITY` | Coincide |

La causa está documentada en el propio script maestro: `00_Ejecutar_Reconstruccion.sql` advierte que, si existe un `Northwind_DW` con el esquema anterior (`ID_Tiempo` con `IDENTITY`), el DDL **no lo modifica** y hay que eliminar la base manualmente antes de reconstruir. La base actual es precisamente ese caso: esquema anterior y tablas vacías **[E]**.

**Consecuencia:** no se puede afirmar que la reconstrucción de la Fase 4 esté reproducida en esta máquina. La evidencia histórica del 2026-11-26 muestra que en otro entorno/estado sí se cargaron 91/77/672/2 155 filas, pero el estado actual no lo confirma **[E]**.

### 2.3 Reglas ETL verificadas en el código

El script `03_Transformacion/ETL_2_2_4_Transformacion.sql` implementa:

- Limpieza de `CustomerID`, nombres, país y ciudad; valores vacíos a `NULL`; `CustomerID` en mayúsculas.
- Validación de clientes y productos; los rechazos van a `TRF_Rechazados` con motivo, sin perder filas.
- Validación de fechas, cantidades, precios y descuentos:
  - cantidad nula o `<= 0` se rechaza;
  - precio nulo o negativo se rechaza;
  - descuento fuera de `[0,1]` se rechaza;
  - fecha fuera de rango se rechaza.
- Eliminación de duplicados `(OrderID, ProductID)` conservando la primera fila válida.
- Cálculo `TotalVenta = ROUND(Precio_Unitario × Cantidad × (1 − Descuento), 4)`.
- Calendario continuo con nombres de mes en español mediante `CHOOSE`, sin depender del idioma del servidor.
- Carga idempotente de hechos: borra los hechos que ya no existen, actualiza los existentes e inserta los nuevos, dentro de una transacción, con controles de conteo, FKs y monto.

La evidencia histórica de la reconstrucción (`06_Validacion/evidencias/2026-11-26_reconstruccion_ejecucion_1.txt`) muestra:

| Tabla | Leídos | Transformados | Rechazados |
|---|---:|---:|---:|
| `STG_Customers` | 91 | 91 | 0 |
| `STG_Products` | 77 | 77 | 0 |
| `STG_OrderDetails` | 2 155 | 2 155 | 0 |

También muestra 0 huérfanos, 0 duplicados `(OrderID, ProductID)`, 0 nulos en medidas y monto `1 265 793,0395` **[D]**. Esa evidencia es histórica y no se reejecutó contra la base actual vacía.

### 2.4 Evidencia de exportación

`09_Exportacion/evidencias/2026-11-26_verificacion_exportacion.txt` declara “TODO CORRECTO” con:

- 91 clientes, 77 productos, 672 fechas y 2 155 hechos;
- monto `1 265 793,0395`, 51 317 unidades y 830 pedidos;
- 0 huérfanos de cliente, producto y tiempo;
- 0 claves `AAAAMMDD` mal formadas y 0 días faltantes;
- XLSX con las cuatro hojas y estructura válida.

Esta evidencia es **histórica** **[D]**. No es una verificación actual contra `Northwind_DW`, porque la base está vacía. Sí es consistente con los CSV/XLSX y con los datos embebidos del PBIX, que se recalcularon en esta auditoría **[E]**.

### 2.5 SSIS

Los dos proyectos SSIS se conservan como evidencia:

| Proyecto | Contenido | Observaciones |
|---|---|---|
| `05_SSIS/01_Extraccion_2.2.2` | 4 flujos DFT (`Customers`, `OrderDetails`, `Orders`, `Products`) | Conexiones a `localhost`; extracción desde `Northwind` hacia `Northwind_Staging` |
| `05_SSIS/02_Carga_2.2.5` | Extracción + 4 cargas al DW | Conexiones fijas a `DESKTOP-V3OMCK2`; no hace `TRUNCATE` ni `DELETE` previo; usa `DATENAME(MONTH, OrderDate)` para el nombre del mes |

Riesgos verificados en el código:

- **No idempotencia:** las cargas SSIS no vacían las tablas destino; una segunda ejecución puede duplicar o fallar por clave.
- **Portabilidad:** los nombres de servidor están fijados (`DESKTOP-V3OMCK2`, `localhost`), distintos de la instancia actual `Daniela\SQLEXPRESS`. Son identificadores del equipo original, no del proyecto; el inventario y la propuesta de parameterización están en §10.7 y §10.10.
- **Idioma:** `DATENAME(MONTH, ...)` depende del idioma del servidor; el camino T-SQL corregido usa `CHOOSE` en español.
- **Ejecución:** no se ejecutaron los paquetes en esta auditoría; además de las conexiones inválidas, hacerlo implicaría escritura sobre bases, fuera del alcance de solo lectura **[N]**.

### 2.6 Backups

| Backup | Ruta encontrada | Tamaño | SHA-256 calculado |
|---|---|---:|---|
| `northwind2024.bak` | `C:\Users\Daniela\Downloads\Proyecto BI - ETL Northwind\northwind2024.bak` | 7 430 656 B | `BEF420211D61F688957BC8AFB416DF54B6FC7CDBCAAA00A149B8D669FEF6E51F` |
| `Northwind_Staging.bak` | `C:\Users\Daniela\Downloads\Proyecto BI - ETL Northwind\Northwind_Staging.bak` | 5 427 200 B | `BF988928D23AD58A23E61C0D72C2512685758A97744147E0064E7BF498608331` |
| `Northwind_DW.bak` | No encontrado | — | — |

`08_Backups/README.md` declara un backup de `Northwind_DW` de 0,72 MB con SHA-256 `4033F04A...`, pero el archivo no existe en la ruta auditada ni en ninguna ruta bajo `C:\Users\Daniela`. `msdb.dbo.backupset` no tiene historial de backups **[E]**. No se restauró ni se creó ningún backup.

**Verificación complementaria de cabeceras [E]:**

| Backup | Base | Servidor origen | DB version | Compatibilidad | Fecha del backup | `VERIFYONLY` |
|---|---|---|---:|---:|---|---|
| `northwind2024.bak` | `Northwind` | `DESKTOP-KRD86TL` | 904 | 150 (SQL Server 2019) | 2024-10-12 | Válido; requiere `MOVE` |
| `Northwind_Staging.bak` | `Northwind_Staging` | `DESKTOP-VJL19IG` | 998 | 170 (SQL Server 2025) | 2026-10-09 | Válido; requiere `MOVE` |
| `Northwind_DW.bak` | `Northwind_DW` | — | — | — | 2026-11-26 (declarado) | No verificable: no existe |

Las cabeceras de ambos backups son compatibles por versión con SQL Server 2025 Express y `RESTORE VERIFYONLY` devuelve “The backup set on file 1 is valid”; falta comprobar los tamaños internos con `RESTORE FILELISTONLY` y efectuar una restauración para confirmar el resultado. SQL Server 2025 Express limita cada base a **50 GB** y no permite **crear backups comprimidos**. La verificación también mostró que el servicio `NT Service\MSSQL$SQLEXPRESS` no puede leer `C:\Users\Daniela\Downloads` (error 5, acceso denegado), por lo que la restauración debe hacerse desde una carpeta accesible por esa cuenta. El detalle está en §10.3.

### 2.7 Diagnóstico DW/ETL

- **Diseño ETL:** sólido y bien documentado; las reglas de limpieza, rechazo, cálculo y carga idempotente están implementadas en T-SQL y tienen controles coherentes.
- **Reproducibilidad actual:** baja. La base está vacía y con un esquema anterior; el script maestro no corrige ese esquema automáticamente.
- **Evidencia histórica:** suficiente para demostrar que el proceso funcionó en un estado anterior, pero no para certificar el estado actual.
- **Alternativa verificable:** los CSV/XLSX y los datos embebidos del PBIX permiten recalcular todos los resultados analíticos sin depender del DW vacío.

---

## 3. Modelo RFM

### 3.1 Reglas aprobadas

La fecha de corte es **1998-05-07** (última venta + 1 día). Solo se puntúan clientes con compras hasta el corte. Los cortes son:

| Puntaje | R (días, menor mejor) | F (pedidos, mayor mejor) | M (USD, mayor mejor) |
|---:|---|---|---|
| 5 | R ≤ 8 | F ≥ 14 | M ≥ 20 000 |
| 4 | 9 ≤ R ≤ 16 | 11 ≤ F ≤ 13 | 11 500 ≤ M < 20 000 |
| 3 | 17 ≤ R ≤ 31 | 8 ≤ F ≤ 10 | 5 200 ≤ M < 11 500 |
| 2 | 32 ≤ R ≤ 70 | 6 ≤ F ≤ 7 | 3 000 ≤ M < 5 200 |
| 1 | R ≥ 71 | 1 ≤ F ≤ 5 | 0 < M < 3 000 |

`F = 0` o `M = 0` no se puntúan: corresponden a **Sin compras**. La actividad se define aparte: `Recencia_Dias <= 60` es **Activo**.

La prioridad de segmentos aprobada es:

1. `Sin compras`
2. `VIP`: `SR >= 4 AND SF >= 4 AND SM >= 4`
3. `Ocasional`: activo no VIP con `SF <= 2 AND SM <= 2`
4. `Activo`: activo no VIP que no es Ocasional
5. `En riesgo`: no activo con `SF >= 4 OR SM >= 4`
6. `Frecuente`: no activo, no En riesgo, con `SF >= 3`
7. `Inactivo`: no activo, no En riesgo, con `SF < 3`

### 3.2 Recálculo desde los datos embebidos y CSV

Se recalcularon R, F, M y los puntajes desde `Hechos_Ventas.csv`, `Dim_Tiempo.csv`, `Dim_Cliente.csv` y `Cliente_RFM.csv` del PBIX, y se contrastaron con `09_Exportacion/csv/`. Los dos conjuntos son idénticos en claves y monto (diferencia máxima 0,0) **[E]**.

| Métrica | Valor recalculado |
|---|---:|
| Clientes totales | 91 |
| Clientes con compras | 89 |
| Clientes sin compras | 2 (`FISSA`, ID 22; `Paris spécialités`, ID 57) |
| Clientes activos (R ≤ 60) | 67 |
| Clientes no activos | 22 |
| Recencia promedio de activos | 19,6418 días |
| Recencia promedio de los 89 compradores | 52,5618 días |
| Recencia máxima | 658 días |
| Pedidos distintos | 830 |
| Monto total | USD 1 265 793,0395 |

**Distribución de puntajes (89 compradores) [E]:**

| Puntaje | R | F | M |
|---:|---:|---:|---:|
| 1 | 18 | 26 | 18 |
| 2 | 17 | 15 | 18 |
| 3 | 17 | 20 | 18 |
| 4 | 17 | 10 | 17 |
| 5 | 20 | 18 | 18 |

Estos conteos coinciden exactamente con `07_Etapa3_RFM/evidencias/2026-11-26_segmentos_consolidados.txt` **[D]**.

### 3.3 Segmentación aprobada (SQL/documentada)

| Segmento | Clientes | % de compradores | R promedio | F promedio | M promedio | Ventas (USD) | % de ventas |
|---|---:|---:|---:|---:|---:|---:|---:|
| VIP | 17 | 19,10 % | 7,00 | 16,59 | 35 188,23 | 598 199,89 | 47,26 % |
| Activo | 28 | 31,46 % | 22,82 | 10,71 | 15 965,51 | 447 034,35 | 35,32 % |
| Ocasional | 22 | 24,72 % | 25,36 | 5,05 | 3 172,60 | 69 797,28 | 5,51 % |
| En riesgo | 5 | 5,62 % | 119,20 | 11,20 | 20 043,21 | 100 216,07 | 7,92 % |
| Frecuente | 2 | 2,25 % | 83,00 | 10,00 | 7 664,36 | 15 328,73 | 1,21 % |
| Inactivo | 15 | 16,85 % | 173,33 | 4,07 | 2 347,78 | 35 216,71 | 2,78 % |
| **Total** | **89** | **100 %** | — | — | — | **1 265 793,04** | **100 %** |

### 3.4 Segmentación embebida en el PBIX

El PBIX contiene una columna calculada `Cliente_RFM[Segmento]` cuya expresión es:

```dax
VAR TieneCompras = Cliente_RFM[Frecuencia_Pedidos] > 0
VAR R = Cliente_RFM[Recencia_Dias]
VAR SR = Cliente_RFM[Score_R]
VAR SF = Cliente_RFM[Score_F]
VAR SM = Cliente_RFM[Score_M]
RETURN
    SWITCH (
        TRUE (),
        NOT TieneCompras, "Sin compras",
        SR >= 4 && SF >= 4 && SM >= 4, "VIP",
        R <= 60 && SF >= 3, "Frecuente",
        R <= 60 && SF <= 2 && SM <= 2, "Ocasional",
        R <= 60, "Activo",
        SF >= 3 || SM >= 4, "En riesgo",
        "Inactivo"
    )
```

Esta expresión **no coincide** con la regla aprobada ni con el archivo fuente `07_Etapa3_RFM/medidas_dax/03_segmentacion.dax`, que evalúa `Ocasional`, luego `Activo`, luego `En riesgo` con `SF >= 4 OR SM >= 4`, y solo después `Frecuente` con `SF >= 3`.

**Distribución embebida en el PBIX [E]:**

| Segmento | Clientes | % de compradores | R promedio | F promedio | M promedio | Ventas (USD) | % de ventas |
|---|---:|---:|---:|---:|---:|---:|---:|
| VIP | 17 | 19,10 % | 7,00 | 16,59 | 35 188,23 | 598 199,89 | 47,26 % |
| Frecuente | 25 | 28,09 % | 23,24 | 11,20 | 16 589,84 | 414 746,03 | 32,77 % |
| En riesgo | 7 | 7,87 % | 108,86 | 10,86 | 16 506,40 | 115 544,80 | 9,13 % |
| Inactivo | 15 | 16,85 % | 173,33 | 4,07 | 2 347,78 | 35 216,71 | 2,78 % |
| Activo | 3 | 3,37 % | 19,33 | 6,67 | 10 762,77 | 32 288,32 | 2,55 % |
| Ocasional | 22 | 24,72 % | 25,36 | 5,05 | 3 172,60 | 69 797,28 | 5,51 % |
| **Total** | **89** | **100 %** | — | — | — | **1 265 793,04** | **100 %** |

**Matriz de cruce SQL aprobado vs PBIX [E]:**

| SQL \ PBIX | VIP | Frecuente | En riesgo | Activo | Ocasional | Inactivo | Total |
|---|---:|---:|---:|---:|---:|---:|---:|
| VIP | 17 | 0 | 0 | 0 | 0 | 0 | 17 |
| Activo | 0 | 25 | 0 | 3 | 0 | 0 | 28 |
| Ocasional | 0 | 0 | 0 | 0 | 22 | 0 | 22 |
| En riesgo | 0 | 0 | 5 | 0 | 0 | 0 | 5 |
| Frecuente | 0 | 0 | 2 | 0 | 0 | 0 | 2 |
| Inactivo | 0 | 0 | 0 | 0 | 0 | 15 | 15 |
| **Total** | **17** | **25** | **7** | **3** | **22** | **15** | **89** |

**Lectura:** el PBIX reasigna 25 clientes que la regla aprobada clasifica como `Activo` a `Frecuente`, y 2 clientes que la regla aprobada clasifica como `Frecuente` a `En riesgo`. Los 3 clientes que quedan como `Activo` en el PBIX son los activos con `SF < 3` que no cumplen `Ocasional`. En consecuencia, los segmentos `Frecuente` y `En riesgo` del dashboard no son comparables con los del informe.

### 3.5 Impacto de la discrepancia

- El PBIX muestra **25 Frecuentes** con USD 414 746,03 (32,77 % de ventas), mientras el informe describe **2 Frecuentes** con USD 15 328,73 (1,21 %).
- El PBIX muestra **7 En riesgo** con USD 115 544,80 (9,13 %), mientras el informe describe **5 En riesgo** con USD 100 216,07 (7,92 %).
- El KPI 3 del PBIX se calcula sobre 25 clientes, no sobre 2 ni sobre los 6 de la consulta SQL; por eso su resultado es distinto.
- La tabla de validación RFM y las tarjetas de segmento también heredan estos conteos incorrectos.

---

## 4. Los siete KPI

### 4.1 Tabla consolidada

| KPI | Definición aplicada | Resultado documentado [D] | Recálculo desde PBIX/CSV [E] | Valor en PBIX | Estado |
|---|---|---|---|---|---|
| **KPI 1** | Activos con R ≤ 60 y recencia promedio de activos | 67 activos; 19,64 días | 67 activos; 19,6418 días | Tarjeta principal “Recencia promedio”: 52,5618; página oculta: 19,64 | Valor reproducible; la tarjeta principal no es el KPI 1 |
| **KPI 2** | Clientes con ≥3 pedidos en Q1; Q1 1998 vs Q1 1997 | 8 → 30; +275 % | 8 → 30; +275,00 % | 8 y 30 en el gráfico | Coincide |
| **KPI 3** | Variación del monto de la cohorte “Frecuente” en ventanas de 300 días | USD 51 380,02 → 38 656,63; −24,76 %; “2 Frecuentes” | Cohorte SQL de 6 clientes: mismos valores; cohorte estricta de 2: USD 3 831,92 → 8 030,75, +109,58 % | 25 Frecuentes: USD 137 353,475 → 236 086,995; +71,88 % | **No conciliable** |
| **KPI 4** | `SUM(Monto_Total) / COUNT(DISTINCT OrderID)` | USD 1 525,051854; meta USD 500 | USD 1 525,051855 | 1 525,05 | Coincide |
| **KPI 5** | VIP / clientes con compras | 17 / 89 = 19,1011 % | 17 / 89 = 19,1011 % | 19,10 % (tarjeta mal etiquetada) | Valor correcto; etiqueta incorrecta |
| **KPI 6** | Variación de riesgo en ventanas de 180 días | 7 → 6; −14,2857 % | 7 → 6; −14,2857 % | −14,29 % | Coincide |
| **KPI 7** | Proxy de reactivación: brecha 61–120 días / clientes elegibles | 69 / 89 = 77,5281 % | 69 / 89 = 77,5281 % | 77,53 % | Coincide; es proxy, no efecto de campaña |

### 4.2 Lectura por KPI

**KPI 1 — Recencia.**  
La definición aprobada es la recencia promedio de los **clientes activos**: 67 clientes y 19,64 días. El PBIX tiene la medida `Recencia Promedio Activa` con ese valor en la página oculta de validación. Sin embargo, la tarjeta visible “Recencia promedio” usa `Recencia Promedio (dias)`, que promedia a los 89 compradores (52,56 días) e ignora a los 2 sin compras. No es un error de cálculo, pero sí una **inconsistencia de definición y de título**: la cifra visible no es el KPI 1 documentado.

**KPI 2 — Pedidos trimestrales.**  
Q1 1997: 8 clientes con ≥3 pedidos y 92 pedidos. Q1 1998: 30 clientes y 182 pedidos. Variación `(30−8)/8 = +275 %`. Coincide con la evidencia SQL y con las medidas `Q1 1997`/`Q1 1998` del PBIX. La variación es histórica, no causal.

**KPI 3 — Monto de Frecuentes.**  
Es el KPI con mayor problema. Hay tres números distintos:

1. **Documentado:** USD 51 380,02 → 38 656,63, variación −24,76 %, descrito como “2 Frecuentes”.
2. **Recalculado con la cohorte SQL exacta:** la CTE de `KPI_01_06_referencia.sql` selecciona clientes no VIP, con `R > 60` y `SF >= 3`. Esa cohorte tiene **6 clientes**: 2 `Frecuente` y 4 `En riesgo`. Con esos 6 se obtienen exactamente USD 51 380,02 → 38 656,63 y −24,76 %. Es decir, el valor documentado es reproducible, pero **no corresponde a “2 Frecuentes”**.
3. **Recalculado con la cohorte estricta de 2 `Frecuente`:** USD 3 831,92 → 8 030,75, variación **+109,58 %**. Es el resultado que se obtendría si se aplicara literalmente la definición “cohorte actualmente Frecuente” con la regla aprobada.
4. **PBIX:** usa la columna `Cliente_RFM[Segmento] = "Frecuente"`, que tiene 25 clientes; obtiene USD 137 353,475 → 236 086,995 y **+71,88 %**.

La documentación (`00_Documentacion/kpis_etapa1.md`, tabla del Informe) afirma “cohorte actual: 2 Frecuentes” y, al mismo tiempo, presenta el resultado de 6 clientes. La consulta SQL y la definición no son coherentes. El PBIX tampoco implementa la regla aprobada. **El KPI 3 no debe considerarse válido hasta unificar la cohorte y la segmentación.**

**KPI 4 — Ticket promedio.**  
`1 265 793,0395 / 830 = 1 525,051855`. La meta de USD 500 es una reformulación de la meta original en soles, no una conversión monetaria. Coincide con el PBIX y la evidencia SQL.

**KPI 5 — Porcentaje VIP.**  
17 VIP / 89 compradores = 19,1011 %. El valor es correcto y coincide con el PBIX. El problema es visual: la tarjeta del Resumen Ejecutivo se titula “Clientes VIP” pero está vinculada a `Porcentaje VIP`, por lo que muestra 0,191011 (o 19,10 % según formato), no el conteo 17.

**KPI 6 — Reducción de riesgo.**  
Ventana 1996: 7 clientes en riesgo de 67 compradores. Ventana 1997: 6 de 78. Variación `(6−7)/7 = −14,2857 %`. Coincide con la evidencia SQL y con el PBIX. No alcanza la meta de −20 %.

**KPI 7 — Reactivación.**  
69 clientes con una brecha de recompra de 61–120 días sobre 89 elegibles = 77,5281 %. Coincide con la evidencia SQL y el PBIX. Es un **proxy histórico**: no mide exposición, campaña, grupo de control ni causalidad.

### 4.3 Metas contra resultados

| KPI | Resultado histórico | Meta normalizada | Lectura |
|---|---|---|---|
| 1 | 19,64 días de recencia activa | < 60 días | Cumple como fotografía |
| 2 | 8 → 30 clientes Q1 (+275 %) | +10 % | Supera el cambio histórico; no prueba causalidad |
| 3 | −24,76 % (6 clientes) o +109,58 % (2) o +71,88 % (PBIX) | +15 % | **No concluyente** por cohorte inconsistente |
| 4 | USD 1 525,05 por pedido | ≥ USD 500 | Cumple la meta reformulada |
| 5 | 17/89 = 19,10 % VIP | ≥ 15 % | Cumple |
| 6 | 7 → 6 casos (−14,29 %) | −20 % | No alcanza |
| 7 | 69/89 = 77,53 % proxy | ≥ 10 % | No comparable con una campaña; sin atribución |

---

## 5. Análisis exploratorio (EDA)

### 5.1 Serie mensual

Ventas mensuales recalculadas desde el PBIX/CSV **[E]**:

| Periodo | Monto (USD) | Pedidos |
|---|---:|---:|
| 1996-07 (parcial, desde el día 4) | 27 861,90 | 22 |
| 1996-08 | 25 485,28 | 25 |
| 1996-09 | 26 381,40 | 23 |
| 1996-10 | 37 515,72 | 26 |
| 1996-11 | 45 600,04 | 25 |
| 1996-12 | 45 239,63 | 31 |
| 1997-01 | 61 258,07 | 33 |
| 1997-02 | 38 483,64 | 29 |
| 1997-03 | 38 547,22 | 30 |
| 1997-04 | 53 032,95 | 31 |
| 1997-05 | 53 781,29 | 32 |
| 1997-06 | 36 362,80 | 30 |
| 1997-07 | 51 020,86 | 33 |
| 1997-08 | 47 287,67 | 33 |
| 1997-09 | 55 629,24 | 37 |
| 1997-10 | 66 749,23 | 38 |
| 1997-11 | 43 533,81 | 34 |
| 1997-12 | 71 398,43 | 48 |
| 1998-01 | 94 222,11 | 55 |
| 1998-02 | 99 415,29 | 54 |
| 1998-03 | 104 854,16 | 73 |
| 1998-04 | 123 798,68 | 74 |
| 1998-05 (parcial, hasta el día 6) | 18 333,63 | 14 |

Totales anuales: **1996: USD 208 083,97** (medio año), **1997: USD 617 085,20**, **1998: USD 440 623,87** (hasta el 6 de mayo). Abril de 1998 es el máximo histórico y duplica abril de 1997 (USD 53 032,95). Los meses de julio de 1996 y mayo de 1998 son parciales y no deben leerse como caída.

### 5.2 Concentración de clientes

| Indicador | Valor |
|---|---:|
| Top 3 clientes | 25,24 % de las ventas |
| Top 5 clientes | 33,23 % |
| Top 10 clientes | 45,04 % |
| Mayor cliente | `QUICK-Stop`: USD 110 277,30 |
| Segundo | `Ernst Handel`: USD 104 874,98 |
| Tercero | `Save-a-lot Markets`: USD 104 361,95 |

El negocio depende de pocos clientes: tres cuentan una cuarta parte de las ventas.

### 5.3 Categorías y geografía

| Categoría | Ventas (USD) | % | Unidades |
|---|---:|---:|---:|
| Beverages | 267 868,18 | 21,16 % | 9 532 |
| Dairy Products | 234 507,29 | 18,53 % | 9 149 |
| Confections | 167 357,23 | 13,22 % | 7 906 |
| Meat/Poultry | 163 022,36 | 12,88 % | 4 199 |
| Seafood | 131 261,74 | 10,37 % | 7 681 |
| Condiments | 106 047,09 | 8,38 % | 5 298 |
| Produce | 99 984,58 | 7,90 % | 2 990 |
| Grains/Cereals | 95 744,59 | 7,56 % | 4 562 |

Beverages + Dairy = **39,69 %** de las ventas. Meat/Poultry aporta 12,88 % con solo 4 199 unidades, el mayor valor por unidad entre las categorías principales.

| País | Ventas (USD) | % | Clientes |
|---|---:|---:|---:|
| USA | 245 584,61 | 19,40 % | 13 |
| Germany | 230 284,63 | 18,19 % | 11 |
| Austria | 128 003,84 | 10,11 % | 2 |
| Brazil | 106 925,78 | 8,45 % | 9 |
| France | 81 358,32 | 6,43 % | 10 |

USA + Germany = **37,59 %**. Austria aporta 10,11 % con solo 2 clientes. Ciudades principales: Cunewalde 8,71 %, Graz 8,29 %, Boise 8,24 %.

### 5.4 Pedidos, tickets y descuentos

| Indicador | Valor |
|---|---:|
| Pedidos distintos | 830 |
| Ticket promedio por pedido | USD 1 525,05 |
| Ticket mediano por pedido | USD 943,25 |
| Percentil 90 del ticket | USD 3 160,86 |
| Pedido máximo | USD 16 387,50 |
| Top 5 pedidos | 16 387,50; 15 810,00; 12 615,05; 11 380,00; 11 188,40 |
| Líneas con descuento | 38,89 % |
| Descuento efectivo global | 6,55 % |

La media (USD 1 525) supera ampliamente a la mediana (USD 943), señal de pedidos grandes que elevan el promedio. Los cinco mayores pedidos van de USD 11 188 a USD 16 388, entre 12 y 17 veces la mediana; no parecen errores, porque pasaron las validaciones de cantidad, precio y descuento.

### 5.5 Segmentos y ventas

| Segmento (regla aprobada) | Clientes | Ventas (USD) | % de ventas |
|---|---:|---:|---:|
| VIP | 17 | 598 199,89 | 47,26 % |
| Activo | 28 | 447 034,35 | 35,32 % |
| Ocasional | 22 | 69 797,28 | 5,51 % |
| En riesgo | 5 | 100 216,07 | 7,92 % |
| Frecuente | 2 | 15 328,73 | 1,21 % |
| Inactivo | 15 | 35 216,71 | 2,78 % |

Los 5 clientes En riesgo son valiosos: USD 100 216,07 y un promedio de USD 20 043,21 por cliente, con recencias de 64 a 189 días. Los 15 Inactivos solo aportan USD 35 216,71 (2,78 %). Los VIP generan 47,26 % de las ventas.

### 5.6 Contraste con el Informe

Las principales cifras del EDA del `Informe.docx` (§3.2) son reproducibles **[E]**:

- Ventas anuales 1996/1997/1998: coinciden.
- Abril de 1998 = USD 123 799 y abril de 1997 = USD 53 033: coinciden.
- Top 3 = 25,2 %, top 5 = 33,2 %, top 10 = 45,0 %: coinciden.
- Bebidas 21,2 %, lácteos 18,5 %: coinciden.
- EE. UU. 19,4 %, Alemania 18,2 %, Austria 10,1 %: coinciden.
- Cunewalde 8,7 %, Graz 8,3 %, Boise 8,2 %: coinciden.
- 38,9 % de líneas con descuento y 6,5 % efectivo: coinciden.
- Media USD 1 525, mediana USD 943, máximo USD 16 388: coinciden.
- Segmentos: VIP 17, 19,1 % de clientes y 47,3 % de ventas: coinciden con la regla aprobada.

La única diferencia relevante en el EDA es la que ya se explicó: el PBIX no usa la misma segmentación, por lo que sus visuales de “Frecuente” y “En riesgo” no coinciden con la tabla del Informe.

---

## 6. Análisis predictivo

### 6.1 Método documentado

El `Informe.docx` (§3.3) indica una regresión lineal simple sobre las ventas mensuales, con el número de mes como variable explicativa y las ventas mensuales en USD como variable respuesta. Se usaron **21 meses completos** (agosto de 1996 a abril de 1998) y se excluyeron julio de 1996 y mayo de 1998 por ser parciales.

### 6.2 Reproducción numérica

Se recalculó la regresión con esos 21 puntos **[E]**:

| Elemento | Documentado [D] | Recalculado [E] | Coincidencia |
|---|---:|---:|---|
| Pendiente | USD 3 563/mes | USD 3 562,7646/mes | Sí (redondeo) |
| Intercepto | USD 22 448 | USD 22 448,426 (con mes 0 = ago-1996) | Sí |
| R² | 0,685 | 0,685401 | Sí |
| Proyección mayo 1998 | USD 97 266 | USD 97 266,48 | Sí |
| Proyección junio 1998 | USD 100 829 | USD 100 829,25 | Sí |
| Proyección julio 1998 | USD 104 392 | USD 104 392,01 | Sí |

**Nota técnica:** el intercepto de USD 22 448 se obtiene si el mes 0 es agosto de 1996. Si se numera el primer mes como 1, el intercepto es USD 18 885,66; la pendiente, el R² y las proyecciones no cambian. La documentación no explicita la numeración, pero el resultado es reproducible.

### 6.3 Error del modelo

El informe no reporta métricas de error. El recálculo in-sample da:

| Métrica | Valor |
|---|---:|
| MAE | USD 11 836,43 |
| RMSE | USD 14 616,03 |
| MAPE | 21,72 % |
| Error absoluto máximo | USD 32 356,09 |
| Abril 1998 real | USD 123 798,68 |
| Abril 1998 ajustado | USD 93 703,72 |
| Residuo de abril 1998 | +USD 30 094,96 |

El modelo explica aproximadamente 68,5 % de la variación, pero el error es alto en términos absolutos y relativos: el RMSE equivale a una cuarta parte del nivel medio mensual. Abril de 1998 queda muy por encima de la recta, lo que sugiere que la aceleración reciente no se captura con una tendencia lineal.

### 6.4 Limitaciones

- Solo 21 observaciones mensuales.
- No incorpora estacionalidad.
- Supone una tendencia lineal constante, aunque el crecimiento se acelera desde octubre de 1997.
- Las proyecciones de mayo a julio de 1998 no tienen validación fuera de muestra.
- No hay intervalos de confianza ni análisis de supuestos (normalidad, homocedasticidad, autocorrelación).
- No se reportan MAE, RMSE ni MAPE en el Informe.

### 6.5 Estado del artefacto

La regresión **solo está redactada** en `00_Documentacion/Informe.docx` (§3.3) y en su tabla de resultados del modelo. No existe en el repositorio:

- script `.py`, `.sql` o `.dax` que ajuste el modelo;
- CSV con la serie mensual y los residuos;
- gráfico de dispersión o línea ajustada;
- notebook, serialización del modelo ni prueba de reproducción.

El resultado numérico se pudo reproducir en esta auditoría con pandas/scikit-learn, pero **no es un entregable ejecutable del proyecto**. Para una entrega reproducible faltaría incorporar el script y la serie mensual.

---

## 7. Dashboard Power BI

### 7.1 Estructura del reporte

El PBIX tiene 7 páginas y 58 visuales. Las tres páginas funcionales son `Resumen Ejecutivo` (16 visuales), `Segmentación RFM` (16) y `Análisis de clientes` (13). Las cuatro páginas de validación son `Validación técnica` (2), `Validación RFM` (4), `Validación KPI 1-3` (3) y `Validación KPI 4-7` (4). Las cuatro están ocultas en modo lectura (`HiddenInViewMode`) y el page navigator tiene `showHiddenPages = false` **[E]**.

### 7.2 Modelo semántico

| Elemento | Estado |
|---|---|
| Tablas de negocio | `Cliente_RFM`, `Dim_Cliente`, `Dim_Producto`, `Dim_Tiempo`, `Hechos_Ventas` |
| Tablas auxiliares | `Parametros`, `Medidas` y tres tablas de fechas automáticas |
| Relaciones | 3 `M:1` desde `Hechos_Ventas` a `Dim_Cliente`, `Dim_Producto` y `Dim_Tiempo` |
| Relación `Cliente_RFM`–`Dim_Cliente` | **No existe** |
| Segmento en `Dim_Cliente` | Columna calculada con `LOOKUPVALUE` desde `Cliente_RFM` |
| Fecha de corte | `Parametros[FechaCorte] = 1998-05-07`; medida `Fecha de Corte = MIN(...)` |

El Informe (§3.1) afirma que existe una relación uno a uno entre `Cliente_RFM` y `Dim_Cliente`, con filtro bidireccional. Esa relación **no está en el PBIX**. La columna `Dim_Cliente[Segmento]` se resuelve con `LOOKUPVALUE`, pero un slicer sobre `Cliente_RFM[Segmento]` no filtra automáticamente los visuales que usan `Dim_Cliente[Segmento]`. Esto puede producir filtrados inconsistentes entre visuales de la misma página **[E]**.

### 7.3 Medidas y valores esperados

Las 34 medidas incluyen las siete familias de KPI. Los valores que se obtienen con los datos embebidos son:

| Medida | Valor |
|---|---:|
| `Monto Total` | USD 1 265 793,0395 |
| `Frecuencia` | 830 |
| `Clientes Totales` | 91 |
| `Clientes con Compras` | 89 |
| `Clientes Sin Compras` | 2 |
| `Recencia Promedio (dias)` | 52,5618 |
| `Recencia Promedio Activa` | 19,6418 |
| `Ticket Promedio` | USD 1 525,051855 |
| `Q1 1997` | 8 |
| `Q1 1998` | 30 |
| `Crecimiento Clientes Frecuentes` | +275 % |
| `Clientes VIP` | 17 |
| `Porcentaje VIP` | 0,191011 |
| `Clientes Riesgo 1996` | 7 |
| `Clientes Riesgo 1997` | 6 |
| `Reduccion Clientes Riesgo` | −14,2857 % |
| `Clientes reactivados proxy` | 69 |
| `Clientes con brecha elegible` | 89 |
| `Tasa reactivacion proxy` | 77,5281 % |
| `Monto Frecuentes Anterior` | USD 137 353,475 |
| `Monto Frecuentes Reciente` | USD 236 086,995 |
| `Crecimiento Monto Frecuentes` | +71,8828 % |

### 7.4 Hallazgos visuales

| # | Página / visual | Medida o campo usado | Valor esperado | Valor que mostraría | Diagnóstico |
|---|---|---|---|---|---|
| V1 | Resumen / tarjeta “Clientes VIP” | `Porcentaje VIP` | 17 | 0,191011 o 19,10 % | Título y medida no corresponden |
| V2 | Resumen / donut “Distribución de clientes” | `Sum(Cliente_RFM.ID_Cliente)` | 91 clientes | Suma de IDs = 4 186 | Agregación incorrecta |
| V3 | Segmentación / tarjetas VIP, Frecuentes, En riesgo, Inactivos | `Sum(Cliente_RFM.ID_Cliente)` | 17 / 25 / 7 / 15 | 768 / 1 266 / 280 / 549 | Muestra suma de IDs, no conteo |
| V4 | Segmentación / “Recencia por segmento” | `Sum(Cliente_RFM.Recencia_Dias)` | Promedio por segmento | VIP 119; Frecuente 581; En riesgo 762; Inactivo 2 600; Activo 58; Ocasional 558 | Suma días, no promedio |
| V5 | Segmentación / “Frecuencia por segmento” | `Sum(Cliente_RFM.Frecuencia_Pedidos)` | Promedio o conteo | VIP 282; Frecuente 280; etc. | Suma pedidos, no promedio |
| V6 | Segmentación / donut y tabla de validación RFM | `Sum(Cliente_RFM.ID_Cliente)` | Conteo por segmento | Suma de IDs | Agregación incorrecta |
| V7 | Análisis de clientes / tarjeta “Clientes” | `Sum(Cliente_RFM.ID_Cliente)` | 91 | 4 186 | Suma de IDs |
| V8 | Análisis de clientes / tarjeta “Recencia promedio” | `Sum(Cliente_RFM.Recencia_Dias)` | 52,56 días (o 19,64 activos) | 4 678 días | Suma de días |
| V9 | Análisis de clientes / tarjeta “Pedidos por cliente” | `Sum(Cliente_RFM.Frecuencia_Pedidos)` | 830 / 89 = 9,33 | 830 | Total de pedidos, no promedio |
| V10 | Resumen / tarjeta “Recencia promedio” | `Recencia Promedio (dias)` | KPI 1: 19,64 (activos) | 52,56 (todos los compradores) | Definición distinta a la del KPI 1 |

**Valores de suma de IDs por segmento [E]:** VIP 768; Frecuente 1 266; En riesgo 280; Inactivo 549; Activo 193; Ocasional 1 051; Sin compras 79; total 4 186. Estos valores explican los números absurdos de las tarjetas y del donut.

**Impacto directo:** el donut de distribución no representa conteos; las tarjetas de segmento no muestran 17/25/7/15; la página de análisis no muestra 91 clientes; la “recencia promedio” de esa página no es un promedio. Son errores de agregación, no de datos.

### 7.5 Navegación y validación

- Las cuatro páginas de validación están ocultas y el page navigator no las muestra. En modo lectura no son accesibles; solo se ven en edición. El Informe las presenta como “para el equipo técnico”, pero no hay botón de acceso en las páginas funcionales.
- Las páginas de validación usan tablas y medidas correctas en varios casos (por ejemplo, `Clientes Activos`, `Recencia Promedio Activa`, `Q1 1997/1998`, `Ticket Promedio`), pero también heredan `Sum(ID_Cliente)` en las tablas de segmentos.
- No se pudo verificar el renderizado real, los temas, el tamaño de fuente, el contraste ni la interacción visual, porque no se abrió Power BI Desktop.

### 7.6 Actualización y portabilidad

Las cuatro consultas Power Query apuntan a:

```text
C:\Users\STG\Documents\inteligencia\09_Exportacion\Northwind_DW.xlsx
```

Esa ruta no existe en este equipo. El archivo equivalente sí existe en:

```text
C:\Users\Daniela\Documents\inteligencia\09_Exportacion\Northwind_DW.xlsx
```

El PBIX abre con los datos embebidos, pero **Actualizar** fallará hasta repuntar la ruta. Además, el PBIX importa desde Excel, no desde `Northwind_DW` en SQL Server, aunque el README y la decisión D8 dicen que el dashboard se conecta al DW.

La ruta `C:\Users\STG\...` es del equipo original (`STG_PERU`, usuario `STG`), no una ruta del proyecto. Es un problema de portabilidad: el PBIX abre con datos embebidos, pero `Actualizar` falla hasta parameterizar la ruta. Ver §10.7 y la fase 0 de §10.10.

### 7.7 Lo que no se pudo verificar

- Renderizado visual del PBIX en Power BI Desktop.
- Comportamiento de filtros y slicers en tiempo de ejecución.
- Publicación en el servicio de Power BI.
- Actualización real de datos.
- Comparación píxel a píxel con las capturas del Informe.

La inspección fue estructural (reporte, páginas, visuales, modelo, medidas, Power Query y datos embebidos) y de datos (recálculo), no visual.

---

## 8. Matriz de inconsistencias

| ID | Severidad | Hallazgo | Evidencia | Impacto | Acción sugerida |
|---|---|---|---|---|---|
| I-01 | **Crítica** | `Northwind_DW` existe pero sus 4 tablas tienen 0 filas, pese a que el README declara la Fase 4 y la Fase 5 completadas | Consulta directa a `Daniela\SQLEXPRESS`; `SUM(Monto_Total)` es `NULL` | No se pueden ejecutar las validaciones SQL de KPI contra el DW; el estado declarado no es reproducible | Restaurar/poblar el DW, verificar el esquema y volver a ejecutar las validaciones |
| I-02 | **Crítica** | La segmentación del PBIX no implementa la regla aprobada: 25 `Frecuente`, 3 `Activo`, 7 `En riesgo` frente a 2, 28 y 5 | DAX embebido de `Cliente_RFM[Segmento]`; `03_segmentacion.dax`; `00_reglas_rfm.md`; recálculo | Los segmentos del dashboard no son comparables con el Informe; afecta KPI 3, tarjetas y tablas | Reemplazar la expresión del PBIX por la regla aprobada y recalcular |
| I-03 | **Crítica** | El KPI 3 tiene tres resultados incompatibles: −24,76 % (6 clientes), +109,58 % (2) y +71,88 % (PBIX, 25) | `kpis_etapa1.md`; `KPI_01_06_referencia.sql`; PBIX; recálculo | El KPI 3 no es confiable ni auditable | Definir una sola cohorte, documentarla y recalcular SQL/DAX/PBIX |
| I-04 | **Alta** | El esquema real de `Dim_Tiempo` tiene `ID_Tiempo IDENTITY` y no tiene `CK_Dim_Tiempo_ID`, contrario al DDL corregido | `INFORMATION_SCHEMA` y `sys.check_constraints`; `SQL_Hechos_Ventas.sql` | El DW actual es un esquema anterior; el script maestro no lo corrige | Eliminar/recrear el DW con el DDL vigente o migrar el esquema |
| I-05 | **Alta** | No existe `Northwind_DW.bak`; el backup declarado con SHA-256 no está en el equipo y `msdb` no tiene historial. Los backups `northwind2024.bak` y `Northwind_Staging.bak` permiten reconstruir, pero no restaurar el DW exacto | `08_Backups/README.md`; búsqueda en `C:\Users\Daniela`; `msdb.dbo.backupset` vacío; §10.3 | No hay respaldo verificable del DW | Reconstruir el DW, generar el backup con `CHECKSUM`, verificar y conservar el hash |
| I-06 | **Alta** | El PBIX muestra `Frecuente` y `En riesgo` con cifras muy distintas a las del Informe | PBIX: 25 Frecuentes / USD 414 746,03 / 32,77 %; 7 En riesgo / USD 115 544,80 / 9,13 %. Informe: 2 / USD 15 328,73 / 1,21 %; 5 / USD 100 216,07 / 7,92 % | Contradice la narrativa y las recomendaciones del Informe | Corregir la segmentación y regenerar visuales |
| I-07 | **Alta** | Tarjetas y donut de segmentos usan `Sum(ID_Cliente)` | PBIX: VIP 768, Frecuente 1 266, En riesgo 280, Inactivo 549, total 4 186 | Los conteos visibles son incorrectos | Usar `COUNTROWS`/`DISTINCTCOUNT` |
| I-08 | **Alta** | Tarjetas de la página Análisis de clientes usan sumas en lugar de conteos/promedios | PBIX: Clientes 4 186; Recencia 4 678; Pedidos 830; esperado 91; 52,56 (o 19,64); 9,33 | La página de detalle muestra métricas sin sentido | Usar medidas `Clientes Totales`, `Recencia Promedio`, `DIVIDE([Frecuencia],[Clientes con Compras])` |
| I-09 | **Baja** | La carpeta local es una instantánea sin `.git`; no es un repositorio local. El repositorio público sí existe y `main` coincide con los 85 archivos | `git status` local falla; `git ls-remote` y comparación con `2eae680`; §10.1 | No se puede verificar el historial local, pero no falta el proyecto ni el remoto | Clonar si se necesita historial local; no es un defecto de implementación |
| I-10 | **Alta** | Faltan `01_Fuente/`, `02_Staging/Northwind_Staging.bak` y `08_Backups/Northwind_DW.bak` en las rutas declaradas | Inventario y README; `Test-Path`; backups solo en `Downloads` | La entrega no es autocontenida; no se puede reconstruir sin archivos externos | Reubicar/copiar los backups y actualizar rutas |
| I-11 | Media | La instancia real es `Daniela\SQLEXPRESS` Express; el README y las evidencias citan `STG_PERU` Developer, que fue el equipo original. No existen `Northwind` ni `Northwind_Staging` | `@@SERVERNAME`, `SERVERPROPERTY`, `sys.databases`; §10.2 y §10.7 | Los scripts y evidencias no son directamente reproducibles en esta máquina; es portabilidad, no identidad del proyecto | Parameterizar la instancia y documentar la real; restaurar las bases para reproducir |
| I-12 | Media | La tarjeta visible “Recencia promedio” muestra 52,56, pero el KPI 1 documentado es 19,64 de recencia activa | PBIX: `Recencia Promedio (dias)` vs `Recencia Promedio Activa`; `kpis_etapa1.md` | El usuario ve una cifra distinta a la del KPI | Etiquetar como “recencia media de compradores” o usar la medida activa |
| I-13 | Media | La tarjeta “Clientes VIP” del Resumen usa `Porcentaje VIP` | PBIX: `Values:Medidas.Porcentaje VIP` | Muestra 0,191011/19,10 %, no 17 | Vincular a `Clientes VIP` o renombrar la tarjeta |
| I-14 | Media | “Recencia por segmento” usa `Sum(Recencia_Dias)` | PBIX: VIP 119; Frecuente 581; En riesgo 762; Inactivo 2 600; Activo 58; Ocasional 558 | El gráfico compara sumas de días, no promedios | Usar `AVERAGE` |
| I-15 | Media | No existe la relación 1:1 `Cliente_RFM`–`Dim_Cliente` que declara el Informe | `m.relationships` solo devuelve 3 relaciones desde hechos | Los slicers de `Cliente_RFM` no filtran visuales que usan `Dim_Cliente[Segmento]` | Crear la relación o unificar la tabla de segmentos |
| I-16 | Media | Power Query apunta a `C:\Users\STG\...\Northwind_DW.xlsx`; el PBIX importa Excel, no SQL | `m.power_query`; ruta inexistente en este equipo | “Actualizar” falla; el dashboard no está conectado al DW como se declara | Repuntar la ruta o conectar al DW |
| I-17 | Media | Las páginas de validación están ocultas y el navigator no las muestra | `page.json` con `visibility=HiddenInViewMode`; `showHiddenPages=false` | El equipo técnico no puede acceder a ellas en modo lectura | Agregar botones o mostrarlas en el navigator |
| I-18 | Media | El README declara 12/7/9 visuales en las páginas funcionales; el PBIX tiene 16/16/13 | README L215-223; páginas del PBIX | Documentación de entrega incorrecta | Actualizar conteos |
| I-19 | Media | El análisis predictivo solo está en el DOCX; no hay script, CSV, gráfico ni métricas de error | `Informe.docx` §3.3; búsqueda en el repositorio; recálculo | No es reproducible como entregable; no se puede auditar el ajuste original | Incorporar script, serie mensual y métricas |
| I-20 | Media | `07_Etapa3_RFM/README.md` dice que el dashboard y los KPI están pendientes y los umbrales sin aprobar, pero el PBIX y las reglas existen | README de Etapa 3 vs `00_reglas_rfm.md` y PBIX | Estado documental contradictorio | Actualizar el README de Etapa 3 |
| I-21 | Media | La evidencia de exportación “TODO CORRECTO” es histórica; la base actual está vacía | `2026-11-26_verificacion_exportacion.txt` vs consulta actual | No se puede presentar como verificación actual | Reejecutar la verificación con el DW poblado o aclarar que es histórica |
| I-22 | Baja | `cambios_fase3.md` dice que no se ejecutó la reconstrucción completa; el README dice que la Fase 4 está completada | `cambios_fase3.md` L60; README L25 | Cronología/documentación confusa | Unificar el estado y la fecha |
| I-23 | Baja | El inventario declara `Informe.docx` de 4,78 MB; el archivo real tiene 5 392 139 bytes (≈5,14 MiB); `99_Archivo/artefactos` solo contiene README | `inventario_archivos.md`; `Get-ChildItem` | Inventario desactualizado | Actualizar tamaños y contenido |

**Resumen de severidades:** 3 críticas, 6 altas, 11 medias y 3 bajas. Las críticas y altas son las que impiden declarar el proyecto como consistente y reproducible; las medias afectan la interpretación o la usabilidad; las bajas son documentales o de entorno local. I-09 pasó de Alta a Baja tras verificar que el repositorio público existe y coincide con la instantánea local; los hallazgos de portabilidad y anonimización se detallan en §10.9 y no se suman aquí para evitar duplicidad.

---

## 9. Evidencias, entregables y cierre

### 9.1 Entregable generado

Se creó únicamente:

```text
C:\Users\Daniela\Documents\inteligencia\00_Documentacion\Auditoria_Final_Proyecto.md
```

No se modificó ningún otro archivo del repositorio. Los scripts auxiliares de cálculo se ejecutaron fuera del repositorio, en `C:\Users\Daniela\AppData\Local\Temp\opencode\`, y no forman parte de la entrega. Para verificar los backups se copiaron temporalmente a `C:\Users\Public\audit_verify_tmp` y se eliminaron al terminar; no se restauró ninguna base.

### 9.2 Evidencia consultada

| Evidencia | Ruta | Uso |
|---|---|---|
| README principal | `README.md` | Estado declarado, arquitectura, cifras, ramas, backups |
| Reglas RFM | `07_Etapa3_RFM/segmentacion_rfm/00_reglas_rfm.md` | Cortes, prioridad y definición de segmentos |
| DAX de segmentación | `07_Etapa3_RFM/medidas_dax/03_segmentacion.dax` | Regla aprobada en código |
| SQL de KPI 1–6 | `07_Etapa3_RFM/validaciones_sql/KPI_01_06_referencia.sql` | Cohortes, ventanas y cálculos |
| SQL de KPI 7 | `07_Etapa3_RFM/validaciones_sql/KPI_07_reactivacion_proxy.sql` | Proxy de reactivación |
| Evidencias KPI | `07_Etapa3_RFM/evidencias/2026-11-26_kpi_01_06.txt` | Resultados SQL documentados |
| Evidencias segmentos | `07_Etapa3_RFM/evidencias/2026-11-26_segmentos_consolidados.txt` | Distribución y promedios por segmento |
| Evidencia KPI 7 | `07_Etapa3_RFM/evidencias/2026-11-26_kpi_07_reactivacion.txt` | 69/89 y detalle de clientes |
| Evidencias de reconstrucción | `06_Validacion/evidencias/2026-11-26_*.txt` | Conteos, controles y monto |
| Evidencia de exportación | `09_Exportacion/evidencias/2026-11-26_verificacion_exportacion.txt` | Verificación histórica de CSV/XLSX |
| DDL del DW | `04_DataWarehouse/SQL_Hechos_Ventas.sql` | Esquema esperado |
| Script maestro | `00_Ejecutar_Reconstruccion.sql` | Orden de ejecución y advertencia de esquema anterior |
| ETL | `03_Transformacion/ETL_2_2_4_Transformacion.sql` | Limpieza, rechazos y `TotalVenta` |
| Carga de hechos | `04_DataWarehouse/03_Carga_Hechos.sql` | Carga idempotente y controles |
| Proyectos SSIS | `05_SSIS/01_Extraccion_2.2.2`, `05_SSIS/02_Carga_2.2.5` | Flujos, conexiones, parámetros y metadatos de equipo |
| PBIX | `Dashboard.pbix` | Modelo, medidas, páginas, visuales y datos embebidos |
| CSV del repositorio | `09_Exportacion/csv/*.csv` | Contraste independiente con el PBIX |
| XLSX del repositorio | `09_Exportacion/Northwind_DW.xlsx` | Fuente declarada de Power Query |
| Informe | `00_Documentacion/Informe.docx` | EDA, KPI, predictivo y narrativa |
| Backups disponibles | `C:\Users\Daniela\Downloads\Proyecto BI - ETL Northwind\*.bak` | `northwind2024.bak` y `Northwind_Staging.bak` |
| Repositorio público | `https://github.com/danielaoxeda/northwind-rfm-bi.git` | Correspondencia con `main`, ramas e historial |
| Cabeceras de backups | `northwind2024.bak`, `Northwind_Staging.bak` | Motor, versión, compatibilidad y `MOVE` |
| Scripts de exportación | `09_Exportacion/exportar_datos.ps1`, `09_Exportacion/verificar_exportacion.py` | Instancia y rutas fijas |
| Metadatos del Informe | `00_Documentacion/Informe.docx` | Autoría y datos personales |

### 9.3 Verificaciones ejecutadas en esta auditoría

1. **Inventario físico [E]:** 86 archivos (85 originales + este informe), 10 subcarpetas de primer nivel, ausencia de `.git`, `01_Fuente` y del backup del DW.
2. **Metadatos SQL [E]:** instancia, versión, bases, filas, columnas, `IDENTITY`, `CHECK`, `FK`, `PK`, índices y historial de backups.
3. **Inspección del PBIX [E]:** 7 páginas, 58 visuales, 34 medidas, tablas y filas, relaciones, Power Query, columnas calculadas, visibilidad de páginas y configuración del page navigator, con `pbixray`.
4. **Recálculo de datos [E]:** totales, integridad, RFM, siete KPI, EDA y regresión desde los CSV del PBIX y los CSV del repositorio.
5. **Contraste PBIX vs CSV [E]:** mismas claves de hechos, mismo monto (`0,0` de diferencia), mismos conteos.
6. **Búsqueda de artefactos [E]:** no se encontró script, CSV ni gráfico de la regresión; no se encontró `Northwind_DW.bak` en `C:\Users\Daniela`; no hay historial de backups en `msdb`.
7. **Backups [E]:** `RESTORE HEADERONLY` y `RESTORE VERIFYONLY` sobre copias temporales; ambos sets válidos, con versiones 904/998 y compatibilidad 150/170; requieren `MOVE`.
8. **GitHub [E]:** `git ls-remote`, `git log --all`, `git log -S` y comparación de los 85 archivos contra `main`; correspondencia exacta tras normalizar fin de línea.

### 9.4 Verificaciones no ejecutadas o no concluyentes

| Componente | Estado | Motivo |
|---|---|---|
| Consultas SQL de KPI contra el DW | **No ejecutables** | `Northwind_DW` tiene 0 filas; no existe `Northwind` ni `Northwind_Staging` |
| Validación del backup del DW | **No verificable** | `Northwind_DW.bak` no existe; `msdb` no tiene historial |
| Restauración de backups | **No ejecutada** | Solo se ejecutaron `RESTORE HEADERONLY` y `RESTORE VERIFYONLY`; restaurar implica escritura y creación de bases |
| Verificación de backups | **Ejecutada** | Copias temporales en `C:\Users\Public`; cabeceras y `VERIFYONLY` válidos; ver §10.3 |
| Paquetes SSIS | **No ejecutados** | Conexiones a servidores inexistentes y riesgo de escritura; no se ejecutó `DTExec` |
| PBIX en Power BI Desktop | **No inspeccionado visualmente** | No se abrió la aplicación; solo se inspeccionó estructura y datos embebidos |
| Renderizado, filtros y publicación | **No verificables** | Requieren Power BI Desktop/servicio y interacción visual |
| Script original de regresión | **No existe** | Solo está el texto/tabla del `Informe.docx`; el recálculo se hizo con pandas |
| Evidencia de exportación actual | **No concluyente** | La evidencia es histórica y la base actual está vacía |

### 9.5 Reproducibilidad de los recálculos

Los recálculos se hicieron con Python/pandas/scikit-learn a partir de las tablas embebidas del PBIX y de los CSV del repositorio. Las fórmulas principales fueron:

```text
R = 1998-05-07 − MAX(Fecha_Completa del cliente)
F = COUNT(DISTINCT OrderID)
M = SUM(Monto_Total)
SR, SF, SM = bandas de la tabla de puntajes
Segmento = prioridad Sin compras > VIP > Ocasional > Activo > En riesgo > Frecuente > Inactivo
KPI 4 = SUM(Monto_Total) / COUNT(DISTINCT OrderID)
KPI 6 = riesgo en ventanas de 180 días
KPI 7 = clientes con brecha 61–120 días / clientes elegibles
Regresión = OLS de ventas mensuales sobre el índice de mes (21 meses completos)
```

Las cifras clave se contrastaron con las evidencias SQL documentadas. Las que coinciden se indican como “coincide”; las que no, se explican en la matriz.

### 9.6 Prioridades de corrección

1. **Reconstruir/restaurar el DW** con el DDL vigente, verificar 91/77/672/2 155 y ejecutar las consultas SQL de KPI. Sin esto, el proyecto no es reproducible desde la base.
2. **Unificar la segmentación RFM** entre `00_reglas_rfm.md`, `03_segmentacion.dax`, el SQL y el PBIX. La regla aprobada debe ser una sola.
3. **Definir una única cohorte para el KPI 3** y recalcular los tres entornos. Hoy el KPI 3 no es defendible.
4. **Corregir las agregaciones del PBIX:** conteos en tarjetas/donut, promedios en recencia y pedidos por cliente, y etiqueta de “Clientes VIP”.
5. **Corregir la documentación:** instancia real, naturaleza de la copia local y repositorio público, conteos de visuales, estado del Informe Word, relación 1:1, ruta de Power Query y disponibilidad de backups.
6. **Generar el backup del DW** y verificar su hash; conservarlo en la ruta declarada.
7. **Incorporar el script y la serie mensual del predictivo** si se quiere presentar como entregable reproducible; reportar MAE/RMSE/MAPE y límites.

El plan detallado, con la fase de portabilidad y anonimización, está en **§10.10**. La fase 0 puede ejecutarse sin tocar datos; las fases 1–3 requieren autorización para reconstruir el DW y modificar el PBIX.

### 9.7 Conclusión

El proyecto tiene una base analítica valiosa: los datos de Northwind están completos y son consistentes en el PBIX y en la exportación; el ETL T-SQL está bien diseñado; las reglas RFM están documentadas; y los KPI 1, 2, 4, 5, 6 y 7 son reproducibles con los datos disponibles. El EDA del Informe también es reproducible.

Sin embargo, **no puede declararse una auditoría conforme** por cuatro razones principales:

1. El Data Warehouse actual está vacío y con un esquema anterior; no reproduce el estado declarado.
2. No existe el backup del DW que la documentación afirma tener.
3. La segmentación del PBIX no implementa la regla aprobada y arrastra el KPI 3 a tres resultados incompatibles.
4. El dashboard contiene errores de agregación que muestran conteos y promedios incorrectos.

La prioridad no es rehacer el análisis, sino **restaurar la trazabilidad**: poblar/verificar el DW, unificar la regla RFM y el KPI 3, corregir las agregaciones del PBIX y actualizar la documentación para que el estado declarado coincida con el estado real.

Los identificadores `STG_PERU`, `DESKTOP-*`, `C:\Users\STG`, `localhost` y las rutas absolutas son **problemas de portabilidad y anonimización**, no errores de implementación: no cambian los resultados y se corrigen parameterizando. La carpeta local es una instantánea del repositorio público, no un proyecto sin repositorio. La verificación complementaria y el plan por fases están en §10.

---

## 10. Verificación complementaria

**Alcance.** Esta sección se agregó a pedido del equipo para responder: (a) si la carpeta local corresponde al repositorio público; (b) qué instancia SQL existe realmente; (c) si los backups son compatibles con Express; (d) si el DW se puede reconstruir con los datos y scripts existentes; (e) cuáles son las fórmulas exactas y las divergencias RFM/KPI 3; (f) qué visuales activos tienen agregaciones incorrectas; (g) dónde están los identificadores de equipo, usuario y rutas; y (h) qué hay en el historial público de GitHub. No se modificó ningún otro archivo. Las verificaciones fueron de solo lectura; la única escritura temporal fue copiar los `.bak` a `C:\Users\Public\audit_verify_tmp` para `RESTORE HEADERONLY`/`VERIFYONLY`, y se eliminó al terminar.

### 10.1 Correspondencia con el repositorio público

La carpeta local **no es un repositorio Git**, pero **sí es una instantánea del repositorio público**. La comparación se hizo contra el clon de `main` en `C:\Users\Daniela\AppData\Local\Temp\opencode\northwind_remote_2eae680`, sin escribir en el repositorio auditado.

| Elemento | Valor verificado **[E]** |
|---|---|
| Repositorio público | `https://github.com/danielaoxeda/northwind-rfm-bi.git` |
| `main` | `2eae6804986adc8b5ebe13ae568302532e5819fb` (2026-12-05, “Merge pull request #2”) |
| Rama `feature/consolidacion-dw` | `8f9b01ad0ae742e5a0a0e02f5291e9d0621d047a` |
| Commits alcanzables | 45 |
| PR fusionados | #1 `85e6f72`, #2 `2eae680` |
| Archivos versionados en `main` | 85 |
| Archivos locales (sin este informe) | 85 |
| Diferencias tras normalizar CRLF/LF | 0 |
| `.git` local | Ausente |
| Archivos extra locales | Solo este informe |

**Conclusión.** El proyecto sí tiene repositorio y la copia local corresponde a `main`; no falta el código ni el historial remoto. El único límite es que la carpeta auditada no conserva `.git`, por lo que no se puede verificar el historial local ni hacer `git status`. Esto reclasifica I-09 de **Alta** a **Baja** y explica por qué el README puede hablar de ramas y commits aunque la carpeta no sea un clon.

**Contradicción documental.** El README (L241) dice “Sin merge a `main` en esta entrega”, pero el historial público muestra los PR #1 y #2 fusionados en `main`. La rama `feature/consolidacion-dw` ya está contenida en `main` (`main..feature` vacío). Es un problema de documentación, no de código.

### 10.2 Instancia SQL real

| Elemento | Valor verificado **[E]** |
|---|---|
| `@@SERVERNAME` | `Daniela\SQLEXPRESS` |
| `SERVERPROPERTY('MachineName')` | `DANIELA` |
| Login | `DANIELA\Daniela`, `sysadmin`; puede crear y alterar bases |
| ProductVersion | `17.0.1000.7` |
| Edición | Express Edition (64 bits), RTM |
| EngineEdition | 4 (Express) |
| Ruta de datos | `C:\Program Files\Microsoft SQL Server\MSSQL17.SQLEXPRESS\MSSQL\DATA\` |
| Cuenta del servicio | `NT Service\MSSQL$SQLEXPRESS` |
| Bases | `master`, `model`, `msdb`, `Northwind_DW`, `tempdb` |
| `Northwind_DW` | 16 MB, compatibilidad 170, recovery SIMPLE, 4 tablas con 0 filas |
| `Northwind` / `Northwind_Staging` | No existen |
| `msdb.dbo.backupset` | 0 filas |
| Instancia predeterminada `MSSQLSERVER` | No existe |
| LocalDB | No instalado |
| `STG_PERU` | No existe en esta máquina; fue el equipo original |

Express parece suficiente para este dataset: el DW actual ocupa 16 MB y el backup mayor pesa 7,09 MiB. SQL Server 2025 Express admite hasta **50 GB por base**, pero el tamaño del `.bak` no demuestra por sí solo que la base restaurada quede bajo ese límite; comprobar los tamaños de archivos con `RESTORE FILELISTONLY` antes de restaurar. La diferencia con Developer Edition es de entorno; las consultas y el ETL T-SQL revisados no usan funciones exclusivas de Enterprise. Express **no admite crear backups con `COMPRESSION`**; el plan debe usar `NO_COMPRESSION`.

### 10.3 Backups disponibles y compatibilidad con Express

| Backup | Tamaño | Base | Servidor origen | DB version | Compat. | Backup | `VERIFYONLY` |
|---|---:|---|---|---:|---:|---|---|
| `northwind2024.bak` | 7 430 656 B (7,09 MiB) | `Northwind` | `DESKTOP-KRD86TL` | 904 | 150 (SQL 2019) | 2024-10-12 | Válido; requiere `MOVE` |
| `Northwind_Staging.bak` | 5 427 200 B (5,18 MiB) | `Northwind_Staging` | `DESKTOP-VJL19IG` | 998 | 170 (SQL 2025) | 2026-10-09 | Válido; requiere `MOVE` |
| `Northwind_DW.bak` | Declarado 0,72 MB | `Northwind_DW` | — | — | — | 2026-11-26 | No existe; no verificable |

**Compatibilidad preliminar.** Versiones y cabeceras de ambos backups son compatibles con SQL Server 2025 Express; no se ha efectuado una restauración:

- El backup de `Northwind` es SQL Server 2019 (DB version 904, compatibilidad 150). SQL Server 2025 puede restaurarlo y actualizarlo; no hay bloqueo de versión.
- El backup de `Northwind_Staging` es SQL Server 2025 (DB version 998, compatibilidad 170), la misma generación del motor actual.
- Ambos son backups completos, sin compresión (`Compressed=0`), sin cifrado y con `RecoveryModel` SIMPLE/FULL según el caso; no hay TDE ni contraseña que impida la restauración.
- Ambos requieren `MOVE`: las rutas internas apuntan a `MSSQL15.MSSQLSERVER` y `MSSQL17.MSSQLSERVER`, que no existen en esta máquina. `RESTORE VERIFYONLY` lo advierte con “Directory lookup … failed”, pero confirma “The backup set on file 1 is valid”.
- Antes de restaurar, usar `RESTORE FILELISTONLY` para comprobar nombres lógicos, tamaños declarados de MDF/LDF y el límite de **50 GB** de Express 2025; `VERIFYONLY` no sustituye una restauración de prueba.
- **Respaldo posterior:** `08_Backups/README.md` documenta `BACKUP ... WITH COMPRESSION`, que fue válido en el entorno Developer, pero **no es ejecutable en Express**. Para un backup nuevo en esta máquina usar `WITH INIT, NO_COMPRESSION, CHECKSUM`. Los dos `.bak` disponibles son no comprimidos, así que esta limitación no afecta su lectura.

Límites de edición contrastados con la tabla oficial [Microsoft Learn — Editions and supported features of SQL Server 2025](https://learn.microsoft.com/en-us/sql/sql-server/editions-and-components-of-sql-server-2025?view=sql-server-ver17): Express, tamaño máximo relacional 50 GB y **Backup compression: No**.
- El servicio `NT Service\MSSQL$SQLEXPRESS` no puede leer `C:\Users\Daniela\Downloads` (error 5). Hay que copiar los `.bak` a una carpeta accesible por esa cuenta o conceder permisos de lectura; no es un problema del backup.

**Alcance de cada backup.** `northwind2024.bak` es la base operacional Northwind; no contiene `Dim_*`, `Hechos_Ventas` ni `TRF_*`. `Northwind_Staging.bak` contiene las tablas `STG_*` del staging, no las `TRF_*` (ver decisiones I6). Por eso ninguno reemplaza la reconstrucción: sirven para restaurar el origen y el staging, pero el DW debe recrearse con los scripts.

**Compatibilidad de scripts (inspección estática, no ejecución del ETL).** Los scripts T-SQL de `02_Staging`, `03_Transformacion`, `04_DataWarehouse` y `06_Validacion` usan funciones disponibles en Express: `CREATE DATABASE`, `IDENTITY`, `CHECK`, `FK`, `TRY/CATCH`, `THROW`, `DROP TABLE IF EXISTS`, CTE y `sqlcmd` con `:r`. No dependen de SQL Agent, `SSISDB`, particiones ni funciones Enterprise identificadas. Requieren un login con permisos (el actual es `sysadmin`), las bases previas y ajustar `localhost` a la instancia real. Los paquetes SSIS **no se ejecutaron**: existen `DTExec.exe` pero no las bases y conexiones requeridas; la ausencia de `SSISDB` impide desplegar en catálogo, no necesariamente ejecutar un paquete local. El camino T-SQL es el previsto para esta reconstrucción. Los scripts de exportación (`exportar_datos.ps1`, `verificar_exportacion.py`) usan interfaces compatibles con Express, pero hardcodean `localhost` y una ruta absoluta de `sqlcmd`.

### 10.4 Viabilidad de reconstrucción con los recursos existentes

La reconstrucción es **técnicamente viable y reutiliza los recursos existentes**: `northwind2024.bak`, los scripts T-SQL de `02_Staging`, `03_Transformacion`, `04_DataWarehouse` y `06_Validacion`, y el script maestro `00_Ejecutar_Reconstruccion.sql`. No hace falta rediseñar el ETL ni volver a extraer desde una fuente externa.

| Paso | Script / recurso | Estado | Observación |
|---:|---|---|---|
| 1 | Restaurar `Northwind` desde `northwind2024.bak` | Manual o wrapper | El maestro **no** restaura el backup; hay que hacerlo antes. Requiere `MOVE`. |
| 2 | `02_Staging/creacion_BD_Northwind_Staging.sql` | Listo | Crea `Northwind_Staging` si no existe y recrea las tablas `STG_*`. |
| 3 | `02_Staging/Extraccion_2_2_2_T-SQL.sql` | Listo | Extrae de `Northwind` a `STG_*`; no depende de SSIS. |
| 4 | `03_Transformacion/ETL_2_2_4_Transformacion.sql` | Listo | Limpia, rechaza y genera `TRF_*` y `TotalVenta`. |
| 5 | `04_DataWarehouse/SQL_Hechos_Ventas.sql` | Listo, con conflicto | Usa `IF OBJECT_ID ... IS NULL`; **no corrige** un DW previo con esquema anterior. |
| 6 | `04_DataWarehouse/02_Carga_Dimensiones.sql` | Listo, con conflicto | Inserta `ID_Tiempo` explícito; falla si la tabla existente tiene `IDENTITY`. |
| 7 | `04_DataWarehouse/03_Carga_Hechos.sql` | Listo | Carga idempotente de hechos y respeta las FK. |
| 8 | `06_Validacion/*.sql` | Listo | Controles de conteos, integridad y monto; deben devolver 0 filas de error. |

**Conflicto real del DW actual.** `Northwind_DW.Dim_Tiempo.ID_Tiempo` es `IDENTITY` y no tiene `CK_Dim_Tiempo_ID`, mientras el DDL vigente define `ID_Tiempo INT NOT NULL` con `CHECK (ID_Tiempo = YYYYMMDD)`. Como el DDL solo crea la tabla si no existe, el script no migra el esquema viejo; y `02_Carga_Dimensiones.sql` inserta valores explícitos de `ID_Tiempo`, lo que falla contra una columna `IDENTITY`. Por eso hay que **eliminar y recrear** `Northwind_DW` (o migrar la columna) antes de cargar. El DW actual tiene 0 filas, así que no se pierden datos, pero la operación debe ser explícita y autorizada.

**Limitaciones del script maestro.** `00_Ejecutar_Reconstruccion.sql`:

- No restaura `Northwind`; solo verifica que exista y lanza un `THROW` si falta.
- No elimina ni migra `Northwind_DW`; advierte del esquema anterior en un comentario.
- Usa `sqlcmd -S localhost`; en esta máquina hay que usar `Daniela\SQLEXPRESS` o `.\SQLEXPRESS`.
- Usa rutas relativas `:r .\...`; debe ejecutarse desde la raíz del repositorio.
- No genera backup al final; la fase 1 lo agrega.

**Resultado esperado.** Tras la reconstrucción: 91 clientes, 77 productos, 672 fechas, 2 155 líneas, 830 pedidos, 51 317 unidades y USD 1 265 793,0395; checksums de README. Estos valores son la prueba de aceptación de la fase 1.

### 10.5 Fórmulas exactas y divergencias RFM / KPI 3

**Regla aprobada** (`07_Etapa3_RFM/medidas_dax/03_segmentacion.dax`, `00_reglas_rfm.md`, SQL de referencia):

```dax
VAR EsVIP = SR >= 4 && SF >= 4 && SM >= 4
RETURN
SWITCH (
    TRUE (),
    NOT TieneCompras, "Sin compras",
    EsVIP, "VIP",
    R <= 60 && SF <= 2 && SM <= 2, "Ocasional",
    R <= 60, "Activo",
    SF >= 4 || SM >= 4, "En riesgo",
    SF >= 3, "Frecuente",
    "Inactivo"
)
```

**Regla embebida en el PBIX** (`Cliente_RFM[Segmento]`):

```dax
SWITCH (
    TRUE (),
    NOT TieneCompras, "Sin compras",
    SR >= 4 && SF >= 4 && SM >= 4, "VIP",
    R <= 60 && SF >= 3, "Frecuente",
    R <= 60 && SF <= 2 && SM <= 2, "Ocasional",
    R <= 60, "Activo",
    SF >= 3 || SM >= 4, "En riesgo",
    "Inactivo"
)
```

**Divergencias exactas:**

| Elemento | Regla aprobada | PBIX actual | Efecto |
|---|---|---|---|
| `Score_R` | `<= 8, 16, 31, 70`; luego 1 (`00_reglas_rfm.md` y SQL de KPI) | `<= 8, 16, 31, 70`; luego 1 | Coincide; no requiere cambio en el PBIX |
| `Score_R` en `02_propuesta_umbrales.sql` | `<= 8, 16, 31, 70`; luego 1 | `<= 8, 16, 31, 60`; luego 1 | Solo afecta el score, no los segmentos; alinear el script |
| Orden de segmentos | `Ocasional` y `Activo` antes de `En riesgo`/`Frecuente` | `Frecuente` antes de `Ocasional`/`Activo` | 25 clientes activos con `SF >= 3` pasan a `Frecuente` |
| `En riesgo` | `SF >= 4 \|\| SM >= 4` | `SF >= 3 \|\| SM >= 4` | 2 clientes `Frecuente` de la regla aprobada pasan a `En riesgo` en el PBIX |
| `Frecuente` | `SF >= 3` después de descartar activos/riesgo | `R <= 60 && SF >= 3` antes de todo | Cambia la composición y el KPI 3 |

El PBIX `Score_R` **sí** coincide con la regla aprobada (`<=70`); el archivo que debe corregirse es `07_Etapa3_RFM/segmentacion_rfm/02_propuesta_umbrales.sql`, que usa `<=60` y quedó desalineado. Cuatro clientes tienen R de 61–70 días: ese script les asignaría SR=1 en lugar de SR=2. Esta diferencia no cambia sus segmentos ni el KPI 3, porque `SR` solo interviene en la condición VIP y ninguno de esos clientes puede ser VIP.

**Distribución resultante [E]:**

| Segmento | Regla aprobada | PBIX actual |
|---|---:|---:|
| VIP | 17 | 17 |
| Frecuente | 2 | 25 |
| En riesgo | 5 | 7 |
| Activo | 28 | 3 |
| Ocasional | 22 | 22 |
| Inactivo | 15 | 15 |
| Sin compras | 2 | 2 |
| **Total** | **91** | **91** |

**KPI 3 — tres cohortes incompatibles [E]:**

| Cohorte | n | 1996-07-11 → 1997-05-06 | 1997-07-11 → 1998-05-06 | Variación |
|---|---:|---:|---:|---:|
| Estricta aprobada (`Frecuente`) | 2 | USD 3 831,92 | USD 8 030,75 | **+109,58 %** |
| Cohorte SQL de 6 | 6 | USD 51 380,02 | USD 38 656,6275 | **−24,76 %** |
| PBIX (`Frecuente`, 25) | 25 | USD 137 353,475 | USD 236 086,995 | **+71,88 %** |

La cohorte de 6 = 2 `Frecuente` (Island Trading, Victuailles en stock) + 4 `En riesgo` (Berglunds snabbköp, Blondesddsl père et fils, Mère Paillarde, Seven Seas Imports). La consulta `KPI_01_06_referencia.sql` define la cohorte como `NOT VIP AND R>60 AND SF>=3`, que incluye 2 `Frecuente` + 4 `En riesgo`; la documentación la describe como “2 clientes”; de ahí la contradicción.

**Recomendación.** Usar la regla estricta aprobada para KPI 3: 2 clientes, USD 3 831,92 → USD 8 030,75 (**+109,58 %**), con una advertencia explícita de cohorte pequeña (n=2) y los montos absolutos. Si el equipo prefiere la cohorte de 6, debe renombrarla como “clientes no VIP con `SF >= 3` y R > 60” y reportar **−24,76 %**; no debe llamarla `Frecuente`. El PBIX actual (25) no es defendible con la regla aprobada.

### 10.6 Agregaciones de visuales activos

Se revisaron los 58 visuales del PBIX y sus `queryState`. Los errores de agregación no están solo en las páginas ocultas: **6 visuales visibles** usan `Sum(Cliente_RFM.ID_Cliente)` y **2 tablas ocultas** de validación lo heredan. Además, **2 gráficos visibles** y **2 tarjetas visibles** usan `Sum(Recencia_Dias)` o `Sum(Frecuencia_Pedidos)` donde corresponde un promedio o un cociente.

| Página | Visual | Campo actual | Valor actual | Esperado con la regla aprobada |
|---|---|---|---:|---:|
| Resumen Ejecutivo | Donut “Distribución de clientes” | `Sum(ID_Cliente)` | 4 186 (suma de IDs) | 17/2/5/28/22/15/2 (conteos) |
| Segmentación RFM | Tarjeta “En riesgo” | `Sum(ID_Cliente)` | 280 | 5 |
| Segmentación RFM | Tarjeta “Frecuentes” | `Sum(ID_Cliente)` | 1 266 | 2 |
| Segmentación RFM | Tarjeta “Clientes VIP” | `Sum(ID_Cliente)` | 768 | 17 |
| Segmentación RFM | Tarjeta “Inactivos” | `Sum(ID_Cliente)` | 549 | 15 |
| Análisis de clientes | Tarjeta “Clientes” | `Sum(ID_Cliente)` | 4 186 | 91 |
| Validación RFM | 2 tablas `tableEx` ocultas | `Sum(ID_Cliente)` | Sumas técnicas | `COUNTROWS`/`DISTINCTCOUNT` o dejar como validación |
| Segmentación RFM | “Recencia por segmento” | `Sum(Recencia_Dias)` | 4 678 total | `AVERAGE` por segmento |
| Segmentación RFM | “Frecuencia por segmento” | `Sum(Frecuencia_Pedidos)` | 830 total | `AVERAGE` por segmento |
| Análisis de clientes | Tarjeta “Recencia promedio” | `Sum(Recencia_Dias)` | 4 678 | 52,56 (todos) o 19,64 (activos) |
| Análisis de clientes | Tarjeta “Pedidos por cliente” | `Sum(Frecuencia_Pedidos)` | 830 | 830 / 89 = 9,33 |

**Visuales que no son error.** El scatter y las tablas a grano de cliente usan `Sum(Recencia_Dias)`/`Sum(Frecuencia_Pedidos)` sobre una fila por cliente; la suma coincide con el valor del cliente y no distorsiona la lectura. El problema está en tarjetas y gráficos agregados por segmento, donde la suma de IDs o de días carece de sentido.

**Visibilidad.** Las tres páginas funcionales no tienen filtros de página, bookmarks, capas ocultas ni `isHidden` en los visuales erróneos; el page navigator tiene `showHiddenPages=false`, pero eso solo oculta las cuatro páginas de validación. Las tarjetas y el donut con `Sum(ID_Cliente)` **sí se muestran** en modo lectura. La tarjeta “Clientes VIP” del Resumen usa `Medidas.Porcentaje VIP` y muestra 19,10 %, no 17.

### 10.7 Inventario de identificadores, usuarios y rutas

| Identificador | Ocurrencias / archivos | Dónde | Clasificación |
|---|---:|---|---|
| `STG_PERU` | 8 / 6 | `README.md` (L42, L44, L114), `decisiones.md` (L18), `inventario_archivos.md` (L68), `06_Validacion/evidencias/README.md`, `07_Etapa3_RFM/evidencias/README.md`, `2026-11-26_resumen_fase7.txt` | Equipo original; anonimizar |
| `STG_PERU\STG` | 1 / 1 | `README.md` L44 | Usuario Windows original; anonimizar |
| `DESKTOP-V3OMCK2` | 47 / 4 | `05_SSIS/02_Carga_2.2.5/ETL_Northwind_RFM.dtproj` (27), `Package.dtsx` (16), `DESKTOP-V3OMCK2.Northwind_DW.conmgr` (3), `decisiones.md` (1) | Equipo original; parameterizar |
| `DESKTOP-VJL19IG` | 10 / 6 | Ambos `.dtproj` (2+2), ambos `Package.dtsx` (2+2), `decisiones.md` (1), `inventario_archivos.md` (1) | Equipo original / `CreatorName`; anonimizar |
| `DESKTOP-VJL19IG\HP` | 4 / 4 | `CreatorName` en ambos `.dtproj` y ambos `Package.dtsx` | Usuario Windows original; anonimizar |
| `DESKTOP-KRD86TL` | 2 / 2 | `decisiones.md` (1), `inventario_archivos.md` (1) | Equipo de origen del backup; anonimizar |
| `localhost` | 81 / 13 | SSIS (2 proyectos: 24+24 en `.dtproj`, 8+8 en `.dtsx`, 3×4 en `.conmgr`), `00_Ejecutar_Reconstruccion.sql`, `06_Validacion/evidencias/README.md`, `exportar_datos.ps1`, `verificar_exportacion.py`, `decisiones.md` | Alias de instancia; parameterizar |
| `MSSQLSERVER` | 3 / 1 | `README.md` L42, L43, L143 | Instancia predeterminada declarada; corregir a `SQLEXPRESS` o variable |
| `C:\Users\STG` | 4 / 1 PBIX | 4 consultas Power Query de `Dashboard.pbix` | Ruta absoluta del equipo original; parameterizar |
| `C:\Program Files\...\SQLCMD.EXE` | 1 / 1 | `09_Exportacion/verificar_exportacion.py` L20 | Ruta absoluta de herramienta; usar `sqlcmd` del PATH o `shutil.which` |
| `DANIELA` / `DANIELA\Daniela` | Evidencia de esta auditoría | §1.3, §10.2 y este informe | Identificador local; no publicar en la entrega anonimizada |
| `C:\Users\Daniela` | Evidencia de esta auditoría | Rutas de backups y scripts auxiliares | Ruta local; no publicar en la entrega anonimizada |

**No confundir `STG_PERU` con `STG_*`.** `STG_PERU` es el nombre del equipo original. `STG_Customers`, `STG_Orders`, `STG_Products` y `STG_OrderDetails` son tablas del staging del proyecto y **deben conservar su nombre**. `Northwind`, `Northwind_Staging` y `Northwind_DW` son nombres de bases del proyecto y también se conservan.

**Metadatos de documentos y Git.** El `Informe.docx` tiene en `docProps/core.xml` un `creator` y un `lastModifiedBy` con nombres de otros alumnos (`ALUMNO - KEVIN IVAN MENOR SILVA`, `ALUMNO - CRISTHIAN JAVIER ERICK LOAYZA VALLEJOS`). El cuerpo del informe contiene la autoría académica (`Ojeda Arrelucea Daniela Fernanda`), que debe conservarse; lo que conviene limpiar son los metadatos de edición. El `Northwind_DW.xlsx` tiene metadatos genéricos (“Proyecto Northwind RFM”). El PBIX no expone un autor personal en los metadatos inspeccionados, pero sus consultas Power Query contienen la ruta `C:\Users\STG`.

**Nota de publicación.** Este informe de auditoría contiene la instancia real, el equipo y el login como evidencia. Si el informe se publica fuera del equipo, se deben sustituir por `<equipo-auditor>`, `<instancia-local>` y `<usuario-local>`; la evidencia técnica se conserva en un anexo privado.

### 10.8 Presencia en el historial público de GitHub

El historial público **sí contiene** los identificadores. No se reescribió ni se hizo `push`; la verificación fue con `git log -S` sobre el clon de `main`.

| Identificador | Commits | Detalle |
|---|---:|---|
| `STG_PERU` | 7 | `3e714a0`, `1d111aa`, `a0f2e65`, `e72069a`, `eaf1c86`, `d3d76c4`, `7a9d29c` |
| `DESKTOP-V3OMCK2` | 2 | `7a9d29c`, `7e2c3ee` |
| `DESKTOP-VJL19IG` | 3 | `eaf1c86`, `7a9d29c`, `7e2c3ee` |
| `DESKTOP-KRD86TL` | 2 | `eaf1c86`, `7a9d29c` |
| `C:\Users\STG` | 3 versiones del PBIX | `5c12138` (2026-11-26), `f0bdd2b` (2026-11-27), `a55b958` (2026-12-04); 4 consultas por versión |
| `*.bak` | 0 | Nunca se versionó un backup; `.gitignore` excluye `*.bak` y no hay objetos `.bak` en el historial |

**Autoría.** Los commits públicos tienen autores `Daniela Ojeda`, `danielaoxeda` y `cristhianloayza`, con correos `daniela.oxeda@gmail.com` y direcciones `users.noreply.github.com`. Son datos de autoría académica, no de máquina. Si se requiere anonimización total del repositorio, hay que reescribir el historial (por ejemplo, `git filter-repo --replace-text`) en una copia y hacer `force-push` con autorización; eso cambia los SHA y puede romper clones y PR. **No se recomienda hacerlo en la entrega actual**: basta con sanear el árbol de `main` y documentar que los commits históricos conservan los nombres.

### 10.9 Matriz portabilidad vs implementación

| Hallazgo | Tipo | ¿Afecta resultados? | Corrección |
|---|---|---|---|
| `STG_PERU`, `STG_PERU\STG` en README/decisiones/evidencias | Portabilidad / anonimización | No | Sustituir por `<equipo-origen>` / `.\SQLEXPRESS` y dejar nota histórica |
| `DESKTOP-V3OMCK2`, `DESKTOP-VJL19IG`, `DESKTOP-KRD86TL` en SSIS/documentos | Portabilidad / anonimización | No | Parámetros de proyecto y metadatos genéricos |
| `C:\Users\STG` en Power Query | Portabilidad | No (solo refresh) | Parámetro `RutaXLSX` o conexión SQL |
| `localhost` / `MSSQLSERVER` en scripts/SSIS | Portabilidad | No | Variable `SQL_INSTANCE` / `.\SQLEXPRESS` |
| `C:\Program Files\...\SQLCMD.EXE` en Python | Portabilidad | No | `shutil.which("sqlcmd")` + fallback |
| Rutas internas de los `.bak` (`MSSQL15/17.MSSQLSERVER`) | Portabilidad | No | `RESTORE ... WITH MOVE` |
| Metadatos `CreatorName`/`CreatorComputerName` de SSIS | Anonimización | No | Limpiar o poner “Proyecto Northwind RFM” |
| Metadatos `dc:creator`/`lastModifiedBy` del DOCX | Anonimización | No | Limpiar en Word/Python; conservar autoría en el cuerpo |
| Nombres/correos en commits históricos | Anonimización | No | Documentar; reescribir solo con autorización |
| `Northwind_DW` vacío en este equipo | Estado del entorno (no prueba fallo de la reconstrucción original) | Sí, impide validar aquí | Reconstruir (fase 1) |
| `Dim_Tiempo` con `IDENTITY` y sin `CK_Dim_Tiempo_ID` | Implementación | Sí | Eliminar/recrear el DW con el DDL vigente |
| `Northwind_DW.bak` ausente | Evidencia / recuperación del estado exacto | Sí, impide restauración exacta | Generar, verificar y conservar tras reconstruir |
| Regla RFM del PBIX distinta de la aprobada | Implementación | Sí | Corregir `Segmento` (fase 2); `Score_R` ya coincide |
| `02_propuesta_umbrales.sql` usa `R<=60` y la regla aprobada `R<=70` | Implementación / documentación | No (solo score) | Alinear el script a `<=70` |
| KPI 3 con tres cohortes | Implementación | Sí | Definir la cohorte estricta y recalcular (fase 2) |
| `Sum(ID_Cliente)` en tarjetas/donut | Implementación | Sí | `COUNTROWS`/`DISTINCTCOUNT` (fase 3) |
| `Sum(Recencia_Dias)`/`Sum(Frecuencia_Pedidos)` en tarjetas y gráficos | Implementación | Sí | `AVERAGE`/`DIVIDE` (fase 3) |
| Páginas de validación ocultas | Diseño / usabilidad | No (pero limita la validación) | Botones o documentar acceso |
| Relación 1:1 `Cliente_RFM`–`Dim_Cliente` ausente | Implementación / modelo | Sí | Crear relación o unificar segmentos |
| PBIX importa Excel, no SQL | Diseño / documentación | No (datos embebidos) | Documentar o conectar al DW |
| Conteos de visuales y estado de Git en README | Documentación | No | Actualizar README |
| Predictivo solo en DOCX | Reproducibilidad | Sí (si se entrega) | Script, serie y métricas, o declararlo fuera de alcance |
| `Northwind`/`Northwind_Staging` ausentes | Entorno / estado | Sí | Restaurar desde backups (fase 1) |
| Carpeta local sin `.git` | Instantánea local | No | Clonar si se necesita historial; no es defecto |

**Lectura.** Los problemas de portabilidad y anonimización no invalidan los resultados: se corrigen sin tocar datos ni fórmulas. Los problemas de implementación sí afectan la reproducibilidad, la coherencia RFM/KPI 3 y la lectura del dashboard. Esta separación es la que permite priorizar: primero sanear el entorno, luego reconstruir, después corregir el modelo y los visuales.

### 10.10 Plan de corrección por fases

El plan **reutiliza** `northwind2024.bak`, los scripts T-SQL, el PBIX con datos embebidos, los CSV/XLSX y las evidencias. No rediseña el ETL ni el modelo; agrega parameterización, corrige la regla y las agregaciones, y actualiza la documentación. Ninguna fase debe ejecutarse sin autorización cuando implique escribir bases, modificar el PBIX, hacer commits o `push`.

#### Fase 0 — Portabilidad y anonimización (sin tocar datos)

**Objetivo:** que el proyecto se ejecute en cualquier equipo con SQL Server Express y que el árbol de `main` no exponga nombres de equipos, usuarios ni rutas absolutas.

1. **Configuración central.** Crear `config/entorno.example.ps1` con asignaciones PowerShell válidas como `$env:SQL_INSTANCE = '.\SQLEXPRESS'`, `$env:SQL_DATABASE = 'Northwind_DW'`, `$env:SQL_STAGING = 'Northwind_Staging'`, `$env:SQL_SOURCE = 'Northwind'` y `$env:RUTA_XLSX = '<ruta-local>\Northwind_DW.xlsx'`; agregar `config/entorno.local.ps1` a `.gitignore`.
2. **Script maestro.** Cambiar la ayuda de `00_Ejecutar_Reconstruccion.sql` a `sqlcmd -S ".\SQLEXPRESS" -E -C -b -f 65001 -i 00_Ejecutar_Reconstruccion.sql`; documentar que se ejecuta desde la raíz. Agregar un wrapper `reconstruir.ps1` con `param($SqlInstance = $(if ($env:SQL_INSTANCE) { $env:SQL_INSTANCE } else { '.\SQLEXPRESS' }), [switch]$RecrearDW)` que valide la instancia, restaure `Northwind` con `MOVE` y, solo con `-RecrearDW`, elimine el DW vacío.
3. **Exportación.** En `exportar_datos.ps1`, agregar `param($SqlInstance = $env:SQL_INSTANCE, $Database = "Northwind_DW")` y construir la conexión con `SqlConnectionStringBuilder`. En `verificar_exportacion.py`, agregar `argparse` (`--server`, `--database`, `--sqlcmd`) con default `os.environ.get("SQL_INSTANCE", r".\SQLEXPRESS")` y usar `shutil.which("sqlcmd")` antes de la ruta absoluta.
4. **SSIS.** Crear parámetros de proyecto `SqlInstance`, `NorthwindDb`, `StagingDb`, `DwDb`; usar expresiones en los connection managers; renombrar `DESKTOP-V3OMCK2.Northwind_DW` a `DW.Northwind_DW` y `localhost.Northwind*` a `SRC.Northwind`/`STG.Northwind_Staging`; limpiar `CreatorName`/`CreatorComputerName`. Validar que los `.dtsx` sigan abriendo en Visual Studio/SSIS; si no hay SSIS, dejar el camino T-SQL como oficial.
5. **PBIX.** En Power BI Desktop, crear el parámetro de Power Query `RutaXLSX` y reemplazar las 4 rutas `C:\Users\STG\...` por `File.Contents(RutaXLSX)`. Validar “Actualizar” con la ruta local. No editar el `.pbix` a mano.
6. **Documentación y evidencias.** En README, `decisiones.md` (I4/D3), `inventario_archivos.md` (§5), `06_Validacion/evidencias/README.md`, `07_Etapa3_RFM/evidencias/README.md` y `2026-11-26_resumen_fase7.txt`, sustituir `STG_PERU` por `<equipo-origen>` o `.\SQLEXPRESS`, `STG_PERU\STG` por `<equipo-origen>\<usuario>`, `MSSQLSERVER` por `SQLEXPRESS` (instancia) o `NT Service\MSSQL$SQLEXPRESS` (cuenta de servicio) y los nombres `DESKTOP-*` por `<equipo-origen-A/B/C>`. Agregar una nota: “La reconstrucción original se hizo en otro equipo; los nombres se conservan solo como referencia histórica y no identifican al proyecto”.
7. **Metadatos.** Limpiar `dc:creator` y `cp:lastModifiedBy` del `Informe.docx` con Word (“Comprobar problemas > Inspeccionar documento”) o `python-docx`; conservar la autoría en el cuerpo. Revisar metadatos del XLSX. No cambiar la autoría académica de los commits sin decisión del equipo.
8. **GitHub.** No reescribir el historial. Agregar una nota en README o `00_Documentacion/portabilidad.md` con los commits que contienen `STG_PERU`/`DESKTOP-*`/`C:\Users\STG` y aclarar que son identificadores de entorno. Si más adelante se exige anonimización total, hacerlo en una copia con `git filter-repo` y `force-push` autorizado.
9. **Aceptación.** `Select-String`/`git grep` de los tokens prohibidos devuelve solo la nota histórica; `sqlcmd -S .\SQLEXPRESS` funciona; `exportar_datos.ps1` y `verificar_exportacion.py` corren con los defaults; el PBIX actualiza con `RutaXLSX`; ningún `.bak` se agrega a Git.

#### Fase 1 — Restaurar y reconstruir el DW (reutilizando backups y scripts)

1. Copiar `northwind2024.bak` a una carpeta legible por `NT Service\MSSQL$SQLEXPRESS` (por ejemplo `C:\ProgramData\Northwind\bak`) o conceder permisos; no restaurar desde `Downloads`.
2. `RESTORE FILELISTONLY` para obtener los nombres lógicos y tamaños de archivos; confirmar que la base restaurada cabe en Express; restaurar `Northwind` con `MOVE` a la ruta de datos obtenida con `SERVERPROPERTY('InstanceDefaultDataPath')` y `RECOVERY`. No usar `REPLACE` salvo que exista una base previa y se autorice sustituirla.
3. Verificar que `Northwind` tenga las tablas y filas esperadas. No es necesario restaurar `Northwind_Staging.bak`; el script 02 la recrea. Si se usa como respaldo, recordar que solo contiene `STG_*`.
4. Con autorización explícita, eliminar el `Northwind_DW` actual (0 filas) o migrar `Dim_Tiempo`; el DDL no corrige el esquema anterior. El maestro creará el DW nuevo con `SQL_Hechos_Ventas.sql` en el paso 5.
5. Ejecutar `sqlcmd -S .\SQLEXPRESS -E -C -b -f 65001 -i 00_Ejecutar_Reconstruccion.sql` desde la raíz. Si se usa el wrapper, `reconstruir.ps1 -RecrearDW`.
6. Verificar 91/77/672/2 155, `SUM(Monto_Total)=1 265 793,0395`, pedidos 830, unidades 51 317 y checksums. Ejecutar las consultas de KPI y comparar con las evidencias.
7. Generar `Northwind_DW.bak` con `BACKUP ... WITH INIT, NO_COMPRESSION, CHECKSUM` (Express 2025 no admite crear backups con `COMPRESSION`); ejecutar `RESTORE VERIFYONLY ... WITH CHECKSUM`, calcular SHA-256 y actualizar `08_Backups/README.md` sin conservar la instrucción incompatible de Developer.
8. **Aceptación:** reconstrucción repetible dos veces con resultado idéntico; backup válido; `msdb` con historial; documentación con el hash correcto.

#### Fase 2 — Unificar RFM y KPI 3

1. Fijar la regla aprobada como única fuente: `Sin compras > VIP > Ocasional > Activo > En riesgo (SF>=4 o SM>=4) > Frecuente (SF>=3) > Inactivo`; bandas `R<=8/16/31/70`, `F<=5/7/10/13`, `M<3000/5200/11500/20000`; VIP `SR>=4 && SF>=4 && SM>=4`.
2. Corregir en el PBIX `Segmento` (orden y condiciones); `Score_R` ya usa `<=70` y coincide. Alinear `02_propuesta_umbrales.sql`, que usa `<=60`. Recalcular: 17 VIP, 2 Frecuente, 5 En riesgo, 28 Activo, 22 Ocasional, 15 Inactivo, 2 Sin compras.
3. Alinear `03_segmentacion.dax`, el SQL de referencia, `02_propuesta_umbrales.sql`, las medidas DAX y cualquier tabla/documento que repita la regla.
4. KPI 3: adoptar la cohorte estricta de 2 clientes (`+109,58 %`) con advertencia de n=2 y montos absolutos; o renombrar la cohorte de 6 como “no VIP con SF>=3 y R>60” (`−24,76 %`). No mezclar las tres cifras.
5. Actualizar `kpis_etapa1.md`, `KPI_03_crecimiento_monto.dax`, las medidas del PBIX, el README y el Informe.
6. **Aceptación:** una sola distribución RFM en SQL/DAX/PBIX; un solo resultado de KPI 3, documentado con su cohorte; las evidencias históricas se marcan como históricas o se regeneran.

#### Fase 3 — Corregir los visuales activos

1. Reemplazar `Sum(Cliente_RFM.ID_Cliente)` por `COUNTROWS(Cliente_RFM)` o `DISTINCTCOUNT(Cliente_RFM[ID_Cliente])` en el donut, las 4 tarjetas de Segmentación, la tarjeta “Clientes” de Análisis y las 2 tablas de validación.
2. Cambiar `Sum(Recencia_Dias)` por `AVERAGE` en “Recencia por segmento” y en la tarjeta “Recencia promedio”; cambiar `Sum(Frecuencia_Pedidos)` por `AVERAGE` en “Frecuencia por segmento” y por `DIVIDE([Frecuencia],[Clientes con Compras])` en “Pedidos por cliente”.
3. Corregir la tarjeta “Clientes VIP” del Resumen para que use `Clientes VIP` (17), no `Porcentaje VIP`; etiquetar “Recencia promedio” como media de compradores (52,56) o usar la medida activa (19,64).
4. Decidir si las páginas de validación se muestran con botones o se documenta su acceso; el page navigator no las muestra en modo lectura.
5. Validar en Power BI Desktop: donut 17/2/5/28/22/15/2, tarjetas 5/2/17/15/91, promedios coherentes, refresh con `RutaXLSX`.
6. **Aceptación:** ningún visual visible usa `Sum(ID_Cliente)`; las tarjetas y gráficos muestran conteos/promedios; el Informe y el dashboard coinciden.

#### Fase 4 — Documentación y reproducibilidad

1. Actualizar README: entorno real (`.\SQLEXPRESS` o variable), naturaleza de la copia local y repositorio público, ramas/PR, conteos 16/16/13, estado de Fase 4, backups disponibles y faltantes, KPI 3 definitivo.
2. Actualizar `inventario_archivos.md`, `decisiones.md`, `07_Etapa3_RFM/README.md`, `08_Backups/README.md` y las evidencias con la instancia parameterizada.
3. Agregar `REPRODUCIR.md` con prerequisitos, `RESTORE` con `MOVE`, variables de entorno, orden de scripts, resultados esperados y checksums.
4. Agregar `config/entorno.example.ps1`, `.gitignore` para `config/entorno.local.ps1`, y una nota de que los `.bak` van fuera de Git.
5. Si el predictivo se entrega, agregar script, serie mensual, gráfico y MAE/RMSE/MAPE; si no, declararlo fuera de alcance.
6. **Aceptación:** un tercero puede reproducir el DW y los KPI siguiendo `REPRODUCIR.md` sin nombres de equipos ni rutas absolutas.

#### Fase 5 — Paquete académico

1. Congelar la versión corregida con un tag (`v1.0-academica`) solo después de autorización; no reescribir historia.
2. Incluir en el paquete: `Dashboard.pbix`, `Informe.docx` con metadatos limpios, README, `REPRODUCIR.md`, scripts, evidencias y una nota de portabilidad.
3. Excluir `.bak` del paquete público o entregarlos por almacenamiento externo; nunca commitearlos.
4. Verificar que solo cambiaron los archivos previstos y que el árbol de `main` no contiene `STG_PERU`, `DESKTOP-*` ni `C:\Users\STG` (salvo la nota histórica).
5. **Aceptación:** entrega autocontenida, reproducible, sin identificadores de entorno y con la autoría académica preservada.

**Orden y dependencias.** La fase 0 puede ejecutarse en paralelo y no toca datos. La fase 1 requiere autorización para restaurar/recrear bases. La fase 2 depende de la 1 para validar SQL, aunque se puede preparar con CSV/PBIX. La fase 3 depende de la 2. La fase 4 cierra después de 1–3. La fase 5 es la última. La ruta crítica es **1 → 2 → 3 → 4 → 5**; la fase 0 es transversal.

**No hacer en esta entrega.** No eliminar bases sin autorización; no reescribir el historial de Git; no hacer commit ni `push`; no editar el `.pbix` a mano; no publicar `.bak`; no cambiar la autoría académica del Informe; no “corregir” los visuales ocultos sin decidir antes si se van a mostrar.

### 10.11 Evidencia de esta verificación complementaria

| Verificación | Comando / método | Resultado |
|---|---|---|
| Correspondencia con GitHub | `git ls-remote`, `git rev-list --all --count`, comparación byte a byte con normalización CRLF/LF | `main` = `2eae680`; 45 commits; 85/85 archivos; 0 diferencias |
| Instancia SQL | `sqlcmd -S Daniela\SQLEXPRESS -Q "SELECT @@SERVERNAME, SERVERPROPERTY(...)"` | `Daniela\SQLEXPRESS`, Express 17.0.1000.7, login `DANIELA\Daniela` |
| Bases y filas | `sys.databases`, `sys.master_files`, `sys.tables`, `sys.partitions` | DW 16 MB, 4 tablas, 0 filas; sin `Northwind` ni `Northwind_Staging` |
| Backups | `RESTORE HEADERONLY`, `RESTORE VERIFYONLY` sobre copias en `C:\Users\Public` | Válidos; DB 904/998; compat. 150/170; requieren `MOVE` |
| Acceso del servicio | `RESTORE VERIFYONLY` desde `Downloads` | Error 5 (acceso denegado); requiere copia/permisos |
| Fórmulas RFM | `pbixray` sobre `dax_columns`, `dax_measures` y lectura de `02_propuesta_umbrales.sql` | PBIX `Score_R <=70` (coincide); `02_propuesta_umbrales.sql` usa `<=60`; orden `Frecuente` antes de `Ocasional`/`Activo` |
| KPI 3 | Recálculo con pandas desde `Cliente_RFM`/`Hechos_Ventas` | 2 → +109,58 %; 6 → −24,76 %; 25 → +71,88 % |
| Visuales | `pbixray` + `visual.json` de las 7 páginas | 8 con `Sum(ID_Cliente)`; 6 visibles; 2 ocultas |
| Identificadores | Búsqueda de texto + `pbixray` + `git log -S` | Conteos de §10.7 y §10.8 |
| Historial de backups | `msdb.dbo.backupset` | 0 filas |

### 10.12 Conclusión de la verificación complementaria

1. **El repositorio existe y la copia local es fiel.** `main` = `2eae680`; 85/85 archivos coinciden. I-09 es una limitación de la instantánea local, no un defecto del proyecto.
2. **La instancia real es SQL Server 2025 Express.** `Daniela\SQLEXPRESS` es suficiente para el dataset; `STG_PERU` fue el equipo original y no identifica al proyecto.
3. **Los backups son compatibles y permiten reconstruir.** `northwind2024.bak` y `Northwind_Staging.bak` son válidos, pero requieren `MOVE` y acceso del servicio; el DW exacto no se puede restaurar porque `Northwind_DW.bak` no existe.
4. **La reconstrucción es viable, no automática.** Reutiliza los scripts T-SQL, pero hay que restaurar `Northwind`, recrear el DW por el conflicto de `IDENTITY` y ajustar la instancia/rutas.
5. **Las divergencias RFM/KPI 3 son de implementación.** La regla del PBIX no es la aprobada; el KPI 3 tiene tres cohortes. Se corrige sin rediseñar el análisis.
6. **Los errores de agregación son visibles.** 6 visuales visibles usan `Sum(ID_Cliente)`; 2 gráficos y 2 tarjetas usan sumas donde corresponde promedio/cociente.
7. **Los identificadores de entorno son portabilidad, no identidad.** Se pueden parameterizar y anonimizar sin cambiar resultados; el historial público los conserva y no se reescribió.
8. **El plan es mínimo y reutiliza lo existente.** Fase 0 de portabilidad; fases 1–3 de reconstrucción y corrección; fases 4–5 de documentación y cierre académico.

---

**Fin de la auditoría.**  
**Archivo generado:** `00_Documentacion/Auditoria_Final_Proyecto.md`  
**Fecha:** 2026-12-05
