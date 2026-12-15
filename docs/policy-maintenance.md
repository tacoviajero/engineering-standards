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

## Procedimiento para actualizar la política

1. Proponer el cambio en una PR de **este repositorio**. Distinguir una aclaración editorial de una modificación de obligaciones.
2. Revisar el cambio respecto de la política anterior. Si es editorial y no modifica el significado de las instrucciones locales, **no abrir cinco PR por costumbre**.
3. Si cambia una obligación resumida en `AGENTS.md`, preparar sólo las PR puntuales necesarias en los proyectos afectados; preservar todas sus reglas específicas. No hacer merges en repositorios consumidores sin aprobación.
4. Si el cambio exige nuevos comandos de prueba o criterios técnicos, actualizar sólo los `docs/validation.md` de los proyectos relevantes.
5. Verificar que las políticas canónicas y los enlaces siguen accesibles y que no hay contradicciones materiales. Registrar qué repositorios requieren actualización y cuáles no. La adopción de una política nueva no autoriza modificar funcionalidades.
6. No asumir que un workspace local se sincronizó tras un merge remoto. Auditarlo aparte sin sobrescribir cambios locales.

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

Un proyecto tiene el estándar **publicado** cuando sus cinco documentos existen en main y AGENTS.md remite a las políticas canónicas aplicables con instrucciones operativas suficientes. Tiene el estándar **disponible localmente** sólo cuando el workspace que usará Codex fue verificado por separado. El cumplimiento durante una tarea real requiere evidencia de ejecución; no se infiere de un enlace.
