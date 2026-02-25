# Mexitory - Infraestructura de Eventos de Usuario

## Descripción General

Este repositorio define la infraestructura en DynamoDB utilizada para capturar eventos de interacción de los usuarios en **Mexitory**.

El propósito de esta tabla es habilitar:

- Análisis de comportamiento
- Recomendaciones personalizadas
- Perfilado de intereses
- Estrategias futuras de ranking basadas en ML

---

## Arquitectura

El sistema de tracking de interacciones se implementa utilizando **Amazon DynamoDB**.

📄 Documentación detallada de arquitectura:  
👉 [Documentación de Infraestructura de Eventos](docs/user-events-infra-documentation.md)

El diseño permite:

- Almacenamiento basado en eventos (sin pérdida por agregación)
- Escalabilidad horizontal automática
- Múltiples patrones de acceso mediante GSIs
- Capacidad de análisis a largo plazo
- Gestión del ciclo de vida de datos mediante TTL

---

## Infraestructura

La infraestructura está definida usando AWS CDK con TypeScript.

Archivo principal del stack:

=> [lib/user-events-infra-stack.ts](lib/user-events-infra-stack.ts)
