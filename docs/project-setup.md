# Guía de configuración y reconciliación de proyectos

Aplicar al crear un proyecto, reorganizarlo o recuperar un estado incierto. Adaptar profundidad y etapas a la madurez, arquitectura y riesgo; una configuración nueva sin historial o producción no requiere inventar antecedentes ni realizar auditorías sin objeto.

Consultar primero [gobernanza](../policies/project-governance.md), [esfuerzo y validación](../policies/effort-validation.md) y, cuando aplique, [interfaces responsive](../policies/ui-responsive.md).

## Etapas

| Etapa | Actividad y resultado esperado |
| --- | --- |
| 01 — Auditoría inicial | Identificar repositorio, ramas, commits, versiones, arquitectura, documentación, entornos y trabajo local pendiente. No modificar durante la auditoría. |
| 02 — Roles y responsabilidades | Establecer cuatro chats, propietario, nombres reales de proyecto y chats, capacidades, autorizaciones y handoffs. |
| 03 — Registro de decisiones | Recuperar decisiones relevantes y contrastarlas con código existente. Crear o actualizar docs/DECISIONS.md sin inventar antecedentes. |
| 04 — Base funcional | Identificar código aprobado y, si existe producción, revisión realmente instalada. Registrar diferencias de entornos y evidencia. |
| 05 — Reconciliación de Git | Preservar trabajo, resolver divergencias y retirar ramas descartadas sólo con autorización. No recuperar propuestas antiguas automáticamente. |
| 06 — Documentación técnica | Actualizar AGENTS.md, PROJECT.md y docs/validation.md conforme a arquitectura real; establecer referencias de interfaz aplicables. |
| 07 — Política de versiones | Definir numeración, etiquetas, registros, compilaciones, distribución y requisitos de entrega del producto. |
| 08 — Consolidación de pendientes | Contrastar solicitudes anteriores con código vigente; crear o actualizar docs/BACKLOG.md y retirar tareas ya implementadas o descartadas. |

## Condiciones de cierre

- Base de desarrollo identificada y diferencias relevantes entre entornos documentadas.
- Responsabilidades y autorizaciones definidas.
- Cinco documentos principales disponibles, enlazados y consultables; decisiones relevantes registradas y backlog actualizado.
- Conflictos de configuración resueltos o identificados; ningún bloqueo que impida continuar.

La configuración no busca corregir todos los defectos, implementar funcionalidades, publicar una versión o desplegar automáticamente. Registrar problemas descubiertos para intervenciones posteriores salvo autorización específica. Las etapas sin aplicación pueden marcarse como tales. No repetir la configuración cada sesión: consultar las fuentes vigentes y continuar desde el estado registrado.

## Adopción en repositorios existentes

Seguir [mantenimiento de estándares](policy-maintenance.md). Revisar individualmente qué obligaciones y documentos faltan; no abrir cinco intervenciones idénticas por rutina. Registrar en PROJECT.md la versión de Engineering Standards adoptada y su referencia conforme al procedimiento de mantenimiento. Preservar las funciones y particularidades existentes. La adopción documental no autoriza rediseños, refactorizaciones ni despliegues.
