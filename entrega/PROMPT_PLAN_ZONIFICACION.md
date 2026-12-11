# Prompt: rehacer el Plan Específico de Zonificación y generar los planos

> Copia todo lo que está debajo de la línea en una sesión **local** de Claude Code, abierta en la carpeta del proyecto de ArcGIS, con "Uso de la computadora" activado.

---

Eres mi asistente SIG para el **"Plan Específico de Zonificación y Vías de la ciudad de Andahuaylas"** (distrito y provincia de Andahuaylas, Apurímac, Perú). Trabaja en la carpeta actual, donde está el proyecto de ArcGIS. Antes de cambiar cualquier archivo, **haz una copia completa de la carpeta** en `respaldo_AAAAMMDD/`. **No borres nada** sin preguntarme.

## 0. Contexto (lo que ya se hizo en una sesión anterior)

- Proyecto: `PLAN ESPECIFICO DE ZONIFICACION Y VIAS.mxd` (ArcMap) y el paquete `PLAN ESPECIFICO DE ZONIFICACION Y VIAS.mpk`.
- Sistema de coordenadas de todas las capas: **WGS 1984 UTM Zona 18S (EPSG:32718)**.
- Capa principal: `ZONIFICACION_Y_ALTURAS_.shp`, con 1708 polígonos y los campos `Id`, `TIPO_DE_ZO` (código, texto de 150), `ALTURAS_DE` (pisos, texto de 10) y `TIPO_DE__1` (nombre de la zona, texto de 150). **Respeta esos nombres y anchos de campo.**
- Otras capas: `AREA DE INTERVENCION DIRECTA DEL PLAN DE ZONIFICACION Y VIAS`, `VIAS PROPUESTA`, `NOMBRE DE CALLES`, `NOMBRES DE UNIDADES VECINALES`, `UU.VV.`, `CENTROS POBLADOS`, `CENTRO_HISTÓRICO`, `ESPACIOS PUBLICOS`, `ESPACIOS PUBLICOS 2`, `EQUIPAMIENTO`, `AREAS EN CONFLICTO`, `GEODINAMICO`, `GEOMORFOLOGIA`, `LITOESTRATIGRAFICO`, `HIDROLOGÍA`, `DRENAJE`, `RIO_CHUMBAO`, `RIO CHUMBAO 2026`, `PUENTES`, `CURVAS DE NIVEL 2` y los límites de distritos, provincias y departamentos.
- Planos PDF existentes que sirven de referencia de formato: PZ-01 Zonificación, PV-01 Estructura Vial, PV-02 Secciones Transversales, PV-03 Secciones, PT-01 Topográfico, PD-1 Delimitación de Centros Poblados y UU.VV., y PR-01 a PR-04 (Litoestratigráfico, Geomorfológico, Hidrológico, Geodinámico).
- En la carpeta hay **capas duplicadas** (`ZONIFICACION_Y_ALTURAS_`, `VIAS PROPUESTA`, `ESPACIOS PUBLICOS`, `DRENAJE`, `RIO_CHUMBAO`, `DISTRITOS_DE_ANDAHUAYLAS`) y archivos `*.sr.lock`. Averigua cuál de cada par usa el `.mxd`, porque esa es la que vale.
- Hay una versión corregida de la zonificación en el repositorio GitHub `neins12/prueba01`, rama `claude/loving-clarke-o3cpkw`, archivo `entrega/ZONIFICACION_corregida.zip`. Ya incluye el cambio de la sección 2. Úsala como punto de partida o rehaz el cambio, según te indique.

### Códigos de zona usados

RDA Residencial Densidad Alta (8 p) · RDM Residencial Densidad Media (5 p) · RDB Residencial Densidad Baja (3 p) · RDB-T1 / RDB-T2 Residencial Densidad Baja Tipo 1 / Tipo 2 (3 p) · **RDB-T3 Residencial Densidad Baja Tipo 3 (3 p, lote mínimo 90 m²; zona nueva)** · I1R Vivienda Taller (5 p) · C1 Comercio Vecinal · C2 Comercio Zonal (5 p) · C3 Comercio Distrital (5 p) · I1 Industria Elemental (5 p) · E1 / E2 / E3 Educación Básica / Superior Tecnológica / Superior Universitaria · H1 / H2 Centro de Salud / Hospital Especializado · OU Otros Usos · ZRP Recreación Pública · ZPA Protección Ambiental · ZPT Protección y Tratamiento Paisajístico · ZRE-PA Reglamentación Especial Paisajística · ZRE-CH Reglamentación Especial Centro Histórico · ZA Agrícola · ZM Arqueológica Monumental Intangible · ZR Zona de Riesgo (capa superpuesta).

## 1. Control de calidad de la capa de zonificación

Primero hazme un **informe** con la lista de lo que vas a cambiar. Aplica los cambios solo cuando yo lo apruebe:

1. **Código y nombre que no coinciden** (14 polígonos): 7 tienen C3 pero dicen "COMERCIO ZONAL"; 4 tienen RDB-T1 pero dicen "TIPO 2"; 2 tienen RDB-T2 pero dicen "TIPO 1". Pregúntame si el que vale es el código o el nombre.
2. **Código mal escrito:** 1 polígono `ZTP`, que debería ser `ZPT`.
3. **Alturas fuera de patrón:** 1 RDB con altura 5 (lo normal es 3); 1 RDM con 8 (lo normal es 5); 1 ZRE-PA con 3 (lo normal es SUC); 2 ZA con 0 (lo normal es 1); algunos ZRP y E1 con 0 y otros con SUC. Confírmalos conmigo.
4. **Geometrías inválidas:** 3 polígonos con contornos que se cruzan (un RDM, un C2 y un RDA). Corrígelos con *Repair Geometry*.
5. **Superposiciones entre zonas, sin contar ZR:** 104 casos, unos 2,9 ha. Los más grandes son RDB/RDB (8.572 m²), RDA/RDA (5.343 m²) y OU/RDB-T2 (~3.000 m²). Resuélvelos sin dejar huecos. Las superposiciones con **ZR son intencionales**: no las toques.
6. **Huecos:** 234 huecos internos, casi todos de menos de 10 m². Rellena las astillas con la zona vecina y pregúntame por los 2 de más de 500 m². **Las franjas de vías quedan sin zona**, igual que en el resto de la capa.
7. Zonificación que se sale del `AREA DE INTERVENCION DIRECTA...`: unos 11.925 m². Lístalos e infórmame.

## 2. Cambio puntual ya decidido: área del Plano de Ubicación

- El área es el polígono **magenta, cerrado, en la capa `0`** del archivo `2.-PLANO_DE_UBICACION.dwg` (11,84 ha, 67 vértices, aproximadamente E 675036–675276 / N 8490187–8490887). Si no tienes el DWG, pídemelo.
- Dentro de esa área, todo queda como **RDB-T3 · "RESIDENCIAL DENSIDAD BAJA - TIPO 3" · altura 3**, en un solo polígono. Las franjas de vías siguen sin zona. Rellena también el hueco norte que no tenía zona (~5.435 m²).
- Recorta los polígonos vecinos solo en la parte que cae dentro del área; lo de afuera queda igual.
- **Decisión pendiente, pregúntame:** unas 0,55 ha del RDB-T3 (el extremo norte) quedan **fuera del límite del área de intervención del plan**. Opción A: recortar el RDB-T3 al límite. Opción B: ampliar el límite del plan para incluirlas.
- Dos quebradas de la capa `DRENAJE` cruzan el área (~130 m en el norte y ~136 m en el suroeste). Propón un retiro o faja marginal y pregúntame el ancho antes de aplicarlo.
- Con `CURVAS DE NIVEL 2`, calcula la **pendiente** del área (en % por rangos) y avísame si hay sectores con más del 30 %.

## 3. Reglamento / cuadro de parámetros

- Prepara un **cuadro de parámetros** (Excel) con una fila por zona: código, nombre, altura, lote mínimo, frente mínimo, coeficiente de edificación, % de área libre, retiros, estacionamientos y usos compatibles.
- Llena solo lo que puedas sacar de los archivos del proyecto. Lo que no esté, déjalo **en blanco y marcado como "POR DEFINIR"**. No inventes valores normativos.
- RDB-T3: altura 3 pisos y lote mínimo 90 m²; el resto "POR DEFINIR".

## 4. Generar los planos

Usa el `.mxd` existente y respeta el formato de los planos PDF actuales: cartela, logotipo, leyenda, escala gráfica y numérica, norte, cuadro de ubicación, grilla UTM y la nota del sistema de coordenadas. **Reutiliza la cartela y los nombres que ya figuran en los planos originales; no cambies firmas ni colegiaturas.** Pon la fecha de la nueva versión.

1. **PZ-01 Plano de Zonificación:** escala 1/7000; simbología por `TIPO_DE_ZO`, con RDB-T3 incluido y con color propio; ZR con rayado encima; límite del área de intervención; vías y nombres de calles; las notas de ZM y ZPA que ya tiene el plano original.
2. **Plano de Alturas de Edificación:** simbología por `ALTURAS_DE`.
3. **Plano de detalle del área RDB-T3:** a una escala que se lea bien (1/2000 o 1/2500), con los vértices numerados y un cuadro de coordenadas UTM (que salen del polígono del DWG), el área en m² y ha, las quebradas con su retiro y las vías colindantes.
4. Revisa si los planos **PV-01, PD-1 y PR-01 a PR-04** se ven afectados por los cambios y, si es así, regéneralos con el mismo formato.

Exporta cada plano a **PDF (300 dpi)** y **JPG**, en una carpeta `PLANOS_v2/`, con los mismos nombres que los originales y el sufijo `_v2`.

## 5. Entrega

- Una carpeta `ENTREGA_v2/` con los shapefiles corregidos (5 archivos cada uno), el `.mxd` actualizado (guardado como copia, `..._v2.mxd`), los planos PDF y JPG, el cuadro de parámetros y un `INFORME_CAMBIOS.md` con cada cambio: polígono, valor anterior y valor nuevo.
- Antes de terminar, abre cada PDF y revisa que la leyenda, la escala y la cartela estén bien. Hazme un resumen con lo que quedó pendiente de decidir.

**Regla general:** cada vez que algo sea una decisión normativa o de criterio (qué código vale, anchos de retiro, parámetros, límites), **pregúntame antes de aplicarlo**.
