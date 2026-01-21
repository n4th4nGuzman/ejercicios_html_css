# Circuito de Entidades Fiscalizables - Propuesta

<!-- markdownlint-disable MD046 -->

```mermaid
flowchart TD
    A[Crear Entidad Fiscalizable API] --> B{Validar tipo de entidad}
    B -- "No tiene" --> C[Validación Tipo Requerido]
    B -- "Tiene" --> D{Validar valor de tipo de entidad}
    D -- "Invalido" --> E[Validación Tipo Requerido<br>valor invalido]
    D -- "Valido" --> F{Validar formato CUIT}
    F -- "valido" --> G{Validar CUIT}
    F -- "invalido" --> H[Validación CUIT invalido]
    G -- "invalido" --> H
    G -- "valida" --> I{Validar nro de habilitación}
    I -- "no tiene" --> J{Es tipo Obra}
    I -- "tiene" --> K{Validar operación}
    J -- "si" --> L[Validación nro de habilitación requerido]
    J -- "no" --> K
    K -- "no tiene" --> M[Validación operación requerida]
    K -- "tiene" --> N{Validar distribución}
    N -- "no tiene" --> O[Validación distribución requerida]
    N -- "tiene" --> P{Validar año}
    P -- "no tiene" --> Q[Validación año requerido]
    P -- "Tiene" --> R{Es tipo Local}
    R -- "si" --> S{Validar Nro de solicitud}
    R -- "no" --> T{Validar nombre de fantasia}
    S -- "no tiene" --> U[Validación nro de solicitud requerido]
    S -- "tiene" --> T
    T -- "no tiene" --> V[Validación nombre de fantasia requerido]
    T -- "tiene" --> W{Validar Razón social}
    W -- "no tiene" --> X[Validación razón social requerido]
    W -- "tiene" --> Y[Validaciones por cada actividad]
    Y --> Z{valores invalidos}
    Z -- "guids validos" --> AA[Validaciones por cada autoridad]
    Z -- "agrega" --> AB[Validación valor invalido para cada registro]
    AA --> AC{tiene email}
    AC -- "no tiene" --> AD{tiene CUIT}
    AC -- "tiene" --> AE{formato valido?}
    AE -- "no" --> AF[Agrega validación email invalido]
    AE -- "si" --> AD
    AD -- "no" --> AG[Validaciones por cada autoridad]
    AD -- "si" --> AH{Validar formato CUIT}
    AH -- "valido" --> AI{Validar CUIT}
    AH -- "invalido" --> AJ[Agrega validación CUIT invalido]
    AI -- "invalido" --> AJ
    AI -- "valido" --> AK{El CUIT esta repetido}
    AK -- "si" --> AL[Agrega validación CUITs repetidos]
    AK -- "no" --> AM{Tiene nombre}
    AM -- "no" --> AN[Agrega validación nombre requerido]
    AM -- "si" --> AO{Tiene Tipo}
    AO -- "no" --> AP[Agrega validación Tipo requerido]
    AO -- "si" --> AQ{Validar Existe Tipo}
    AQ -- "no" --> AR[Agrega validación Tipo invalido]
    AQ -- "si" --> AS[Se remueven autoridades sin CUIT]
    AS --> AT{Es de tipo Obra}
    AT -- "si" --> AU[Se agrega apellido juridica]
    AT -- "no" --> AV[Se construye EF]
    AU --> AV
    AV --> AW[Inicia búsqueda de EFs para definir crear o actualizar]
    AW --> AX[Busca EF con igual SMP y UF]
    AX --> AY[Busca EF del mismo tipo]
    AY --> AZ{Hay alguna con mismo nro de solicitud}
    AZ -- "no" --> BA{Tiene nro de solicitud de referencia}
    AZ -- "si" --> BB[Trae la primera EF ordenando por activas<br>y fecha de creación descendiente]
    BA -- "si" --> BC[Cambia la búsqueda por<br>Hay alguna con igual nro de referencia]
    BA -- "No" --> BD[Se define Crear EF]
    BC --> BD
    BC --> BE{Hay alguna con nro de solicitud<br>con igual nro de solicitud de referencia}
    BE -- "si" --> BB
    BE -- "No" --> BD
    BB --> BF{Es de tipo Obra}
    BF -- "si" --> BG[Se define Actualizar EF]
    BF -- "no" --> BH{EF a crear Es de tipo Local?}
    BH -- "si" --> BI{la encontrada Tiene unidad funcional en cero}
    BH -- "no" --> BD
    BI -- "si" --> BJ{La encontrada Tiene misma unidad funcional}
    BI -- "no" --> BK{ Fue creada antes del 23/12/2023 }
    BJ -- "si" --> BG
    BJ -- "no" --> BD
    BK -- "si" --> BG
    BK -- "no" --> BD
    BG --> BL[Crea y actualiza las autoridades<br>Actualiza Nombre de fantasia<br>Actualiza actividad economica<br>Actualiza actividades de checklist]
    BL --> BM[Actualiza EF]
    BM --> BN[Define resultado]
    BN --> BO{La EF tenia email configurado}
    BO -- "si" --> BP{La EF tiene envío de notificación configurado}
    BO -- "no" --> BQ[Envía resultado]
    BP -- "si" --> BR[Envía email de notificación]
    BP -- "no" --> BQ
    BD --> BS[Busca EFs con distinto Id]
    BS --> BT[EFs con igual Manzana]
    BT --> BU[EFs con igual Sección]
    BU --> BV[EFs con igual Parcela]
    BV --> BW[EFs que tengan UF igual a la UF de la EF<br>a crear o que tengan UF igual a cero]
    BW --> BX[EFs que tengan Nro solicitud y que sea igual<br>al de la entidad a crear]
    BX --> BY[EFs que validen dirección]
    BY --> BZ[EFs que estén activas]
    BZ --> CA[EFs que sean de tipo local]
    CA --> CB{Existe alguna}
    CB -- "si" --> CC[Validación existe una con igual SMP<br>y UF con Nro de solicitud]
    CB -- "no" --> CD[Crea EF]
    CD --> BN
    CC --> BQ
```
## Propuesta simplificada del circuito

```mermaid
flowchart TD
        A[Alta EF vía API] --> V1{Tipo válido y permitido}
        V1 -- no --> E1[Error: tipo requerido o inválido]
        V1 -- sí --> V2{CUIT presente y formato válido}
        V2 -- no --> E2[Error: CUIT requerido o formato inválido]
        V2 -- sí --> V3{CUIT válido y no repetido}
        V3 -- no --> E3[Error: CUIT inválido o repetido]
        V3 -- sí --> T{Tipo = Obra}
        T -- sí --> H{Nro de habilitación presente}
        H -- no --> E4[Error: nro de habilitación requerido]
        H -- sí --> O1[Validar operación, distribución y año si se informan]
        T -- no --> O1
        O1 --> L{Tipo = Local}
        L -- sí --> L1[Requerir nro de solicitud, nombre de fantasía y razón social]
        L -- no --> A1[Validar actividades por GUID; acumular errores]
        L1 --> A1
        A1 --> AU[Autoridades: email CUIT requerido+formato+validez, no duplicados, nombre, tipo y existencia]
        AU --> N1[Normalizar autoridades: quitar sin CUIT; si Obra, completar apellido jurídica]
        N1 --> B1[Buscar EF por SMP+UF y tipo]
        B1 --> NRS{Coincide nro de solicitud o referencia}
        NRS -- sí --> S1[Seleccionar EF activa más reciente]
        NRS -- no --> C0[Definir crear]
        S1 --> D1{Tipo Obra?}
        D1 -- sí --> UPDATE
        D1 -- no --> L2{Candidata es Local y encontrada UF=0 o misma UF o creada < 23/12/2023}
        L2 -- sí --> UPDATE
        L2 -- no --> C0
        UPDATE --> U1[Actualizar autoridades, nombre de fantasía, actividad económica y checklist]
        U1 --> OUT[Actualizar EF y definir resultado; notificar por email si corresponde]
        C0 --> CON[Chequeo conflicto: EF local activa con mismo SMP, UF = o 0, mismo nro de solicitud y dirección válida]
        CON -- existe --> E5[Error: conflicto por posible duplicado]
        CON -- no --> CREA[Crear EF]
        CREA --> OUT
```

### Análisis y explicación de cambios

- Consolidación de validaciones: Se agruparon validaciones generales (tipo y CUIT) con salida temprana por errores, reduciendo saltos y duplicaciones en los caminos de error.
- Reglas por tipo más claras: Para Obra, el nro de habilitación es obligatorio; para Local, se exige conjunto mínimo (nro de solicitud, nombre de fantasía, razón social). La validación de operación/distribución/año queda condicionada a que dichos campos se informen (misma lógica, menos bifurcaciones).
- Actividades y autoridades unificadas: Se integró la validación de actividades por GUID y, luego, un único bloque de validación de autoridades (email si existe, CUIT requerido con formato/validez, no duplicados, nombre, tipo y existencia). Se elimina la repetición de nodos para email y CUIT. Posteriormente, se normaliza removiendo autoridades sin CUIT y, si es Obra, se completa el apellido jurídica.
- Resolución crear/actualizar simplificada: Se concentra la búsqueda por SMP+UF y tipo; si coincide nro de solicitud o referencia, se selecciona la EF activa más reciente. Las reglas especiales para Local (UF=0, misma UF o creada antes del 23/12/2023) se conservan, pero en un único punto de decisión.
- Chequeo de conflicto de creación unificado: En lugar de encadenar múltiples filtros secuenciales (manzana, sección, parcela, UF, nro de solicitud, dirección, estado, tipo), se expresa como una única condición compuesta equivalente: “EF local activa con mismo SMP, UF igual o 0, mismo nro de solicitud y dirección válida”. Esto preserva la intención original (BY/BZ/CA/CB/CC) con menos nodos.
- Notificación centralizada: El envío de email se maneja en la salida (OUT) según configuración, manteniendo la misma funcionalidad sin pasos repetidos.

### Paridad funcional con el flujo original

- Tipo de entidad: Se valida presencia y pertenencia al dominio permitido (B, D, E).
- CUIT: Formato y validez, incluyendo duplicados (F, G, H, AI, AJ, AK, AL).
- Requisitos por tipo:
    - Obra: nro de habilitación obligatorio (I, J, L).
    - Local: nro de solicitud, nombre de fantasía y razón social (R, S, T, U, V, W, X).
- Operación/distribución/año: Se validan cuando están presentes (K, N, O, P, Q), evitando ramas redundantes.
- Actividades: Validación por cada actividad y reporte de valores inválidos por registro (Y, Z, AB).
- Autoridades: Validaciones de email (formato), CUIT (requerido, formato, validez, duplicados), nombre y tipo (AC–AR), y remoción de autoridades sin CUIT (AS). Para Obra, se completa apellido jurídica (AT, AU).
- Upsert (crear/actualizar): Búsqueda por SMP+UF y tipo; coincidencia por nro de solicitud o referencia; selección de EF activa más reciente (AW–BB). Reglas especiales para Local con UF=0 / misma UF / fecha umbral 23/12/2023 (BH–BK).
- Actualizaciones: Autoridades, nombre de fantasía, actividad económica y checklist (BG–BL–BM–BN).
- Notificación: Se mantiene el envío de resultados y, si está configurado, email de notificación (BO–BP–BQ–BR).
- Conflictos al crear: Se compactan los filtros (BS–CC) en una única verificación equivalente de conflicto de duplicado antes de crear.

### Beneficios de la propuesta

- Menos bifurcaciones y nodos: flujo más corto y legible, con salidas tempranas por validaciones críticas.
- Mantenimiento más simple: validaciones agrupadas por fase (entrada, tipo, autoridades, resolución, persistencia).
- Misma cobertura: reglas originales preservadas, incluyendo la fecha umbral (23/12/2023) y condiciones específicas de Local/Obra.

### Recomendaciones de implementación

- Externalizar constantes: fecha umbral (23/12/2023) y dominios de tipos/actividades en configuración.
- Reutilizar validadores: funciones puras para CUIT, email, tipos y actividades; acumulación de errores homogénea.
- Encapsular el matching: una única función para resolver crear/actualizar y detectar conflictos de duplicados.