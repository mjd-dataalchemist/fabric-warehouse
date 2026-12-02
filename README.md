# Fabric Warehouse — PoC DP-600

Prueba de concepto de **Microsoft Fabric** orientada a demostrar capacidades relevantes para la certificación **DP-600 (Microsoft Fabric Analytics Engineer)**. El laboratorio cubre el recorrido desde la ingesta de datos desde SQL Server local hasta su transformación en un Warehouse, el modelado dimensional y el análisis con Power BI mediante Direct Lake.

El repositorio sirve como portfolio técnico y laboratorio de aprendizaje. **No pretende ser una arquitectura productiva.**

## Objetivo

Construir una solución analítica sobre la base de datos de ejemplo **WideWorldImporters**, alojada en una instancia local de SQL Server 2022, utilizando Microsoft Fabric Warehouse.

La solución aplica una organización lógica Medallion (Bronze, Silver y Gold), un modelo dimensional Kimball en esquema estrella y un informe de Power BI conectado a un modelo semántico Direct Lake alojado en Fabric.

## Arquitectura implementada

```text
SQL Server 2022 (WideWorldImporters)
              |
       On-premises Data Gateway
              |
       Fabric Data Factory
            Copy Job
              |
       Fabric Warehouse
       Bronze → Silver → Gold
              |
     Modelo dimensional Kimball
              |
    Modelo semántico Direct Lake
       (alojado en Fabric)
              |
      Informe Power BI (PBIP)
```

La organización Medallion se utiliza como patrón lógico de transformación de datos. No debe confundirse con OneLake ni con un tipo concreto de almacenamiento.

### Flujo de datos

1. **Origen:** SQL Server 2022 local con WideWorldImporters.
2. **Conectividad:** gateway local registrado en Fabric y conexión al origen SQL Server.
3. **Ingesta:** Copy Job de Data Factory hacia el esquema `bronze` del Warehouse.
4. **Preparación:** transformaciones SQL en `silver` para limpiar, conformar y deduplicar datos cuando corresponde.
5. **Presentación:** dimensiones y tabla de hechos en `gold`, siguiendo un modelo dimensional en estrella.
6. **Consumo:** modelo semántico Direct Lake creado sobre las tablas Gold e informe Power BI con análisis ejecutivo y temporal.

## Tecnologías y conceptos

- Microsoft Fabric Warehouse.
- Fabric Data Factory y Copy Job.
- On-premises data gateway.
- Arquitectura Medallion: Bronze, Silver y Gold.
- Modelado dimensional Kimball y esquema en estrella.
- SQL para transformación, carga y validación.
- Slowly Changing Dimension Tipo 2 (SCD2), mediante una demostración controlada.
- Modelo semántico de Power BI en modo Direct Lake.
- DAX: medidas, inteligencia temporal y columna calculada.
- Formato de proyecto Power BI PBIP/PBIR y control de versiones con Git.

## Estado de la PoC

| Área | Estado |
|---|---|
| Conectividad con SQL Server mediante gateway | Completada |
| Ingesta de datos en Bronze | Completada |
| Transformaciones Silver | Completadas |
| Dimensiones Gold | Creadas y cargadas |
| `gold.FactSales` | Cargada y validada |
| Validación de integridad referencial y temporal | Completada, sin claves ausentes ni versiones temporales incorrectas |
| Demostración controlada de SCD Tipo 2 | Completada |
| Modelo semántico Direct Lake | Creado en Fabric |
| Relaciones y medidas DAX | Configuradas |
| Informe Power BI | Creado, con dos páginas |
| Proyecto del informe en formato PBIP | Incorporado al repositorio |
| Seguridad analítica RLS/OLS en el modelo semántico | Pendiente de implementar y probar |

## Capas de datos y volumen

La carga Bronze contiene **12 tablas y 313.785 filas**. Las cifras principales de las capas Silver y Gold son:

| Tabla | Filas |
|---|---:|
| `silver.Customers` | 663 |
| `silver.Products` | 227 |
| `silver.Orders` | 73.595 |
| `silver.OrderLines` | 231.412 |
| `gold.DimDate` | 1.247 |
| `gold.DimCustomer` | 664 |
| `gold.DimProduct` | 227 |
| `gold.DimSalesperson` | 10 |
| `gold.FactSales` | 231.412 |

Las cifras corresponden a la ejecución documentada de esta PoC.

## Modelo dimensional Gold

La tabla de hechos tiene una granularidad de **una fila por línea de pedido (`OrderLineID`)**.

- `gold.FactSales`: hechos de ventas, cantidades, precios e importes.
- `gold.DimDate`: dimensión calendario.
- `gold.DimCustomer`: dimensión cliente con versionado SCD Tipo 2.
- `gold.DimProduct`: dimensión producto.
- `gold.DimSalesperson`: dimensión vendedor.

`OrderID` se conserva en `FactSales` como dimensión degenerada.

Las relaciones del modelo semántico son de uno a varios, con filtrado desde las dimensiones hacia `FactSales`, utilizando las claves sustitutas de las dimensiones.

### Demostración SCD Tipo 2

Se realizó una demostración controlada sobre `CustomerID = 1`:

- Se cerró la versión inicial con fecha de fin **2026-11-19**.
- Se insertó una nueva versión con fecha de inicio **2026-11-20**.
- La versión anterior quedó marcada como no actual y la nueva como actual.
- La nueva versión utiliza `CustomerKey = 664`.

La validación temporal de `FactSales` obtuvo **0 ventas sin versión temporal de cliente válida** y **0 asignaciones a una versión incorrecta**.

**Alcance:** es una demostración manual y controlada, ejecutada sin modificar el origen ni la capa Silver. No representa un proceso ETL genérico automatizado de detección y aplicación incremental de cambios SCD2.

## Modelo semántico y Power BI

El modelo semántico `SM_Ventas_DirectLake` se creó en Microsoft Fabric sobre las tablas Gold. Incluye las dimensiones de fecha, cliente, producto y vendedor relacionadas con `FactSales`, así como medidas DAX para ventas, impuestos, pedidos, unidades y análisis temporal.

El informe contiene dos páginas:

1. **Resumen Ejecutivo:** indicadores principales, evolución mensual de ventas, análisis por marca, productos, vendedores y clientes.
2. **Análisis temporal:** comparación con el año anterior, variación porcentual y evolución temporal.

Como parte del tratamiento de calidad para el análisis, se creó en el modelo semántico la columna calculada `Brand Display`, que muestra **«Sin marca informada»** cuando el origen no proporciona marca.

### Qué contiene y qué no contiene el proyecto PBIP

El repositorio incluye el proyecto del **informe** Power BI en formato PBIP/PBIR, dentro de `powerbi/Ventas/`.

El informe utiliza una **conexión dinámica** al modelo semántico remoto `SM_Ventas_DirectLake`, que permanece alojado en Fabric. Por tanto:

- El PBIP versiona las definiciones del informe, sus páginas y visualizaciones.
- El modelo semántico remoto, sus medidas y sus relaciones no están incluidos como un proyecto local `*.SemanticModel`.
- Para reproducir la experiencia completa se necesita acceso al workspace de Fabric y al modelo semántico publicado.

## Estructura del repositorio

```text
fabric-warehouse/
├── README.md
├── RESUMEN-SCD-TIPO-2.md
├── .gitignore
├── docs/
│   ├── architecture/
│   │   ├── arquitectura-general.md
│   │   ├── decisiones-tecnicas.md
│   │   ├── gateway-setup.md
│   │   ├── modelo-dimensional.md
│   │   └── scd-tipo-2.md
│   ├── evidencias-arquitectura.md
│   └── images/
│       └── gateway/
├── powerbi/
│   └── Ventas/
│       ├── Ventas.pbip
│       └── Ventas.Report/
│           ├── .platform
│           ├── definition.pbir
│           ├── definition/
│           └── semanticModelDiagramLayout.json
├── screenshots/
│   ├── architecture/
│   ├── data-factory/
│   ├── power-bi/
│   └── warehouse/
└── sql/
    ├── bronze/
    ├── silver/
    └── gold/
```

- `sql/`: scripts SQL de transformación, creación y validación de las capas Silver y Gold, incluida la demostración SCD2.
- `docs/`: documentación técnica, arquitectura y decisiones de diseño.
- `screenshots/`: evidencias visuales de la configuración y los resultados en Fabric y Power BI.
- `powerbi/`: proyecto PBIP del informe de ventas.
- `RESUMEN-SCD-TIPO-2.md`: resumen de la demostración de versionado de clientes.

## Decisiones y limitaciones conocidas

- **Certificado TLS:** la conexión de desarrollo con SQL Server se configuró sin validar la confianza del certificado debido a un problema con el certificado local. Es una concesión exclusiva del laboratorio; en producción se debe configurar y validar correctamente el certificado.
- **RLS en origen:** para completar la extracción de datos de ejemplo se deshabilitó temporalmente una política RLS en el origen. Esta decisión es únicamente para la PoC. En un entorno real se debe preservar la seguridad del origen y definir una estrategia de acceso autorizada de extremo a extremo.
- **Duplicados en Bronze:** `StockItems` contiene 681 filas correspondientes a 227 identificadores de producto, debido a cargas repetidas en modo append. `silver.Products` deduplica los productos para obtener 227 registros. Esto ilustra la necesidad de controlar la estrategia de refresco e idempotencia de las cargas.
- **Marcas ausentes:** el origen contiene valores `NULL` en la marca de muchos productos. Se conserva el dato de origen y se presenta como «Sin marca informada» mediante `Brand Display` en el modelo semántico; no se inventan marcas.
- **SCD2:** la demostración está limitada a un cambio controlado y no implementa un mecanismo incremental genérico.
- **Seguridad de consumo:** la configuración y validación de RLS/OLS en el modelo semántico no forman parte del alcance completado.
- **Modelo semántico remoto:** el informe PBIP depende del modelo Direct Lake publicado en Fabric; el repositorio no contiene una definición local de ese modelo semántico.

Las decisiones se han simplificado deliberadamente para mantener el foco en las capacidades de Fabric y los objetivos de aprendizaje de DP-600.

## Evidencias y documentación

Consulta `docs/` para la documentación de arquitectura y decisiones técnicas. La carpeta `screenshots/` contiene capturas de las principales fases de configuración, ingesta, Warehouse y Power BI.

## Posibles ampliaciones

La PoC cubre el flujo principal de ingesta, transformación, modelado y consumo. Como siguientes mejoras, fuera del alcance completado, se podrían abordar:

1. Automatizar la detección y aplicación incremental de cambios SCD Tipo 2.
2. Implementar y probar RLS/OLS en el modelo semántico y revisar la seguridad de extremo a extremo.
3. Incorporar el proyecto del modelo semántico al control de versiones, si se cambia a un flujo de desarrollo que permita versionar sus definiciones.
4. Ampliar las pruebas de calidad, supervisión, rendimiento y recuperación.
5. Documentar comparativas de costes y rendimiento frente a un DWH tradicional on-premises.

## Aviso

Proyecto educativo y demostrativo. No utilizar como solución productiva sin revisar seguridad, gobierno del dato, calidad, supervisión, rendimiento, recuperación, disponibilidad y costes de capacidad.
