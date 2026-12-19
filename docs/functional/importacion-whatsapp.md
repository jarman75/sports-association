# Importación de convocatorias desde WhatsApp

Estado: Propuesto — 19/12/2026

## Objetivo
Importar convocatorias de la sociedad deportiva desde WhatsApp para registrar inscripciones, dudas, bajas y lesiones, reduciendo el trabajo manual.

## Requisitos funcionales
- RF-01: pegar el texto de una convocatoria.
- RF-02: extraer fecha, campo, responsable de alineaciones, árbitro, plazas numeradas, nombres y observaciones.
- RF-03: identificar socios por nombre y alias; solicitar confirmación ante coincidencias ambiguas o personas desconocidas.
- RF-04: interpretar dudas, bajas y lesiones conservando el motivo declarado.
- RF-05: detectar duplicados, contradicciones, plazas vacías y referencias a varias personas en una línea.
- RF-06: presentar una vista previa editable antes de confirmar.
- RF-07: registrar inscripciones confirmadas, diferenciándolas de la asistencia efectiva.
- RF-08: registrar posteriormente asistencia real e incidencias.

## Reglas de negocio
| ID | Regla |
|---|---|
| RN-01 | Con 26 socios apuntados no se admiten invitados. |
| RN-02 | Con menos de 26 socios se admiten presocios por orden de antigüedad. |
| RN-03 | El mensaje contempla una posible admisión excepcional de invitados, anunciada el viernes si fuera necesario. Su relación con RN-02 queda pendiente de aclaración. |
| RN-04 | Sanción de 0,50 EUR por cada prenda reglamentaria incumplida. |
| RN-05 | Calzas negras temporalmente exentas hasta la entrega de las comunes. |
| RN-06 | Las lesiones no generan penalización por ausencia, conforme al requisito general del proyecto. |
| RN-07 | Una inscripción, duda o baja importada no acredita asistencia real ni autoriza cargos automáticos. |

## Información y estados
- Evento: fecha, campo, responsables, capacidad de referencia y observaciones.
- Inscripción: evento, persona identificada, posición original, estado y observaciones.
- Estados propuestos de convocatoria: apuntado, duda, baja, lesionado, pendiente de revisión.
- Asistencia efectiva: pendiente de comprobar, asistió, no asistió.
- Incidencia de importación: tipo, referencia de origen y resolución.
- Los estados de convocatoria y asistencia son independientes.

## Flujo principal
1. El responsable pega el mensaje.
2. El sistema extrae y estructura los datos.
3. Resuelve nombres y alias contra el registro de socios.
4. Detecta inconsistencias y presenta una vista previa.
5. El responsable corrige o confirma los datos.
6. Se registra la convocatoria y sus inscripciones.
7. Tras el partido se registra la asistencia real y se evalúan las sanciones mediante reglas de dominio.

## Caso de aceptación basado en una convocatoria real
Ejemplo anonimizado porque el repositorio es público. No se incluyen nombres ni motivos médicos vinculados a personas.

Convocatoria del 19/12/2026: 26 posiciones numeradas, 24 líneas ocupadas, dos vacías (11 y 26), diez entradas en dudas/bajas/lesiones, seis con lesión indicada. Una persona aparece en ambas secciones, otra se menciona individualmente y dentro de una inscripción compuesta, y una tercera aparece únicamente dentro de esa inscripción compuesta. Tres entradas carecen de motivo. Existe una observación horaria ambigua.

| ID | Escenario | Resultado esperado |
|---|---|---|
| CA-01 | Importar convocatoria de referencia | 24 posiciones ocupadas y dos vacías, sin afirmar que hay 24 personas únicas confirmadas. |
| CA-02 | Persona apuntada y posible baja | Mostrar conflicto y solicitar resolución. |
| CA-03 | Nombre repetido en línea compuesta | Detectar posible duplicado sin crear otra inscripción automáticamente. |
| CA-04 | Línea con varias personas | Identificar candidatos y solicitar confirmación. |
| CA-05 | Baja sin motivo | Conservar pendiente de clasificación. |
| CA-06 | Lesión explícita | Proponer estado lesionado sin generar sanción. |
| CA-07 | Observación horaria ambigua | Conservar texto y solicitar interpretación. |
| CA-08 | 26 socios apuntados | No admitir invitados por el flujo ordinario. |
| CA-09 | Dos prendas sancionables verificadas | Calcular 1 EUR; excluir prendas temporalmente exentas. |
| CA-10 | Confirmar importación | Guardar inscripciones, no asistencias efectivas ni cargos automáticos. |

## Propuesta técnica (no decisión aprobada)
Extracción híbrida: expresiones regulares para fechas y listas, LLM para lenguaje informal, diccionario de alias y búsqueda aproximada para identificación, código determinista para validación y reglas de dominio para sanciones. SQLite es una propuesta de persistencia. La IA interpreta; el dominio decide. Las decisiones técnicas deberán documentarse por separado.

## Pendientes de definición
- Si 26 es capacidad absoluta o umbral de admisión de invitados.
- Condiciones exactas de las excepciones para invitados y orden de prioridad.
- Significado de inscripciones compuestas y observaciones horarias ambiguas.
- Tratamiento de bajas sin motivo y criterios de justificación.
- Reimportaciones, actualizaciones de convocatorias y auditoría.
- Momento de aplicación y autorización de sanciones.
- Conservación de mensajes originales y protección de datos personales.

## Fuera de alcance
Gestión completa de cuotas, pagos por voz, tarjetas y sincronización entre dispositivos: se especificarán en documentos independientes.
