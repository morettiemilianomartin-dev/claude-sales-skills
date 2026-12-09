---
name: cargar-en-crm
description: Da de alta contactos, empresas y oportunidades (deals) en el CRM conectado sin crear duplicados y con los campos completos, en el orden correcto - buscar, contacto, empresa, asociación y oportunidad - enseñando antes todo lo que va a escribir. También actualiza registros existentes mostrando el antes y el después. Usar con pedidos como "carga esto en el CRM", "da de alta a X", "crea el deal de X", "sube este lead a HubSpot, Salesforce o Pipedrive", "actualiza la oportunidad de X", o al terminar una reunión o una propuesta con un contacto nuevo.
---

# Cargar en el CRM sin duplicados

Objetivo: que cada alta en el CRM quede bien a la primera. Sin duplicados, asociada a lo que corresponde y con los campos que el equipo necesita para trabajarla.

## 1. Conoce el CRM antes de escribir

La primera vez en la conversación, lee la configuración del CRM conectado:

- Pipelines y etapas disponibles.
- Propiedades obligatorias y las más usadas en contactos, empresas y oportunidades.
- Valores permitidos de los desplegables (origen, sector, tipo de servicio...).
- Quién es el usuario como propietario de registros.

Si hay varios pipelines o la etapa no es obvia, pregunta cuál usar y recuérdalo durante la conversación.

## 2. Busca todo antes de crear nada

- **Empresa:** por dominio y por nombre, con variantes (con y sin forma jurídica, abreviaturas, nombre comercial).
- **Contacto:** por correo y por nombre más empresa.
- **Oportunidades:** abiertas y recientes de esa empresa.

Con lo que encuentres:

- Si ya existe, usa el registro existente. Nunca crees uno paralelo.
- Si existe pero lo lleva otra persona, avisa al usuario y no sigas hasta que confirme.
- Si hay dos registros que parecen el mismo, señálalo como posible duplicado. No los fusiones.

## 3. Orden de creación

1. Contacto.
2. Empresa.
3. Asociación contacto y empresa.
4. Oportunidad, asociada al contacto y a la empresa.
5. Nota o actividad con el contexto: de dónde vino, qué pidió y cuál es el siguiente paso.

## 4. Campos mínimos

- **Contacto:** nombre, apellidos, correo, cargo, empresa, teléfono si lo hay, origen.
- **Empresa:** nombre, dominio, país o ciudad, sector si se sabe.
- **Oportunidad:** nombre con un formato fácil de leer (por ejemplo "Empresa · Servicio · mes y año"), pipeline, etapa, importe, fecha de cierre estimada, propietario, origen y siguiente paso.

Si el usuario no da el importe o la fecha, déjalos vacíos y márcalos como pendientes en el resumen. No pongas una cifra estimada por tu cuenta.

## 5. Enseña antes de escribir

Antes de crear o cambiar nada, muestra una tabla:

| Registro | Acción | Campo | Valor | Fuente |
|---|---|---|---|---|
| Contacto | Crear | Correo | ana@empresa.com | correo del lead |
| Oportunidad | Crear | Etapa | Cualificación | indicado por ti |

Para actualizaciones, muestra el valor actual y el nuevo. Espera un OK explícito. Si el usuario corrige algo, vuelve a enseñar la tabla.

## 6. Escribe y verifica

Crea los registros en el orden del punto 3. Después vuelve a leerlos para comprobar que quedaron bien y comparte los enlaces. Si algo falló, dilo con claridad y no repitas la operación sin comprobar antes si se llegó a crear.

## Reglas

- Nunca borres, fusiones ni cambies el propietario de un registro sin que el usuario lo pida expresamente.
- Nunca inventes importes, fechas ni cargos.
- Un registro por persona y por empresa. Ante la duda, pregunta.
- Si el CRM no está conectado, prepara la tabla para que el usuario la cargue a mano.
- Responde en el idioma del usuario.
