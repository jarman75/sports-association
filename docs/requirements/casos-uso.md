# Flujos y casos de uso

Todos los detalles operativos son propuestas salvo las capacidades confirmadas en requisitos.md.

## CU-01 Gestionar socios (RF-01,08)
Administrador introduce datos mínimos, revisa duplicados y guarda. Puede editar o dar de baja sin perder historial. Si hay homónimos, conserva identificadores separados.

## CU-02 Generar cuotas y registrar pagos (RF-02,12)
Tesorero selecciona periodo, revisa cargos y confirma. Registra socio, importe, fecha y concepto del pago. Consulta saldo actualizado. Si repite la generación del mismo periodo, no duplica cargos. Imputación y pagos parciales pendientes de definir.

## CU-03 Cerrar evento (RF-03–05,09–11)
Responsable crea evento, revisa convocatoria, registra asistencia real, motivos y tarjetas. El sistema propone sanciones según reglas vigentes. Responsable revisa y confirma. Lesión no genera sanción por ausencia; una tarjeta se evalúa por separado. Reapertura y correcciones pendientes de política.

## CU-04 Registrar pago por voz (RF-06,13)
En Android, responsable dicta una frase sintética como «Socio A ha pagado diez euros». Se muestra socio, importe y concepto interpretados. Confirma o corrige; si no se entiende, introduce manualmente. No hay movimiento hasta confirmar.

## CU-05 Importar WhatsApp (RF-07,13)
Pega o comparte texto de una lista. Selecciona evento y tipo de lista. El sistema muestra filas reconocidas, duplicadas y desconocidas; responsable resuelve ambigüedades y confirma. No se infiere ausencia de quien no aparece sin conocer el tipo de lista.

## CU-06 Sincronizar (RF-15)
Responsable transfiere operaciones pendientes; recibe confirmación de las aplicadas y revisa conflictos. Si se interrumpe, puede reintentar sin duplicar. Mecanismo y autoridad pendientes de ADR.
