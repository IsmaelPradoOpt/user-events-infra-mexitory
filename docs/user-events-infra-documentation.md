# Documentación de la infraestructura de eventos de usuario

Este documento describe en detalle la configuración de la tabla DynamoDB utilizada para almacenar eventos de clic y búsqueda de usuarios en la aplicación. Se explica la razón de cada atributo y se justifica el diseño desde la perspectiva de patrones de acceso, escalabilidad y requisitos funcionales.

---

## 1. Visión general

La tabla `UserEvents` está diseñada para capturar eventos generados por la actividad de los usuarios, como clics en la interfaz y búsquedas dentro de la aplicación. Cada evento necesita ser recuperable de múltiples maneras: por tipo de evento, por entidad afectada y por usuario. Además se requiere retención a largo plazo con capacidad de restauración, eliminación automática de registros antiguos y facturación a demanda.

El stack CDK se define en `lib/user-events-infra-stack.ts` y expone la tabla como una propiedad pública para que otros recursos puedan usarla.

---

## 2. Explicación línea a línea del código

A continuación se presenta el fragmento de código original con comentarios breves y precisos que documentan cada línea. Estos comentarios no modifican el código pero ayudan a entender su propósito.

```typescript
import * as cdk from 'aws-cdk-lib';              // Importa el núcleo de CDK
import { Construct } from 'constructs';            // Tipo base para constructos
import * as dynamodb from 'aws-cdk-lib/aws-dynamodb'; // Biblioteca de DynamoDB

export class UserEventsInfraStack extends cdk.Stack { // Define la pila de infraestructura
  public readonly userEventsTable: dynamodb.Table;   // Exposición de la tabla como propiedad pública

  constructor(scope: Construct, id: string, props?: cdk.StackProps) {
    super(scope, id, props);                         // Llama al constructor padre

    this.userEventsTable = new dynamodb.Table(this, 'UserEventsTable', {
      tableName: 'UserEvents',                       // Nombre explícito de tabla
      partitionKey: {                                // Clave de partición primario
        name: 'PK',                                  // Atributo genérico para patrón de acceso
        type: dynamodb.AttributeType.STRING,         // Usamos cadena para flexibilidad
      },
      sortKey: {                                     // Clave de ordenación
        name: 'SK',                                  // Permite composiciones de tipos/hora
        type: dynamodb.AttributeType.STRING,
      },
      billingMode: dynamodb.BillingMode.PAY_PER_REQUEST, // Facturación bajo demanda para picos variables
      removalPolicy: cdk.RemovalPolicy.RETAIN,       // Mantener datos cuando la pila se elimine
      timeToLiveAttribute: 'ttl',                    // TTL para expiración automática de eventos viejos
      pointInTimeRecovery: true,                     // Habilita recuperación de punto en el tiempo
    });

    // GSI 1: Eventos por tipo
    this.userEventsTable.addGlobalSecondaryIndex({
      indexName: 'GSI1_EventType_Timestamp',         // Convenio de nombre que indica el orden
      partitionKey: {
        name: 'GSI1PK',                             // Usado para almacenar el "eventType"
        type: dynamodb.AttributeType.STRING,
      },
      sortKey: {
        name: 'GSI1SK',                             // Contendrá el timestamp para ordenar cronológicamente
        type: dynamodb.AttributeType.STRING,
      },
      projectionType: dynamodb.ProjectionType.ALL,   // Proyección completa para flexibilidad de consulta
    });

    // GSI 2: Interacciones por entidad
    this.userEventsTable.addGlobalSecondaryIndex({
      indexName: 'GSI2_Entity_Timestamp',           // Consulta de todos los eventos asociados a una entidad
      partitionKey: {
        name: 'GSI2PK',                             // Clave para almacenar el identificador de la entidad
        type: dynamodb.AttributeType.STRING,
      },
      sortKey: {
        name: 'GSI2SK',                             // Timestamp para ordenación
        type: dynamodb.AttributeType.STRING,
      },
      projectionType: dynamodb.ProjectionType.ALL,
    });

    // GSI 3: Usuario + tipo de evento
    this.userEventsTable.addGlobalSecondaryIndex({
      indexName: 'GSI3_User_EventType_Timestamp',    // Permite filtrar por usuario y tipo de evento
      partitionKey: {
        name: 'GSI3PK',                             // Compuesto de userId#eventType o similar
        type: dynamodb.AttributeType.STRING,
      },
      sortKey: {
        name: 'GSI3SK',                             // Timestamp para orden cronológico
        type: dynamodb.AttributeType.STRING,
      },
      projectionType: dynamodb.ProjectionType.ALL,
    });

    new cdk.CfnOutput(this, 'UserEventsTableName', {
      value: this.userEventsTable.tableName,        // Salida para referenciar el nombre de tabla
    });
  }
}
```

---

## 3. Justificación de cada configuración

### Nombre de la tabla (`tableName`)
Definir un nombre explícito `UserEvents` evita sufijos aleatorios generados por CDK y facilita la integración con otros servicios o scripts externos.

### Claves primarias (`PK`, `SK`)
- **PK** (Partition Key): se mantuvo genérico para permitir distintos tipos de ítem (por ejemplo, `USER#123` o `ENTITY#abc`).
- **SK** (Sort Key): encadena información secundaria como el timestamp o el tipo de evento, posibilitando consultas por rango dentro de una partición.

Este patrón facilita un modelo polimórfico y escalable donde un solo ítem puede representar diferentes categorías de eventos.

### Billing Mode: PAY_PER_REQUEST
Los eventos de clic/búsqueda son altamente variables en volumen. La facturación por petición elimina la necesidad de estimar la capacidad y ajustarla manualmente. Con cargas esporádicas o picos inesperados, este modo mantiene los costos bajos pues sólo se paga por las lecturas/escrituras reales.

### Removal Policy: RETAIN
Dado que los datos de eventos pueden ser valiosos para auditoría y análisis histórico, se evita la eliminación accidental al destruir la pila. Retener la tabla permite realizar migraciones o inspecciones post-mortem sin perder información.

### Time To Live (`ttl`)
Configurado para limpiar automáticamente los registros viejos (por ejemplo, después de 90 días) sin intervención manual, reduciendo costos de almacenamiento. El atributo `ttl` se calcula en segundos desde la época Unix y se puede ajustar según las políticas de retención.

### Point‑in‑Time Recovery
Habilita restaurar la tabla a cualquier momento en los últimos 35 días, protegiendo contra borrados accidentales o corrupción de datos. Combina bien con la política de retención y es crucial para incidentes donde se necesite volver al estado justo antes de una inserción masiva fallida.

### Costos y beneficios de la infraestructura
Además de lo mencionado, esta configuración asegura:

- **Costos bajos por escala**: bajo demanda evita la provisión de capacidad y el sobrecoste por aprovisionamiento excesivo.
- **Operación sencilla**: sin necesidad de ajustar `ReadCapacity`/`WriteCapacity` manualmente.
- **TTL eficiente**: automatiza la purga de datos obsoletos, manteniendo la tabla ligera y reduciendo facturación por almacenamiento.
- **Alta disponibilidad** y **recuperación**: PITR y eliminación de la pila conservan datos críticos.

### Ejemplos de ítems (JSON)
A continuación se presentan ejemplos representativos de registros que podrían escribirse en la tabla. Estos ilustran la estructura de los atributos y cómo se usan las claves y metadatos.

```json
{
  "PK": "USER#123",
  "SK": "EVENT#2026-02-25T18:32:12.123Z#uuid",

  "userId": "123",
  "eventId": "uuid",
  "eventType": "SEARCH",
  "entityType": "PRODUCT",

  "entityId": null,        // solo para CLICK
  "searchQuery": "manzana",   // solo para SEARCH

  "metadata": {
    "category": "tecnologia",
    "source": "home",
    "position": 3
  },

  "createdAt": "2026-02-25T18:32:12.123Z",

  // Para futuras analíticas
  // Duración de 1 año de vida del item
  "ttl": 1793382400
}
```

```json
{
  "PK": "USER#123",
  "SK": "EVENT#2026-02-25T18:45:00.000Z#uuid2",

  "userId": "123",
  "eventId": "uuid2",
  "eventType": "CLICK",
  "entityType": "SERVICE",

  "entityId": "serv-789",
  "searchQuery": null,

  "metadata": {
    "category": "consultoria",
    "source": "search_page",
    "position": 1
  },

  "createdAt": "2026-02-25T18:45:00.000Z",
  "ttl": 1793382400
}
```

Estos ejemplos muestran cómo:

- La **clave primaria** combina identificador de usuario con un prefijo `EVENT` y un timestamp + UUID para garantizar unicidad y orden cronológico.
- Atributos específicos, como `entityId` y `searchQuery`, solo aparecen según el tipo de evento.
- `metadata` es un mapa libre para añadir información contextual útil para análisis posteriores.
- `ttl` se calcula en segundos y permite que DynamoDB expire el item automáticamente.

### Índices Secundarios Globales (GSIs)
DynamoDB permite consultas eficaces a través de GSIs. Cada índice responde a un patrón de acceso concreto:

1. **GSI1_EventType_Timestamp**
   - *Partición*: tipo de evento (`click`, `search`, etc.).
   - *Ordenación*: timestamp para consultas cronológicas (últimos eventos, etc.).
   - *Uso*: estadísticas por tipo, dashboards de actividad, alertas.

2. **GSI2_Entity_Timestamp**
   - *Partición*: `entityId` (p.ej., el recurso sobre el que se hizo clic).
   - *Ordenación*: timestamp.
   - *Uso*: seguimiento de interacciones con una entidad específica (p.ej., posts en un feed).

3. **GSI3_User_EventType_Timestamp**
   - *Partición*: combinación de `userId` y `eventType` para consultar eventos de un usuario por categoría.
   - *Ordenación*: timestamp para ver el historial de ese tipo de evento.
   - *Uso*: análisis de comportamiento individual, segmentación personalizada.

La proyección `ALL` se elige para que las consultas no requieran lectura adicional de la tabla base; aunque consume más almacenamiento, evita lecturas extra en cargas analíticas.

### Output de CloudFormation
La salida `UserEventsTableName` expone el nombre de la tabla para otros stacks o procesos de CI/CD.

---

## 4. Consideraciones operativas y de diseño

- **Escalabilidad**: la combinación de claves y GSIs permite escalar horizontalmente con millones de eventos diarios.
- **Costos**: el modo bajo demanda y el TTL minimizan costos de capacidad y almacenamiento.
- **Seguridad**: se recomienda aplicar políticas IAM restringidas y cifrado en reposo (no mostrado en el snippet pero fácil de agregar).
- **Auditoría y cumplimiento**: la política de retención y el PITR facilitan cumplir con requerimientos legales de conservación de logs.

---

## 5. Próximos pasos sugeridos

1. Añadir etiquetas (tags) a la tabla y a los índices para facturación y gobernanza.
2. Implementar métricas de CloudWatch personalizadas para monitorizar el uso de cada GSI.
3. Evaluar el uso de Streams de DynamoDB si se requiere procesar eventos en tiempo real.

---

Este documento proporciona una base sólida para justificar el diseño de la tabla a stakeholders y compañeros técnicos. La combinación de explicaciones detalladas y comentarios de código asegura que tanto los desarrolladores como los arquitectos comprendan el propósito de cada elemento de la infraestructura.