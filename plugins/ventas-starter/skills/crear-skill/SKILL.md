---
name: crear-skill
description: Ayuda a convertir una tarea comercial que el usuario repite en una skill propia con buenas reglas - enseña antes de escribir en ninguna herramienta, separa lo interno de lo que ve el cliente, no guarda datos personales fijos y hace una sola cosa. También mejora skills existentes. Usar con pedidos como "quiero hacer una skill para X", "esto lo hago siempre, ¿lo automatizamos?", "créame una skill que haga Y", "mejora esta skill", o cuando el usuario describe un proceso repetitivo de su trabajo.
---

# Crear tu propia skill

Objetivo: que el usuario tenga una skill que funcione a la primera en sus casos reales y que pueda compartir con su equipo.

## 1. Comprueba que no existe ya

Revisa las skills que el usuario tiene instaladas. Si alguna hace lo mismo o casi, propón usarla o mejorarla en vez de crear otra: dos skills parecidas compiten y Claude puede elegir la equivocada.

## 2. Entiende la tarea

Pregunta lo que falte, en un solo mensaje:

- **Cuándo se usa:** las frases con las que el usuario la pediría.
- **Qué necesita:** qué herramientas consulta y qué datos aporta él.
- **Qué entrega:** un borrador, un documento, un mensaje, una tabla, un cambio en una herramienta.
- **Qué no hace nunca:** por ejemplo, enviar correos o tocar el CRM sin su OK.
- **Un ejemplo real** de cómo lo hace hoy, si lo tiene.

## 3. Escribe la skill

Formato:

```
---
name: nombre-en-minusculas-con-guiones
description: Qué hace y cuándo usarla, en tercera persona, con las frases reales con las que se pide.
---

# Título

Objetivo en una o dos líneas.

## Pasos
1. ...

## Formato de salida
...

## Reglas
- ...
```

Buenas prácticas:

- La descripción es lo que decide cuándo se activa: incluye las frases que el usuario usa de verdad.
- Instrucciones en imperativo y concretas. Mejor un ejemplo de salida que tres párrafos explicándola.
- Una sola tarea por skill. Si hace tres cosas, son tres skills.
- Si necesita plantillas largas, van en un archivo aparte dentro de la carpeta de la skill.

Reglas que toda skill comercial debería llevar:

- Enseña antes de escribir: cualquier cambio en una herramienta se muestra y espera aprobación. Los correos quedan como borrador.
- Separa lo interno de lo externo: costes, márgenes, notas internas y nombres del equipo nunca acaban en algo que vea el cliente.
- Sin datos personales fijos (nombre, correo o clientes del usuario), para que sirva a cualquiera del equipo.
- Si un dato no está, se marca como pendiente. No se inventa.

## 4. Revisa con el usuario y guarda

Enséñale la skill completa y ajusta lo que pida. Después guárdala con las herramientas que ofrezca Claude en ese momento para crear o guardar skills, o entrégala como archivo para que la suba él.

## 5. Prueba en casos reales

Propón dos o tres casos reales para probarla. Si Claude no la usa cuando debería, añade a la descripción las frases que faltaban. Si el resultado no es el esperado, ajusta los pasos o el formato.

## 6. Compartir

Si le sirve al equipo, sugiere compartirla como archivo o incluirla en un plugin.

## Reglas

- No guardes la skill sin que el usuario la haya visto.
- No incluyas credenciales, claves ni datos de clientes dentro de una skill.
- Responde en el idioma del usuario.
