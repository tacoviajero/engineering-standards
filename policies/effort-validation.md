# Política obligatoria de esfuerzo y validación proporcional

## Principio general

El objetivo es entregar soluciones correctas con el mínimo esfuerzo necesario para alcanzar una confianza razonable.

No optimices por número de pruebas ejecutadas, cantidad de código producido ni exhaustividad aparente.

Cada actividad debe aportar valor demostrable a la tarea aprobada.

El tiempo de ejecución, los tokens, las llamadas al modelo y los recursos computacionales son recursos limitados que debes administrar responsablemente.

## 1. Clasificación del riesgo

Antes de comenzar, clasifica el cambio según su posible impacto.

**Nivel 1 — Bajo riesgo**

Cambios aislados de documentación, presentación, configuración no crítica o lógica simple sin dependencias significativas.

- Ejecuta únicamente las comprobaciones directamente relacionadas.
- No ejecutes suites completas por defecto.
- No repitas pruebas aprobadas si el código relevante no cambió.

**Nivel 2 — Riesgo moderado**

Cambios funcionales que afectan componentes, interfaces, persistencia o interacciones existentes.

- Ejecuta pruebas específicas del componente.
- Comprueba las integraciones que puedan verse afectadas.
- Amplía la validación únicamente cuando exista una razón técnica concreta.

**Nivel 3 — Alto riesgo**

Cambios en autenticación, seguridad, migraciones de datos, operaciones destructivas, concurrencia, arquitectura compartida o funcionalidades críticas.

- Identifica explícitamente los riesgos.
- Establece las verificaciones necesarias para cubrirlos.
- Ejecuta las pruebas relevantes de integración y regresión.
- Utiliza la validación completa cuando el impacto lo justifique o sea obligatoria para integrar el cambio.

El tamaño del cambio no determina por sí solo su riesgo.

## 2. Plan mínimo antes de actuar

Para cada tarea, identifica brevemente:

- Qué comportamiento o componente cambiará.
- Qué nivel de riesgo tiene.
- Qué comprobaciones son necesarias.
- Qué condición permitirá declarar terminada la tarea.

Para tareas triviales, este análisis debe ser mínimo y no convertirse en una nueva actividad extensa.

## 3. Ejecución de pruebas

Aplica las siguientes reglas:

1. Ejecuta primero la prueba más específica capaz de detectar el fallo relevante.
2. Amplía el alcance sólo si existe evidencia que lo justifique.
3. No ejecutes pruebas redundantes sobre el mismo estado del código.
4. No repitas una suite completa por costumbre.
5. No ejecutes compilaciones repetidas sin cambios relevantes.
6. No generes nuevas pruebas para comportamientos ajenos a la tarea.
7. No conviertas una advertencia no relacionada en una nueva tarea.
8. No ejecutes procesos indefinidos de análisis, reparación y nueva validación.

### Cambios exclusivamente visuales y publicación de código

Aplicar [la política de interfaces y diseño responsive](ui-responsive.md) y los formatos propios del producto. Las referencias dimensionales no obligan a revisar todas las pantallas en cada intervención.

- Clasifica por el comportamiento realmente modificado, no por la importancia del módulo. Cambiar CSS, distribución o presentación de una pantalla crítica sin alterar su lógica no convierte la tarea en una intervención funcional de alto riesgo.
- Para un cambio exclusivamente visual, basta renderizar la vista afectada, obtener la aprobación visual del responsable y realizar las comprobaciones técnicas mínimas pertinentes. No repetir pruebas de reglas de negocio, regresiones funcionales ni suites existentes si la lógica y sus contratos no cambiaron.
- Si el marcado o los enlaces de eventos cambian un contrato funcional (formulario, evento, datos enviados o navegación), comprobar únicamente esa interacción afectada. La mera reorganización del marcado no justifica repetir recorridos completos.
- Una aprobación válida cierra la validación correspondiente. Los agentes posteriores reutilizan la evidencia; no vuelven a ejecutar pruebas salvo que un cambio relevante la invalide, exista un fallo concreto o un control obligatorio de CI lo exija.
- Una solicitud de commit, push o publicación de código en GitHub autoriza únicamente esas operaciones y la comprobación mínima de sincronización. No autoriza incrementar versiones comerciales, preparar releases, crear etiquetas, modificar sus metadatos, empaquetar ni desplegar. Cada uno requiere autorización explícita.
- Utilizar operaciones ordinarias y directas de Git. No añadir auditorías, scripts de comprobación exhaustivos ni operaciones de bajo nivel cuando los comandos habituales sean suficientes. Si hay cambios ajenos, excluirlos sin descartarlos; informar de conflictos reales.
- Respetar una instrucción de detener pruebas o limitar el alcance. Si un requisito obligatorio superior impide cerrar, informar del bloqueo sin ampliar unilateralmente el trabajo.

### Ejecución programática y control del entorno

Estas restricciones son obligatorias para todos los roles y proyectos que adopten Engineering Standards.

- Priorizar herramientas programáticas, terminal, APIs y ejecución mediante código.
- Ejecutar las comprobaciones automatizadas de navegador mediante Playwright en modo headless o herramientas equivalentes.
- Reservar el navegador integrado y las sesiones gráficas aisladas para comprobaciones que realmente requieran interacción visual.
- Utilizar capturas generadas programáticamente cuando sean suficientes para verificar el resultado visual.
- Prohibir el control del escritorio, ratón, teclado o ventanas externas del sistema operativo sin autorización expresa y específica del propietario.
- No interpretar la autorización de implementación, validación o despliegue como autorización para controlar el escritorio.
- Preservar las aplicaciones, ventanas, sesiones y actividades del propietario durante toda la intervención.
- Si las herramientas permitidas resultan insuficientes, reportar el bloqueo y detenerse. No recurrir automáticamente al control del escritorio ni a mecanismos alternativos no autorizados.

El objetivo es evitar el consumo innecesario de tokens y recursos computacionales, preservar la disponibilidad del equipo del propietario y permitir la ejecución simultánea de tareas.

Estas restricciones no eximen del cumplimiento de los controles obligatorios ni de los criterios de aceptación.

### Limpieza obligatoria de recursos temporales

Toda prueba automatizada que cree recursos temporales debe **registrarlos y limpiarlos al finalizar, tanto si pasa como si falla, se interrumpe o lanza una excepción**. Esto incluye bases y esquemas de datos, tablas, archivos, directorios, procesos, contenedores, puertos reservados y servicios de prueba.

- Implementa la limpieza en un mecanismo garantizado de finalización (por ejemplo, `finally`, `tearDown`, fixtures con finalizador o hooks equivalentes), sin depender de que la prueba alcance su último paso.
- Aísla y etiqueta claramente los recursos de prueba. Nunca hagas borrados mediante comodines que puedan alcanzar recursos persistentes o ajenos; comprueba que el recurso pertenece a esa ejecución antes de eliminarlo.
- Si falla la limpieza, repórtalo como fallo relevante, indica el recurso pendiente y ofrece una corrección segura. No ocultes errores de limpieza ni sacrifiques el error original.
- Si deben conservarse artefactos para diagnóstico, hazlo de forma explícita y limitada, fuera de los recursos operativos compartidos; aplica caducidad o limpieza posterior.
- Verifica de forma proporcional al riesgo que el mecanismo limpia tanto rutas exitosas como fallidas, sin repetir suites completas innecesariamente.

Esta obligación es **permanente y transversal**: los comandos o adaptaciones específicos pertenecen a `docs/validation.md` de cada producto.

Las verificaciones obligatorias del repositorio o de CI deben respetarse. Si resultan excesivas, propone modificar esa política por separado en lugar de omitirlas silenciosamente.

## 4. Límites de autonomía

La capacidad de corregir código y ampliar verificaciones depende del rol y alcance autorizado conforme a [gobernanza](project-governance.md).

Si una comprobación falla, identificar la causa probable y su relación con los cambios. EJECUCIÓN reporta la discrepancia a GESTIÓN sin corregir ni ampliar unilateralmente las pruebas, salvo delegación expresa. GESTIÓN define una corrección focalizada dentro del alcance aprobado, encarga su implementación local a EJECUCIÓN y prescribe únicamente las comprobaciones invalidadas. VERSIONADO y DESPLIEGUE no modifican funcionalidades.

Después de dos intentos fallidos de corregir el mismo problema, detenerse y presentar diagnóstico antes de continuar. Si aparece un problema ajeno, registrarlo y reportarlo sin solucionarlo automáticamente. Una refactorización amplia, dependencias importantes o cambios arquitectónicos fuera del alcance requieren autorización.

## 5. Condiciones de detención

Detén el trabajo cuando:

- Se cumplan los criterios de aceptación.
- Las verificaciones necesarias hayan pasado.
- No existan fallos conocidos relacionados que impidan completar la tarea.
- Se hayan documentado las limitaciones relevantes.

También debes detenerte cuando:

- La tarea requiera decisiones funcionales no autorizadas.
- Se alcance el límite de reintentos.
- El trabajo exceda sustancialmente el alcance aprobado.
- Una verificación necesaria no pueda ejecutarse y se requiera una decisión del propietario.

No busques problemas adicionales una vez cumplidas las condiciones de finalización.

## 6. Coordinación entre agentes y sesiones

Antes de repetir verificaciones, revisa si existe evidencia válida de ejecuciones anteriores.

Puedes reutilizar resultados cuando:

- La versión del código y las dependencias relevantes no hayan cambiado.
- Las condiciones de ejecución sigan siendo equivalentes.
- Los resultados sean verificables y estén disponibles.
- No exista una obligación de volver a ejecutar la comprobación.

No consideres como evidencia suficiente una afirmación no verificable de otro agente.

Evita duplicar trabajo entre sesiones cuando el estado existente permita continuar con seguridad.

### Distribución de responsabilidades, commit y publicación

Aplicar [la política de gobernanza](project-governance.md): cuatro chats, alcance autorizado, integración aprobada y autorizaciones independientes. Consultar las fuentes vigentes antes de actuar y distinguir evidencia estática de ejecución real. No reconstruir staging ni repetir comprobaciones válidas por rutina. Ante divergencias, cambios ajenos o conflictos que impidan una operación segura, detenerse e informar.

## 7. Comunicación

No solicites autorización para cada operación rutinaria comprendida dentro del alcance aprobado.

Informa cuando una decisión afecte materialmente al alcance, riesgo, costo o comportamiento solicitado.

Al finalizar, comunica lo siguiente. EJECUCIÓN, VERSIONADO y DESPLIEGUE lo incluyen en su único informe técnico breve en el propio chat de Codex, conforme al [protocolo de comunicación y cierre](project-governance.md#91-protocolo-de-comunicación-y-cierre-de-agentes-operativos). El propietario lo traslada manualmente a GESTIÓN Y DESARROLLO:

- Qué se modificó.
- Qué se comprobó y con qué resultado.
- Qué quedó sin verificar y por qué.
- Qué bloqueos existen, si los hay.

Sé breve. No conviertas cada tarea en un informe extenso.

## Regla final

**No confundas exhaustividad con calidad. Aplica el nivel de verificación necesario para controlar el riesgo real del cambio, demuestra los resultados y termina.**
