<div align="center"> <!-- rumdl-disable-line first-line-heading -->

# Telemetría Fórmula 1 — Modelado relacional y dimensional

Pipeline en SQL que normaliza telemetría desnormalizada (generada por sensores de autos de formula 1) en un
modelo relacional, que luego transforma los datos en un modelo dimensional en estrella.

![SQL](https://img.shields.io/badge/SQL-02569B?style=flat&logo=database&logoColor=white)

[Resultados](#resultados) • [Modelo de datos](#modelo-de-datos) • [Modelo BI](#modelo-bi)

![Banner](images/f1-banner.png)

</div>

## Resumen

Proyecto académico finalizado en noviembre de 2023 a partir de datos de
2022 (GD1C2022). La telemetría se almacenaba en una única tabla,
`gd_esquema.Maestra`, de **108 columnas**: sin claves primarias
ni foráneas, con varios atributos repetidos en cada medición.

El repositorio contiene:

- [`script_creacion_inicial.sql`](script_creacion_inicial.sql), que crea el
  esquema `TP`, el modelo de datos transaccional normalizado y migra los datos
  de la tabla `Maestra` con un stored procedure por tabla.
- [`script_creacion_bi.sql`](script_creacion_bi.sql), que implementa el modelo
  de inteligencia de negocios en estrella sobre el modelo transaccional:
  dimensiones, hechos, índices, funciones y vistas de
  indicadores.
- [`gd_esquema.Maestra.sql`](gd_esquema.Maestra.sql), el DDL de la tabla origen.
- `gd_esquema.Maestra.Table.7z`, los datos originales comprimidos.

```mermaid
flowchart LR
    A[gd_esquema.Maestra] -->|script_creacion_inicial.sql| B[Modelo transaccional]
    B -->|script_creacion_bi.sql| C[Modelo BI en estrella]
    C --> D[9 vistas de indicadores]
```

## Resultados

- **25 tablas transaccionales** en el esquema `TP`
- **25 stored procedures de migración**, uno por tabla, ejecutados
  en orden por un procedimiento orquestador que el propio script elimina al
  terminar.
- **11 tablas BI**: 8 dimensiones y 3 hechos.
- **6 índices** sobre las tablas transaccionales de estado y medición, creados
  antes de la carga de `BI_FACT_medicion`, la más pesada del pipeline.
- **6 funciones y 9 vistas** que encapsulan la lógica de los indicadores
  pedidos; el script BI termina listando el resultado de las 9 vistas.
- Las tablas `estado_*` relacionan cada medición con la instancia concreta del
  componente instalada en ese momento, por lo que es posible reconstruir la
  configuración de un monoplaza —motor, caja, neumáticos y frenos— en cualquier
  vuelta y sector de una carrera.

## Modelo de datos

![DER del modelo de datos transaccional](images/der-modelo-relacional.png)

*Figura 1. DER del modelo transaccional. La migración está en
[`script_creacion_inicial.sql`](script_creacion_inicial.sql).*

- **Normalización desde los grupos repetidos.** Las columnas
  `TELE_NEUMATICO1_NRO_SERIE` … `TELE_NEUMATICO4_NRO_SERIE` (y lo mismo para
  frenos, y para neumático viejo/nuevo en las paradas) se separaron en
  entidades de componentes —`TP.neumatico`, `TP.freno`, `TP.motor`,
  `TP.caja_de_cambios`— con claves primarias y foráneas, respetando los tipos
  de datos de la tabla origen.
- **Historial de componentes por medición.** Las tablas `TP.estado_de_motor`,
  `TP.estado_de_caja_de_cambios`, `TP.estado_freno` y `TP.estado_neumatico`
  guardan, para cada medición, qué instancia de cada componente tenía montada
  el auto y sus valores en ese instante. Así se soportan los cambios de motor o
  caja entre carreras y los cambios de neumáticos entre vueltas de una misma
  carrera.
- **Relaciones múltiples con tablas intermedias.** `TP.incidente_auto`
  relaciona un incidente con cada auto involucrado y su tipo de incidente, y
  `TP.cambio_neumaticos` registra, por cada parada en boxes, qué neumático
  salió y cuál entró en cada posición.

## Modelo BI

![DER del modelo BI](images/der-bi.png)

*Figura 2. DER del modelo dimensional en estrella. La implementación está en
[`script_creacion_bi.sql`](script_creacion_bi.sql).*

- **Modelo en estrella.** Las entidades del modelo transaccional se aíslan en
  dimensiones `TP.BI_DIM_*` y la información de negocio se concentra en tres
  tablas de hechos: mediciones agregadas por auto, vuelta y sector, paradas en
  boxes e incidentes por auto. La dimensión de tiempo guarda año y
  cuatrimestre, derivados de la fecha de cada carrera por la función
  `TP.BI_obtener_cuatrimestre`.
- **Agregaciones calculadas en la carga de la tabla de hechos de mediciones.**
  `BI_FACT_medicion` guarda por auto, vuelta, circuito y sector la velocidad
  máxima, el consumo de combustible del sector (máximo menos mínimo de
  combustible), el desgaste de motor (máximo menos mínimo de potencia), de caja
  (máximo menos mínimo de desgaste) y el desgaste promedio de frenos y
  neumáticos (promedio de las 4 posiciones). El tipo de neumático al inicio del
  sector se resuelve con `TP.BI_primer_tipo_neumatico` cuando un auto usa más
  de un tipo en el mismo sector.
- **Performance de la carga.** Antes de cargar `BI_FACT_medicion` se crean
  índices sobre `id_medicion` en las tablas `estado_*` y sobre `id_auto` e
  `id_sector` en `TP.medicion`.
- **Lógica de negocio encapsulada.** Cuatro funciones alimentan cuatro de las vistas, otras dos funciones se usan en la carga del modelo.

Indicadores que responden las vistas:

1. Desgaste promedio de cada componente de cada auto por vuelta por circuito.
2. Mejor tiempo de vuelta de cada escudería por circuito por año.
3. Los 3 circuitos con mayor consumo de combustible promedio.
4. Máxima velocidad alcanzada por cada auto en cada tipo de sector de cada
   circuito.
5. Tiempo promedio de paradas de cada escudería por cuatrimestre.
6. Cantidad de paradas por circuito por escudería por año.
7. Los 3 circuitos con mayor tiempo total en paradas en boxes.
8. Los 3 circuitos más peligrosos del año, por cantidad de incidentes.
9. Promedio de incidentes de cada escudería por año en los distintos tipos de
   sector.

## Anexo

A modo de trazabilidad se conserva el texto de la consigna de la cátedra sobre
la que se trabajó y cómo probar el proyecto.

<details>
<summary>Requerimientos del modelo de datos transaccional</summary>

<br>

**Reglas generales**

Todas las columnas creadas para las nuevas tablas deberán respetar los mismos
tipos de datos de las columnas existentes en la tabla principal. A su vez se
podrá crear nuevas columnas, claves e identificadores. Pero nunca se podrá
inventar información, por ejemplo crear un auto o una medición de telemetría
que nunca existió.

**Funcionalidades que debe soportar el modelo transaccional**

**1. Registro de telemetría**

Esta funcionalidad procesará y registrará la telemetría obtenida por los
sensores que se encuentran instalados en cada uno de los autos:

- Motor
- Neumáticos
- Frenos
- Caja de cambios

Los datos se registrarán cada cierta frecuencia de distancia recorrida por el
auto y serán transmitidos al sistema. Este se encargará de levantar dicha
información y registrarla en las bases de datos del nuevo sistema.

La siguiente es la información que se registrará en cada medición de cada auto:

- Auto: nro. de auto al que pertenece la medición. Cada escudería cuenta con
  2 autos para competir y cada uno de dichos autos tiene asignado un piloto.
- Carrera: a qué carrera corresponde la medición. Las carreras de F1 se llevan
  a cabo a lo largo del año, cada una en un circuito específico. Se entiende
  por circuito a la pista donde se lleva a cabo la carrera. Los circuitos
  están divididos en sectores.
- Nro. de vuelta: a qué vuelta dentro de la carrera corresponde la medición.
  Cada carrera está compuesta por una cantidad finita de vueltas.
- Sector: sector del circuito en el cual se realizó la medición.
- Distancia carrera: distancia actual recorrida por el auto para dicha carrera
  al momento de realizar la medición. Medida en metros.
- Distancia vuelta: distancia actual recorrida por el auto para dicha vuelta al
  momento de realizar la medición. Medida en metros.
- Tiempo de vuelta: tiempo transcurrido para el auto desde el inicio de la
  vuelta en la que se encuentra el mismo, hasta el momento de la medición. Se
  resetea al cambiar de vuelta. Medido en segundos.
- Posición: posición (dentro de la carrera) en la que se encuentra el auto al
  momento de la medición.
- Velocidad: velocidad del auto al momento de la medición en km/h.
- Combustible: cantidad de combustible actual en el auto en litros.

Además, la telemetría contiene información de cada uno de los componentes al
momento de la medición:

Motor:

- Motor: motor específico que está puesto en el auto en ese momento.
- Potencia: potencia del motor registrada en ese momento.
- Temperatura de aceite: temperatura del aceite del motor registrada en ese
    momento.
- Temperatura de agua: temperatura del agua del motor registrada en ese
    momento.
- RPM: revoluciones del motor registradas en ese momento.

Neumáticos. Por cada uno de los 4 neumáticos se registra:

- Neumático: el neumático específico que está utilizando el auto en ese
    momento. Los neumáticos pueden ser de 4 tipos distintos: duros, medios,
    blandos y súper blandos.
- Profundidad del neumático: el tamaño en mm del neumático. Esta
    información se registra para analizar el desgaste del mismo.
- Posición del neumático: posición en que está colocado dicho neumático en
    el auto (trasero, delantero/izquierdo, derecho).
- Presión del neumático: presión del neumático en ese momento (bares como
    unidad de medida).
- Temperatura del neumático: temperatura del neumático en ese momento.

Frenos. Por cada uno de los 4 frenos se registra:

- Frenos: el componente de freno específico que está utilizando el auto en
    ese momento.
- Grosor de pastilla: el tamaño en mm de la pastilla de freno al momento de
    la medición. Esta información se registra para analizar el desgaste de
    los frenos.
- Posición del freno: posición en que está colocado dicho freno en el auto
    (trasero, delantero/izquierdo, derecho).
- Temperatura del freno: temperatura del freno en ese momento.

Caja de cambios

- Caja: el componente de caja específico que está utilizando el auto en ese
    momento.
- Temperatura de aceite: temperatura del aceite de la caja registrada en ese
    momento.
- RPM: revoluciones registradas en ese momento.
- Desgaste caja: desgaste acumulado en % de la caja para ese momento.

Estos componentes pueden ser cambiados para cada auto de una carrera a otra y
dentro de una misma carrera en el caso de los neumáticos. Sobre cada componente
específico se debe tener guardado en el sistema además la información propia
del mismo.

**2. Registro de paradas en box**

Esta funcionalidad registrará las paradas en la zona de box realizadas por cada
auto dentro de la carrera. En cada carrera, un auto puede parar una o más veces
para realizar un cambio de neumáticos. Por cada parada realizada por un auto
dentro de la carrera se registra la siguiente información:

- Nro. de vuelta: nro. de vuelta de la carrera en que el auto realizó la parada.
- Tiempo de parada: tiempo que tardó en la parada.
- Cambio de neumáticos: por cada uno de los 4 neumáticos del auto se registra:
    - Neumático anterior: correspondiente al neumático que se saca.
    - Neumático nuevo: correspondiente al neumático por el cual se reemplaza el
      anterior.

**3. Registro de incidentes**

Esta funcionalidad registrará los incidentes dentro de la carrera. Por cada
incidente se registra la siguiente información:

- Tiempo incidente: momento dentro del tiempo de carrera en que ocurre el
  incidente.
- Bandera incidente: un incidente puede llegar a provocar una bandera amarilla
  o roja, que señala el comportamiento que deben tener los autos en la pista
  ante esta situación.
- Sector: sector del circuito en el que ocurre el mismo.
- Autos: autos involucrados en el incidente.
- Tipo de incidente: los incidentes pueden darse por rotura de alguno de los
  componentes previamente descriptos o choque. Esto se registra por auto
  involucrado en el mismo.
- Nro. de vuelta: nro. de vuelta en que estaba cada auto involucrado.

</details>

<br>

<details>
<summary>Requerimientos del modelo de inteligencia de negocios (BI)</summary>

<br>

**Reglas generales**

Todas las columnas creadas para las nuevas tablas deberán respetar los mismos
tipos de datos de las columnas existentes en la tabla principal. A su vez se
podrán crear nuevas columnas, claves e identificadores.

Se deberá poder obtener la siguiente información:

- Desgaste promedio de cada componente de cada auto por vuelta por circuito.
  Para el cálculo del desgaste de los neumáticos se toma la diferencia de mm
  entre la medición inicial y final de cada vuelta; lo mismo aplica para el
  desgaste de frenos. Para el cálculo del desgaste del motor se tiene en cuenta
  la pérdida de potencia.
- Mejor tiempo de vuelta de cada escudería por circuito por año. El mejor
  tiempo está dado por el mínimo tiempo en que un auto logra realizar una
  vuelta completa de un circuito.
- Los 3 circuitos con mayor consumo de combustible promedio.
- Máxima velocidad alcanzada por cada auto en cada tipo de sector de cada
  circuito.
- Tiempo promedio que tardó cada escudería en las paradas por cuatrimestre.
- Cantidad de paradas por circuito por escudería por año.
- Los 3 circuitos donde se consume mayor cantidad de tiempo en paradas en
  boxes.
- Los 3 circuitos más peligrosos del año, en función de la mayor cantidad de
  incidentes.
- Promedio de incidentes que presenta cada escudería por año en los distintos
  tipos de sectores.

</details>

<br>

<details>
<summary>Cómo probarlo</summary>

<br>

Se requiere SQL Server. Ambos scripts comienzan con `USE GD1C2022`, por lo que
la base debe llamarse así.

> [!NOTE]
> `gd_esquema.Maestra.Table.7z` ocupa 24 MB comprimido y aproximadamente
> 1 GB al descomprimirse.

1. Crear la base de datos `GD1C2022` en SQL Server. Si el esquema
   `gd_esquema` no existe, crearlo: el script de la tabla origen no lo crea.
2. Ejecutar [`gd_esquema.Maestra.sql`](gd_esquema.Maestra.sql) para crear la
   tabla `gd_esquema.Maestra` vacía.
3. Descomprimir `gd_esquema.Maestra.Table.7z` y cargar su contenido en la
   tabla `Maestra`.
4. Ejecutar [`script_creacion_inicial.sql`](script_creacion_inicial.sql).
   Crea el esquema `TP`, el modelo transaccional y migra los datos: el script
   se autoejecuta y no requiere pasos adicionales.
5. Ejecutar [`script_creacion_bi.sql`](script_creacion_bi.sql). Crea los
   índices, el modelo BI, carga dimensiones y hechos, y lista el resultado de
   las 9 vistas de indicadores al finalizar.

> [!NOTE]
> Cada script elimina primero los objetos que crea, si existen. Para una
> ejecución limpia sobre una base ya poblada por una ejecución completa
> anterior, eliminar antes los objetos BI o partir de una base nueva. El orden
> de ejecución es transaccional → BI.

Sin descargar los datos ni montar SQL Server, se pueden revisar los DER y los
scripts en el propio repositorio.

</details>
