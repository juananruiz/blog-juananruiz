---
title: "10 trucos útiles de OpenCode V2"
description: "Comandos propios, subagentes, Skills, permisos, MCP y otros trucos de OpenCode V2 para sacarle más partido al agente en la terminal."
category: ia
categoryLabel: Inteligencia Artificial
date: 2026-12-20
dateLabel: 20 dic 2026
image: "/img/opencode-escritorio-steampunk.webp"
imageAlt: "Portátil con el logo de OpenCode sobre un escritorio steampunk con lámparas de bombilla, engranajes y libros antiguos (imagen generada por IA)"
tags: ["OpenCode", "IA", "agentes", "terminal"]
featured: true
---

OpenCode es uno de esos programas que se usan durante semanas sin salir del chat. Escribes, el agente responde, toca archivos y ya está. Pero con la versión 2 hay un montón de cosas que se configuran con un par de archivos de texto y que cambian bastante la forma de trabajar.

He ido apuntando las que me parecen más útiles. Están más o menos ordenadas de lo más sencillo a lo que pide un poco más de cuidado.

## 1. Crea comandos propios con `/comando`

Si te ves escribiendo el mismo prompt una y otra vez, conviértelo en un comando. Guarda un archivo como `.opencode/commands/review.md`:

```md
---
description: Revisa código y tests
agent: plan
---

Revisa $ARGUMENTS buscando bugs, regresiones y tests que falten.
```

Luego ejecuta:

```text
/review src/auth.ts
```

También puedes usar `$1`, `$2` para argumentos posicionales.

## 2. Ejecuta auditorías en segundo plano

Hay tareas largas que no necesitas vigilar. Para eso puedes definir un comando que se ejecute en un subagente:

```yaml
---
agent: general
subagent: true
---
Audita $ARGUMENTS y devuelve los hallazgos ordenados por severidad.
```

Así sigues trabajando mientras el subagente analiza el proyecto, y cuando termina te devuelve el resultado.

## 3. Crea agentes especializados

Un agente propio es útil cuando quieres que haga una sola cosa y la haga siempre igual. Por ejemplo, un revisor que solo lee, en `.opencode/agents/reviewer.md`:

```md
---
description: Revisa cambios sin modificar archivos
mode: subagent
---

Revisa los cambios actuales. No edites nada.
Devuelve archivo, línea, severidad y explicación.
```

Después le pides al agente principal: «Usa el subagente reviewer para revisar mis cambios».

## 4. Convierte los workflows repetitivos en Skills

Cuando un procedimiento tiene varios pasos, scripts de apoyo y documentación, un comando se queda corto. Ahí entran las Skills:

```text
.opencode/skills/release/
├── SKILL.md
├── scripts/
└── references/
```

OpenCode la descubre sola cuando su descripción indica que es relevante para lo que estás haciendo. Si prefieres no esperar a que la encuentre, puedes cargarla tú mencionando `@release`.

Si dudas entre comando y Skill, tengo un artículo dedicado: [Comandos vs. Skills en OpenCode V2](/posts/opencode-comandos-vs-skills).

## 5. Conecta documentación externa como referencia

Esto me parece de lo más práctico: le das al agente acceso a la documentación oficial de tu producto para que no tenga que adivinar. En `opencode.jsonc`:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "references": {
    "docs": {
      "path": "../product-docs",
      "description": "Documentación oficial del producto"
    }
  }
}
```

Luego le dices: «Consulta la referencia `docs` para comprobar el comportamiento de autenticación». También puedes referenciar repositorios Git remotos.

## 6. Usa `/undo` para deshacer conversación y cambios a la vez

A veces el agente coge un camino que no era. Antes de pelearte con él para que lo arregle, puedes volver atrás:

```text
/undo
```

OpenCode restaura los archivos que tocó en esa respuesta y te devuelve el prompt al cuadro de texto, para que lo reescribas. Si te arrepientes antes de reenviar, usa:

```text
/redo
```

y se cancela la vuelta atrás.

Ojo, que es una ayuda y no sustituye a Git: no revierte procesos, bases de datos ni comandos externos que se hayan ejecutado.

## 7. Haz que los permisos sean seguros por defecto

Merece la pena dedicarle cinco minutos a esto el primer día. En `opencode.jsonc`:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "permissions": [
    { "action": "shell", "resource": "*", "effect": "ask" },
    { "action": "shell", "resource": "git status *", "effect": "allow" },
    { "action": "shell", "resource": "git diff *", "effect": "allow" },
    { "action": "shell", "resource": "git push *", "effect": "deny" }
  ]
}
```

Las reglas que van después ganan a las anteriores. Con esta configuración el agente puede mirar el estado del repositorio sin preguntarte, te pide permiso para cualquier otro comando y tiene prohibido hacer `git push`.

## 8. Configura MCP desde la CLI

Los servidores MCP se añaden desde la terminal, sin tocar el archivo de configuración a mano:

```bash
opencode mcp add context7 --global \
  --url https://mcp.context7.com/mcp
opencode mcp list
```

Para los que usan OAuth, entra en `/mcps` dentro de OpenCode. Y no guardes claves directamente en la configuración; usa referencias a variables de entorno:

```jsonc
{
  "headers": {
    "API_KEY": "{env:MCP_API_KEY}"
  }
}
```

## 9. Aprovecha la compactación automática en sesiones largas

Cuando una sesión se alarga, el historial acaba llenando el contexto del modelo. V2 lo resume automáticamente al acercarse al límite, y puedes ajustar cuánto conserva sin resumir:

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "compaction": {
    "auto": true,
    "keep": {
      "tokens": 24000
    },
    "buffer": "20%"
  }
}
```

Sube `keep.tokens` si necesitas que recuerde con detalle lo último que habéis hecho. Bájalo si prefieres dejar más sitio para trabajo nuevo.

## 10. Mete la salida del shell en tus comandos

Un comando puede ejecutar algo en la terminal e insertar el resultado en el prompt. Por ejemplo, `.opencode/commands/review-diff.md` puede incluir el diff actual:

```md
Revisa este diff buscando errores y tests ausentes:

!`git diff --stat && git diff`
```

Para revisiones rápidas es comodísimo. **Importante:** los bloques `!` se ejecutan al expandir el comando, fuera del flujo normal de permisos del agente. Úsalo solo con comandos de los que te fíes.

## Un extra: la recarga automática

OpenCode V2 recarga solo los cambios en la configuración, los agentes, los comandos, las Skills y los MCP, así que puedes ir probando sin reiniciar. Si alguna vez necesitas forzar la recarga completa:

```text
/reload
```

Mi consejo es no intentar montarlo todo de golpe. Empieza por los permisos y un par de comandos, y ve añadiendo piezas cuando notes que repites algo.

## Fuentes

- [Configuración](https://opencode.ai/docs/config/)
- [Agentes](https://opencode.ai/docs/agents/)
- [Comandos](https://opencode.ai/docs/commands/)
- [Skills](https://opencode.ai/docs/skills/)
- [Permisos](https://opencode.ai/docs/permissions/)
- [Snapshots](https://opencode.ai/docs/snapshots/)
- [MCP](https://opencode.ai/docs/mcp-servers/)
- [Compactación](https://opencode.ai/docs/compaction/)
