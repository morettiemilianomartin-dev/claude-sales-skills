# Skills de ventas para Claude

![Skills de ventas para Claude](docs/social-preview.jpg)

[![Licencia: MIT](https://img.shields.io/badge/licencia-MIT-black.svg)](LICENSE)
![Skills: 14](https://img.shields.io/badge/skills-14-black.svg)

Dos plugins de Claude con 14 skills para llevar un proceso comercial B2B completo, desde que entra un lead hasta la renovación. Uno en español (`ventas-starter`) y otro en inglés (`sales-starter`).

Soy Emiliano Moretti. Vendo desde 2011, y en 2026 rearmé mi proceso comercial sobre Claude, conectado a mi CRM, a mis notas de reuniones y a mi correo. Estas skills son la versión pública de ese flujo, sin nada de mi empresa ni de mis clientes. El proceso completo, con vídeos cortos, está en [emilianomoretti.com/claude-para-ventas](https://www.emilianomoretti.com/claude-para-ventas/).

**[Read in English](README.md)**

## Qué trae

| Skill | Qué hace | Escribe en tus herramientas |
|---|---|---|
| cualificar-lead | Dice si un lead encaja, si ya existe en el CRM y qué hacer | No |
| cargar-en-crm | Da de alta contacto, empresa y oportunidad sin duplicados | Sí, con tu OK |
| preparar-llamada | Brief de una página antes de cada llamada | No |
| procesar-reunion | Resumen, correo de seguimiento y cambios en el CRM | Sí, con tu OK |
| brief-estimacion | Brief para que el equipo estime y comparación con la propuesta | Solo si lo pides |
| propuesta | Documentación interna y propuesta para el cliente | Sí, con tu OK |
| revisar-propuesta | Revisión de cifras, alcance y datos internos antes de enviar | Solo si lo pides |
| enviar-y-seguir | Correo de envío en dos variantes y seguimientos | Borradores, con tu OK |
| higiene-pipeline | Duplicados, campos vacíos y oportunidades paradas | Solo con tu OK, punto por punto |
| resumen-semanal | Resumen del pipeline para ti o tu responsable | No |
| traspaso | Traspaso al equipo al ganar; motivo y aprendizaje al perder | Sí, con tu OK |
| cuenta-y-renovacion | Repaso de cuenta, renovación, venta cruzada y reactivación | Sí, con tu OK |
| licitaciones | Go/no-go, solvencia, criterios, checklist y calendario | No |
| crear-skill | Convierte una tarea que repites en tu propia skill | Solo si la guardas |

## Cómo se instala

### En Claude Code

```
/plugin marketplace add morettiemilianomartin-dev/claude-sales-skills
/plugin install ventas-starter@claude-sales-skills
```

Para la versión en inglés, usa `sales-starter`.

### En la app de Claude (web o escritorio)

1. Descarga `ventas-starter.plugin` de la [última versión](../../releases/latest).
2. En Claude, abre Personalizar > Plugins y sube el archivo. Los plugins funcionan en los planes de pago de Claude.
3. Escribe / en una conversación para ver las skills.
4. Pruébalo: "Prepárame la llamada con [empresa]".

### Skills sueltas (plan gratis)

Descarga el `.zip` de la skill que quieras desde la [última versión](../../releases/latest) y súbelo en Personalizar > Skills > Crear skill > Subir una skill, sin descomprimirlo. Hace falta tener activada la ejecución de código.

## Qué hay que conectar

Las skills no dependen de una marca concreta. Usan las herramientas que tengas conectadas a Claude en cada categoría:

| Categoría | Ejemplos |
|---|---|
| CRM | HubSpot, Salesforce, Pipedrive |
| Notas de reuniones | Granola, Fireflies, Otter |
| Correo | Gmail, Outlook |
| Calendario | Google Calendar, Outlook |
| Documentos | Notion, Google Drive, Confluence |
| Mensajería del equipo | Slack, Teams |

Empieza por el CRM y las notas de reuniones. Más detalle en [CONNECTORS.md](plugins/ventas-starter/CONNECTORS.md).

## Cómo trabajan todas las skills

- Te enseñan lo que van a escribir y esperan tu OK. Los correos quedan como borrador.
- Si un dato no está, lo marcan como pendiente. No lo inventan.
- Lo interno (costes, márgenes, notas) no aparece en nada que vea el cliente.
- No guardan datos personales fijos, así que sirven a cualquiera del equipo.

## Comentarios

Si algo no funciona o quieres una skill nueva, [abre un issue](../../issues/new/choose). Si las adaptas a tu proceso, me gustaría saber cómo: [emilianomoretti.com](https://www.emilianomoretti.com/).

## Licencia

MIT. Úsalo bajo tu responsabilidad y revisa siempre lo que Claude propone antes de aprobarlo.
