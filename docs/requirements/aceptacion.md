# Criterios de aceptación

Escenarios propuestos para validar requisitos; ejemplos ficticios.

| ID | Dado | Cuando | Entonces |
|---|---|---|---|
| CA-01 | Socio registrado | Se consulta su ficha | Se muestran datos e historial autorizado |
| CA-02 | Cuota mensual configurada | Se genera dos veces el mismo periodo | Existe un único cargo por socio elegible y periodo |
| CA-03 | Ausencia penalizable y tarifa vigente | Se confirma evento | Se genera cargo según tarifa |
| CA-04 | Ausencia por lesión | Se confirma evento | No se genera cargo por esa ausencia |
| CA-05 | Tarjeta penalizable | Se confirma incidencia | Se aplica la regla de tarjeta correspondiente |
| CA-06 | Dictado con importe y socio inequívocos | Se revisa sin confirmar | No se registra pago |
| CA-07 | Dictado ambiguo | Se intenta confirmar | Se solicita resolver ambigüedad |
| CA-08 | Lista con duplicados y desconocidos | Se importa | Se señalan antes de aplicar cambios |
| CA-09 | Lista de convocados | Se confirma importación | No se acredita asistencia real automáticamente |
| CA-10 | Operación ya aplicada | Se reintenta sincronización | No se duplica su efecto |
| CA-11 | Tarifa histórica aplicada | Se cambia tarifa futura | El cargo anterior permanece igual |
| CA-12 | Pago incorrecto | Se corrige | Se conserva trazabilidad de la corrección |

Pendiente: definir datos límite, importes, permisos y políticas de conflicto antes de convertir estos escenarios en pruebas ejecutables.
