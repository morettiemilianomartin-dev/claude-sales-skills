# ventas-starter

Un plugin de Claude con 14 skills para llevar un proceso comercial completo, desde que entra un lead hasta la renovación. Lo creó Emiliano Moretti a partir de su propio flujo de trabajo. Más información y vídeos en https://www.emilianomoretti.com/claude-para-ventas/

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

1. Descarga `ventas-starter.plugin`.
2. En Claude, abre Personalizar > Plugins y sube el archivo. Los plugins funcionan en los planes de pago de Claude.
3. Escribe / en una conversación para ver sus skills.
4. Pruébalo: "Prepárame la llamada con [empresa]".

Si usas el plan gratis, descarga las skills sueltas desde https://www.emilianomoretti.com/claude-para-ventas/ y súbelas en Personalizar > Skills.

Si tu organización tiene un catálogo de plugins, también se puede publicar ahí.

En Claude Code se instala en dos pasos:

```
/plugin marketplace add morettiemilianomartin-dev/claude-sales-skills
/plugin install ventas-starter@claude-sales-skills
```

## Antes de usarlo

- Conecta al menos tu CRM y tu herramienta de notas de reuniones (ver CONNECTORS.md).
- Si ya tienes otras skills que hacen lo mismo (otra de propuestas, por ejemplo), desactiva una de las dos para que no compitan.
- Primera prueba recomendada, porque solo lee: "Prepárame la llamada con [empresa]".

## Cómo trabajan todas las skills

- Te enseñan lo que van a escribir y esperan tu OK. Los correos quedan como borrador.
- Si un dato no está, lo marcan como pendiente. No lo inventan.
- Lo interno (costes, márgenes, notas) no aparece en nada que vea el cliente.
- No guardan datos personales fijos: sirven a cualquiera del equipo.

## Aviso

Úsalo bajo tu responsabilidad y revisa siempre lo que Claude propone antes de aprobarlo. Puedes adaptarlo a tu proceso.

Versión 1.0.1
