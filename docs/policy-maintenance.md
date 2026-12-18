# Mantenimiento del estándar global

## Fuente canónica y alcance

Las políticas obligatorias se mantienen **una sola vez** en la rama main de este repositorio:

- [Esfuerzo y validación proporcional](../policies/effort-validation.md): todos los proyectos.
- [Gobernanza](../policies/project-governance.md): todos los proyectos.
- [Interfaces responsive](../policies/ui-responsive.md): proyectos con interfaz gráfica.

La [guía de configuración](project-setup.md) se aplica a altas y reconciliaciones.

Los cinco repositorios consumidores son:

- `tacoviajero/cheeky-van-app`
- `tacoviajero/tizon`
- `tacoviajero/liga-maestra`
- `tacoviajero/taco-viajero`
- `tacoviajero/360tours-studio`

Cada proyecto conserva cinco documentos: AGENTS.md, PROJECT.md, docs/validation.md, docs/DECISIONS.md y docs/BACKLOG.md. **No copiar íntegramente las políticas globales**: enlazarlas y mantener las obligaciones esenciales necesarias cuando el agente no pueda consultarlas.

Una referencia desde AGENTS.md a una URL no significa que ChatGPT o Codex la descarguen automáticamente. Es obligatorio consultar los documentos y políticas vigentes conforme a la sección 1 de gobernanza antes de actuar; informar limitaciones de acceso y detener la parte afectada si falta una regla o referencia imprescindible.

## Versionado de Engineering Standards

[VERSION](../VERSION) contiene una sola línea X.Y.Z para todo el conjunto. Las políticas carecen de numeración independiente. La primera versión oficial es 1.0.0. En una rama de propuesta, el número identifica la versión candidata hasta que el propietario apruebe el resultado y se integre en `main`.

| Componente | Cuándo cambiarlo | Ejemplo desde 1.2.3 |
| --- | --- | --- |
| X | Cambio generacional que sustituye el modelo de trabajo o exige reorganizar los proyectos. | 2.0.0 |
| Y | Ampliación relevante que conserva el modelo, como una nueva política común. | 1.3.0 |
| Z | Corrección menor o aclaración que mantiene el alcance de las obligaciones. | 1.2.4 |

Evaluar los cambios acumulados desde la última versión oficial. Incrementar el componente de mayor impacto y reiniciar a cero los que estén a su derecha. Varios commits pueden formar una versión. Conservar las entradas anteriores del [historial](../CHANGELOG.md).

El chat único de Engineering Standards consulta en GitHub README, este documento, VERSION, CHANGELOG y las políticas afectadas. Compara la propuesta con `main`, justifica el número y actualiza VERSION y CHANGELOG.md en la misma propuesta de versión. Antes de integrar, comprobar que el número coincide con la entrada más reciente, revisar el diff, los enlaces y el impacto por consumidor. La aprobación de la integración no autoriza etiquetas ni releases.

## Registro de adopción

Cada consumidor registra en `PROJECT.md` una línea con la versión efectivamente adoptada y un enlace al commit de Engineering Standards en `main` que la publicó. Por ejemplo, el texto del enlace para la primera versión será **Engineering Standards adoptado — 1.0.0**. Mantener este dato separado de la versión comercial.

Comparar el registro con VERSION en `main` y revisar las entradas posteriores del historial. Si falta evidencia, indicar «adopción pendiente de verificar». Si la actualización es parcial, conservar la última versión comprobada y registrar las diferencias en `docs/BACKLOG.md`. Consultar siempre las políticas vigentes y señalar conflictos antes de actuar. Actualizar el registro al completar la revisión y los ajustes aplicables, sin exigir una PR exclusiva por cada errata.

## Procedimiento para actualizar la política

1. Proponer el cambio en una PR de **este repositorio**. Distinguir una aclaración editorial de una modificación de obligaciones.
2. Revisar el cambio respecto de la política anterior. Si es editorial y no modifica el significado de las instrucciones locales, **no abrir cinco PR por costumbre**.
3. Si cambia una obligación resumida en `AGENTS.md`, preparar sólo las PR puntuales necesarias en los proyectos afectados; preservar todas sus reglas específicas. No hacer merges en repositorios consumidores sin aprobación.
4. Si el cambio exige nuevos comandos de prueba o criterios técnicos, actualizar sólo los `docs/validation.md` de los proyectos relevantes.
5. Verificar que las políticas canónicas y los enlaces siguen accesibles y que no hay contradicciones materiales. Registrar qué repositorios requieren actualización y cuáles no. La adopción de una política nueva no autoriza modificar funcionalidades.
6. GESTIÓN diseña y valida una única propuesta documental por consumidor afectado, incluyendo el registro de adopción que será efectivo al integrarse, sin escribir en su repositorio. VERSIONADO materializa la propuesta aprobada, crea o actualiza la rama y PR autorizadas y presenta las referencias para revisión. El propietario aprueba independientemente la integración; VERSIONADO integra y sincroniza cuando corresponda, preservando cambios locales y verificando únicamente los controles pertinentes a esa operación. No asumir sincronización local tras un merge remoto.
7. No generar handoffs de adopción para EJECUCIÓN ni DESPLIEGUE, ni solicitar revisiones preliminares o informes individuales de comprensión a los agentes operativos. Las políticas actualizadas se aplican en la siguiente tarea real. Si se necesita una notificación informativa, no debe activar herramientas, consultas ni comprobaciones. La disponibilidad local se verifica durante la sincronización autorizada o antes de la siguiente tarea que la requiera, sin una auditoría separada por rutina.

Este procedimiento evita mantener cinco copias completas. **No es sincronización automática de código**: las instrucciones locales de respaldo siguen requiriendo revisión cuando cambia su significado.

## Auditoría de workspaces locales (Windows)

El script [`scripts/audit-local-workspaces.ps1`](../scripts/audit-local-workspaces.ps1) encuentra repositorios Git a una profundidad limitada y reporta: ruta, repositorio remoto, rama, SHA local, SHA de `main` remoto, cantidad de cambios locales y presencia de la referencia a la política en `AGENTS.md`.

Ejemplo desde un clon local de `engineering-standards`:

```powershell
.\scripts\audit-local-workspaces.ps1 -RootDirectory 'C:\Users\KLozk\Documents\TacoViajero\Code'
```

Sólo consulta Git: no ejecuta `fetch`, `pull`, `reset`, `stash` ni cambia archivos. Usa `git ls-remote` para consultar GitHub sin alterar referencias locales. Requiere `git` instalado y acceso autenticado a los remotos privados; un error de acceso se reporta como remoto no verificable. La comparación de SHAs no demuestra por sí sola si una rama está adelantada o atrasada: se informa únicamente si corresponde al mismo commit remoto.

Si hay cambios locales, se deben preservar y reconciliar en el chat de control de versiones de ese proyecto; no sincronizar a la fuerza.

## Criterio de cierre

Un proyecto tiene el estándar **publicado** cuando sus cinco documentos existen en main, PROJECT.md identifica la versión adoptada y AGENTS.md remite a las políticas canónicas aplicables con instrucciones operativas suficientes. Tiene el estándar **disponible localmente** sólo cuando el workspace que usará Codex fue verificado por separado. El cumplimiento durante una tarea real requiere evidencia de ejecución; no se infiere de un enlace.
