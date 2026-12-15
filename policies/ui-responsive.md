# Política de interfaces y diseño responsive

## Alcance

Aplicable a productos con interfaz gráfica, especialmente sitios y aplicaciones web. Cada producto define identidad visual, componentes, colores, tipografía, densidad y tamaños de controles.

## Referencias dimensionales

| Formato | Dimensiones CSS nominales | Aplicación web |
| --- | --- | --- |
| Escritorio amplio | 1920 × 1080 | Obligatorio |
| Escritorio compacto | 1536 × 864 | Obligatorio |
| Tablet horizontal | 1072 × 640 | Según producto |
| Tablet vertical | 640 × 1072 | Según producto |
| Teléfono vertical | 390 × 844 | Obligatorio |

Son referencias de diseño y aceptación, no breakpoints obligatorios ni las únicas dimensiones admitidas. Los productos cuyo uso previsto incluya tablets incorporan las orientaciones pertinentes. Los proyectos nativos adaptan las referencias a unidades lógicas y características de su plataforma (por ejemplo, dp en Android), sin exigir escritorio cuando no corresponda.

No presentar valores nominales como mediciones de equipos reales. No exigir dispositivos físicos ni mediciones adicionales salvo necesidad concreta o control obligatorio aplicable. Diseñar según el viewport efectivo; si aparece una discrepancia, registrar navegador o plataforma, escala, orientación y condiciones relevantes.

## Principios de diseño

- Las interfaces web deben funcionar al 100 % de zoom, sin exigir reducirlo; preservar la capacidad de ampliar para accesibilidad.
- Diseñar según espacio disponible, no resolución física del fabricante; adaptar ancho y alto.
- Evitar desplazamiento horizontal involuntario de la página. Permitir desplazamiento interno de tablas y componentes cuando su contenido lo justifique.
- No convertir automáticamente toda interfaz móvil en una columna. Aprovechar espacio sin comprometer legibilidad.
- Evitar superposiciones, recortes y acciones inaccesibles. Mantener áreas de interacción apropiadas para ratón y tacto, sin extenderlas invisiblemente sobre controles vecinos.
- Mantener accesibles acciones principales y funcionalidades necesarias entre formatos.

## Arquitectura visual

Mantener un sistema visual común por producto: reutilizar componentes, variables, estilos y patrones; mantener coherencia de botones, formularios, tablas, navegación, encabezados y mensajes. Evitar duplicar interfaces u hojas completas únicamente por dispositivo. Separar presentación de lógica funcional. Antes de consolidar o eliminar estilos, comprobar consumidores, dependencias, cascada y diferencias de comportamiento pertinentes. No unificar variantes aprobadas con propósitos distintos. Documentar reglas específicas en el producto.

## Validación visual

Comprobar los formatos afectados y, para componentes compartidos, las pantallas realmente expuestas al cambio. Una intervención aislada no exige revisar todas las pantallas. Las referencias obligatorias orientan diseño y aceptación; no imponen una suite completa en cada intervención.

La aprobación visual del propietario o responsable designado satisface la aceptación de los formatos efectivamente revisados, sin sustituir comprobaciones técnicas obligatorias. No generar capturas, grabaciones, comparaciones automatizadas o informes extensos por rutina; utilizarlos cuando aporten evidencia necesaria o reproduzcan defectos.

Si cambian contratos funcionales (formularios, eventos, navegación, datos o interacciones), comprobar las interacciones afectadas según [la política de esfuerzo y validación](effort-validation.md).

## Aplicación inicial por producto

| Producto | Escritorio | Móvil | Tablet |
| --- | --- | --- | --- |
| El Tizón | Sí | Sí | Ambas orientaciones |
| Liga Maestra | Sí | Sí | Según necesidad |
| TacoViajero | Sí | Sí | Según necesidad |
| 360Tours Studio | Sí | Sí | Según necesidad |
| Cheeky Van App | No requerido por defecto | Sí, nativo | Según necesidad |

Confirmar en PROJECT.md de cada producto. Adoptar esta política no autoriza por sí mismo rediseñar interfaces existentes.
