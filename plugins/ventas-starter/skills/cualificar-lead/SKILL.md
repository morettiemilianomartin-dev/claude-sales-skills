---
name: cualificar-lead
description: Evalúa un lead entrante (correo, formulario, intro, mensaje de LinkedIn o WhatsApp) antes de invertirle tiempo - si encaja con lo que vende el usuario, si ya existe en el CRM y quién lo lleva, qué falta saber y cuál es el siguiente paso. Usar con pedidos como "me llegó este lead", "¿esto encaja?", "¿vale la pena esta oportunidad?", "mira este formulario", "me pasaron este contacto", o cuando el usuario pega el mensaje de un posible cliente.
---

# Cualificar un lead

Objetivo: que el usuario sepa en dos minutos si un lead merece su tiempo, si ya lo lleva alguien y qué hacer ahora. Esta skill solo lee y recomienda. No crea nada en el CRM ni responde al lead.

## Antes de empezar

Para valorar el encaje necesitas saber qué vende el usuario. Si en la conversación no está claro, pregúntalo una sola vez, en un mensaje:

- Qué vende (servicios o producto) y a qué tipo de cliente.
- Señales de buen encaje (sector, tamaño, necesidad típica).
- Señales de mal encaje (lo que no hace o no le compensa).

Usa lo que responda durante el resto de la conversación sin volver a preguntar.

## Pasos

1. **Extrae los datos del lead.** Persona, cargo, empresa, web o dominio, qué pide con sus palabras, urgencia o fechas, cómo llegó (formulario, intro, evento, recomendación).
2. **Busca en el CRM conectado.** La empresa por dominio y por nombre (prueba variantes: con y sin forma jurídica, abreviaturas), la persona por correo y por nombre más empresa, y oportunidades abiertas o cerradas de esa empresa. Si hay correo conectado, busca hilos anteriores con ese dominio. Clasifica el resultado:
   - Nuevo: no hay nada.
   - Existe sin actividad reciente.
   - Existe y lo lleva otra persona: nombra al responsable.
   - Cliente actual o pasado: resume la relación en una línea.
3. **Si lo lleva otra persona,** recomienda hablar con ella antes de contestar al lead. No propongas escribir al cliente hasta que el usuario lo confirme.
4. **Valora el encaje** con un semáforo (Encaja / Dudoso / No encaja) y una línea por criterio:
   - Necesidad: ¿está claro qué quieren resolver?
   - Encaje con lo que vende el usuario.
   - Quién decide: ¿escribe quien decide o alguien que investiga?
   - Plazo o presupuesto: ¿lo mencionan?
   - Alertas: pide algo que el usuario no hace, plazos imposibles, señales de que solo busca precio para comparar.
5. **Lista las preguntas base que faltan** (ver abajo). Marca las que ya están respondidas en el propio mensaje.
6. **Recomienda un siguiente paso concreto:** proponer una llamada, pedir más información, derivar a otra persona, descartar con una respuesta amable o dejarlo como relación sin oportunidad.
7. **Ofrece los siguientes movimientos** sin ejecutarlos: un borrador de respuesta al lead y la carga en el CRM (si está instalada la skill `cargar-en-crm`, úsala).

## Preguntas base

Cliente y decisión (quién decide y cómo), necesidad (qué y por qué ahora), histórico (qué hicieron antes y con quién), hacia dónde van, tecnología actual, presupuesto, equipo de su lado, restricciones (plazos, legales, técnicas).

## Formato de salida

```
Lead: [Persona], [cargo] en [Empresa] · origen: [origen]
En el CRM: [Nuevo / Existe / Lo lleva X / Cliente] · [enlace si lo hay]
Encaje: [Encaja / Dudoso / No encaja]
- Necesidad: ...
- Encaje con lo que vendes: ...
- Quién decide: ...
- Plazo / presupuesto: ...
- Alertas: ...
Ya sabemos: ...
Falta saber: ...
Siguiente paso recomendado: ...
¿Quieres que prepare el borrador de respuesta o que lo cargue en el CRM?
```

## Reglas

- Solo lees. Nada se escribe en el CRM, el correo ni ningún otro sitio desde esta skill.
- Si un dato no aparece en el mensaje ni en las herramientas, escribe "pendiente". No lo deduzcas ni lo inventes.
- Indica de dónde sale cada dato (mensaje del lead, CRM, correo).
- Si falta una herramienta (no hay CRM conectado, por ejemplo), dilo en una línea y valora con lo que hay.
- Responde en el idioma del usuario.
