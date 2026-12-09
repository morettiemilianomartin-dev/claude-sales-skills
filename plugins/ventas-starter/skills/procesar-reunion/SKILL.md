---
name: procesar-reunion
description: Después de una reunión con un cliente o prospecto, convierte las notas o la transcripción en un resumen interno, un borrador del correo de seguimiento, los cambios propuestos en el CRM y las preguntas abiertas para la próxima vez. Usar con pedidos como "procesa la llamada con X", "haz el follow-up de la reunión de hoy", "resume la reunión y prepara el correo", "¿qué quedó acordado con X?", o cuando el usuario pega notas de una reunión que acaba de terminar.
---

# Procesar una reunión

Objetivo: que en cinco minutos después de colgar el cliente tenga su seguimiento, el CRM esté al día y el usuario sepa qué sigue.

## 1. Encuentra la reunión

- Si hay una herramienta de notas de reuniones conectada, busca la reunión por fecha, empresa o asistentes. Lee el resumen y, para detalles concretos (cifras, plazos, compromisos), la transcripción.
- Si el usuario pega sus notas, trabaja con ellas.
- Si hay varias reuniones posibles, pregunta cuál.

## 2. Extrae lo importante

- Asistentes y su papel.
- Qué necesita el cliente y por qué ahora.
- Acuerdos y compromisos: quién hace qué y para cuándo.
- Objeciones, dudas y señales de riesgo.
- Señales de compra: presupuesto, plazos, proceso de decisión.
- Preguntas que quedaron sin responder.
- Siguiente paso.

## 3. Entrega cuatro piezas

**Resumen interno.** Puntos breves con lo anterior. Es para el usuario y su equipo, así que aquí sí van las impresiones y los riesgos.

**Correo de seguimiento (borrador).**
- Corto: agradecimiento, lo que se acordó, siguientes pasos con fecha y responsable, y lo que se prometió enviar.
- En el tono del usuario (si hay correos anteriores suyos, imita su estilo).
- Sin nada interno: ni impresiones, ni riesgos, ni notas de otras reuniones.
- Sin cifras ni compromisos que no se dijeron en la reunión.
- Si hay correo conectado y el usuario da el OK, déjalo como borrador en el hilo con el cliente. Nunca lo envíes.

**Cambios en el CRM (propuesta).** Tabla con el valor actual y el nuevo:

| Campo | Ahora | Propuesto | Por qué |
|---|---|---|---|
| Etapa | Cualificación | Propuesta en preparación | pidieron propuesta para el día 15 |

Incluye una nota de la reunión con el resumen. Espera un OK antes de escribir. Si la skill `cargar-en-crm` está instalada y hay contactos nuevos, úsala para darlos de alta.

**Preguntas abiertas.** Las preguntas base que siguen sin respuesta, para la próxima llamada.

## 4. Siguiente movimiento

Si se pidió una propuesta, ofrece arrancarla (skill `propuesta`) o preparar el brief para que el equipo estime (skill `brief-estimacion`).

## Reglas

- Nada se envía ni se escribe sin OK. Los correos quedan siempre como borrador.
- No pongas entre comillas frases del cliente salvo que sean literales de la transcripción.
- Si algo no quedó claro en la reunión, va como pregunta abierta, no como acuerdo.
- Las notas de reuniones internas nunca se citan en nada que vea el cliente.
- Responde en el idioma del usuario.
