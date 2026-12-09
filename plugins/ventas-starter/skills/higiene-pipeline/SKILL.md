---
name: higiene-pipeline
description: Revisa la salud del pipeline en el CRM conectado - duplicados, campos obligatorios vacíos, oportunidades sin actividad o con la fecha de cierre vencida, etapas que no cuadran con lo que pasó, y oportunidades habladas en el correo o en reuniones que no están cargadas - y devuelve una lista de arreglos priorizada. Usar con pedidos como "revisa mi pipeline", "haz una limpieza del CRM", "¿hay duplicados?", "¿qué tengo parado?", "¿falta algo por cargar?".
---

# Higiene del pipeline

Objetivo: un pipeline que refleja la realidad, para que el usuario vea lo que está vivo y no pierda oportunidades olvidadas. Esta skill revisa y propone. Solo corrige lo que el usuario apruebe, punto por punto.

## 1. Define el alcance

Por defecto, las oportunidades abiertas cuyo propietario es el usuario. Si pide otra cosa (todo el equipo, un pipeline concreto, un periodo), ajústalo. Lee antes los pipelines, las etapas y los campos obligatorios del CRM.

## 2. Comprobaciones

**Duplicados**
- Empresas con el mismo dominio o nombres casi iguales.
- Contactos con el mismo correo.
- Varias oportunidades abiertas para la misma empresa y el mismo servicio.

**Campos vacíos**
- Importe vacío en etapas de propuesta o posteriores.
- Sin fecha de cierre, sin propietario, sin contacto o empresa asociados.
- Sin siguiente paso.

**Oportunidades paradas**
- Sin actividad (correo, reunión, nota, tarea) en los últimos 30 días. El usuario puede cambiar el umbral.
- Fecha de cierre ya pasada y oportunidad todavía abierta.
- Mucho tiempo en la misma etapa comparado con el resto.

**Etapa que no cuadra**
- Hay correo de envío de propuesta pero la etapa sigue en cualificación.
- El cliente dijo que no y la oportunidad sigue abierta.

**Lo que falta cargar** (si hay correo o notas de reuniones conectados)
- Conversaciones recientes con empresas nuevas que no tienen oportunidad en el CRM.

## 3. Entrega la lista

Agrupa por prioridad y da una acción por punto:

```
Revisión del pipeline · [fecha] · [alcance]
Oportunidades revisadas: [n]

Urgente
- [Oportunidad] · fecha de cierre vencida hace 20 días · propuesta: mover fecha o cerrar como perdida · [enlace]

Importante
- ...

Orden
- ...

Posibles oportunidades sin cargar
- [Empresa] · reunión del [fecha] · propuesta: cargar con cargar-en-crm
```

Las cifras de la revisión salen del CRM. No hagas previsiones de ventas.

## 4. Corrige con OK

Ofrece arreglar los puntos uno a uno o en grupos que el usuario elija. Antes de cada cambio, muestra el valor actual y el nuevo. Después, verifica y comparte el enlace.

## Reglas

- Nunca borres ni fusiones registros. Señala el posible duplicado y deja que el usuario decida (o lo haga en el propio CRM).
- No cambies propietarios ni cierres oportunidades sin permiso expreso.
- Si no hay CRM conectado, explica qué revisar a mano con esta misma lista.
- Responde en el idioma del usuario.
