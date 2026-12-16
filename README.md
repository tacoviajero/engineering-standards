# Engineering Standards — TacoViajero

Estándares compartidos de ingeniería para los proyectos de software de TacoViajero.

[Versión del conjunto](VERSION) · [Historial de cambios](CHANGELOG.md)

Engineering Standards es un proyecto documental. Un único chat de ChatGPT gestiona, desarrolla, mantiene y versiona el estándar. El modelo de cuatro chats y los cinco documentos locales corresponden a los productos consumidores.

## Políticas globales vigentes

- [Esfuerzo y validación proporcional](policies/effort-validation.md): riesgo, comprobaciones, recursos y cierre.
- [Gobernanza de proyectos](policies/project-governance.md): consulta obligatoria de fuentes, eficiencia del contexto, cuatro chats, autorizaciones, Git, documentación y continuidad.
- [Interfaces y diseño responsive](policies/ui-responsive.md): referencias dimensionales y principios de interfaz.

[Guía de configuración y reconciliación](docs/project-setup.md) y [mantenimiento de estándares](docs/policy-maintenance.md).

## Registro permanente de incidencias

- [Índice de incidencias técnicas](docs/incidents/README.md): errores, evidencia, recuperación, límites del diagnóstico y aprendizajes reutilizables.
- Las pruebas automatizadas deben limpiar los recursos temporales incluso cuando fallen; norma incorporada en la [política global](policies/effort-validation.md).

## Documentación de cada proyecto

Cada repositorio de producto mantiene su documentación propia:

- `AGENTS.md`: instrucciones operativas que Codex debe tener disponibles al ejecutar tareas.
- `PROJECT.md`: descripción del producto, arquitectura, decisiones y estado vigente.
- `docs/validation.md`: verificaciones y comandos específicos de ese proyecto.
- `docs/DECISIONS.md`: decisiones relevantes y sus motivos.
- `docs/BACKLOG.md`: tareas vigentes, aplazadas, cerradas o descartadas.

Las políticas globales establecen principios comunes. Las instrucciones locales detallan su aplicación a cada arquitectura y pueden imponer controles más estrictos, pero no omitir validaciones obligatorias del repositorio o de CI.

## Aplicación y sincronización

Publicar una política en este repositorio **no hace que ChatGPT ni Codex la lean automáticamente**. Ambos deben consultar las fuentes vigentes antes de actuar según la política de gobernanza, y declarar cualquier limitación de acceso. Cada proyecto incorpora las obligaciones operativas esenciales en instrucciones realmente disponibles y enlaza las fuentes canónicas.

Cuando cambie la política global, revisar el impacto e incorporar explícitamente la actualización en cada proyecto. No asumir sincronización automática. Ante contradicciones con instrucciones superiores, requisitos de seguridad o validaciones obligatorias, respetar estos últimos y señalar el conflicto.

## Mejora continua

Las lecciones reutilizables procedentes de proyectos concretos pueden proponerse como cambios a este estándar. No trasladar automáticamente detalles o restricciones específicas de un producto al resto.
