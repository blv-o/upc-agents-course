# Spec NNN — <Nombre de la funcionalidad>

<!-- Ciclo por spec (borrar este comentario al copiar la plantilla): spec aprobada explícitamente → tests que codifican los criterios (deben fallar primero) → implementar hasta que pasen → refactorizar sin cambiar el comportamiento → resumen de ~5 líneas de qué cambió y por qué. -->

## Contexto y objetivo
<Qué problema resuelve y por qué merece la pena. Un párrafo.>

## RQ a la que sirve
<Ver la pregunta de investigación vigente en specs/BACKLOG.md. Si esta spec no
sirve a esa pregunta ni es infraestructura necesaria para llegar a ella, no
debería existir.>

## Usuarios / actores
<Quién lo usa.>

## Historias de usuario
- H1: Como <rol> quiero <acción> para <beneficio>.

## Requisitos funcionales (criterios de aceptación en EARS)
- RF-1: CUANDO <evento>, EL SISTEMA <respuesta> (salida/resultado esperado).
- RF-2: SI <condición no deseada>, ENTONCES EL SISTEMA <respuesta>.
- RF-3: MIENTRAS <estado>, EL SISTEMA <respuesta>.
- RF-4: EL SISTEMA <comportamiento permanente>.

## Contrato
<Firma de los puertos, tipos de entrada y salida. Unidades OBLIGATORIAS en cada
magnitud, marco de referencia y convenio de signos. Nombres con unidad: dt_s,
q_rad, pos_mm. Si la pieza vive en el bucle de control, presupuesto de latencia.>

## Requisitos no funcionales
<Solo los que apliquen: rendimiento, plataformas, seguridad, idioma...>

## Casos límite
<Vacíos, duplicados, datos corruptos, límites, concurrencia, pérdida de
comunicación, timestamps fuera de orden...>

## Fuera de alcance
<Lo que explícitamente NO se hace en esta iteración.>

## Estrategia de test
<Qué se cubre con unitarios (lógica pura), qué con integración contra URSim, y
qué con replay de trazas grabadas. Ningún test requiere hardware físico.>

## Criterios de finalización
<Ej.: todos los RF con test en verde + demo manual del flujo principal.>

## Dudas abiertas
- [NECESITA ACLARACIÓN] <duda>
