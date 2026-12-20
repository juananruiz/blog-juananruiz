---
title: "Comandos vs. Skills en OpenCode V2"
description: "Cuándo conviene crear un comando y cuándo una Skill en OpenCode V2, con ejemplos de cada uno y una forma de combinarlos."
category: ia
categoryLabel: Inteligencia Artificial
date: 2026-12-20
dateLabel: 20 dic 2026
image: "/img/opencode-escritorio-steampunk.webp"
imageAlt: "Portátil con el logo de OpenCode sobre un escritorio steampunk con lámparas de bombilla, engranajes y libros antiguos (imagen generada por IA)"
tags: ["OpenCode", "IA", "agentes", "Skills"]
featured: true
---

Cuando empiezas a personalizar OpenCode V2 te encuentras enseguida con dos piezas que se parecen bastante: los comandos y las Skills. Las dos son archivos Markdown, las dos guardan instrucciones para el agente y las dos sirven para no repetir lo mismo cada día. La duda de cuál usar en cada caso aparece rápido.

La diferencia, resumida en una frase:

> **Un comando es una acción que tú invocas. Una Skill es un conocimiento o procedimiento reutilizable que el agente puede cargar.**

## La comparación, punto por punto

| Aspecto | Comandos | Skills |
|---|---|---|
| Propósito | Lanzar una tarea concreta | Enseñar al agente cómo realizar un tipo de tarea |
| Invocación | Manual: `/review archivo.ts` | Automática si es relevante o explícita: `@release` |
| Ubicación | `.opencode/commands/*.md` | `.opencode/skills/<id>/SKILL.md` |
| Contenido | Plantilla de prompt | Instrucciones, workflow, scripts y referencias |
| Argumentos | `$ARGUMENTS`, `$1`, `$2` | No están pensadas principalmente como macros de argumentos |
| Puede seleccionar agente/modelo | Sí | No es su función principal |
| Puede ejecutarse en segundo plano | Sí, con `subagent: true` | Puede ser utilizada por un agente o subagente |
| Mejor para | Atajos y tareas frecuentes | Procedimientos complejos y conocimiento especializado |

## Un ejemplo de comando

Archivo:

```text
.opencode/commands/review.md
```

Contenido:

```md
---
description: Revisa un archivo
agent: plan
---

Revisa $ARGUMENTS buscando bugs, regresiones y tests ausentes.
```

Uso:

```text
/review src/auth.ts
```

El comando convierte esa llamada en un prompt concreto y se lo envía al agente. Nada más. Es el equivalente a tener el prompt guardado en una nota y pegarlo, pero sin salir de la terminal.

## Un ejemplo de Skill

Archivo:

```text
.opencode/skills/git-release/SKILL.md
```

Contenido:

```md
---
name: Git Release
description: Prepara releases con changelog y versionado
---

## Workflow

1. Lee las notas de la versión anterior.
2. Revisa los commits desde el último tag.
3. Propón el incremento de versión.
4. Espera aprobación antes de modificar archivos.
5. Actualiza el changelog.
```

Aquí ya no hay una orden puntual, sino un **procedimiento completo**: cómo se hace una release en este proyecto, paso a paso. OpenCode puede mostrársela al agente cuando detecta que la tarea va de eso, o puedes cargarla tú explícitamente:

```text
Usa @git-release para preparar esta versión.
```

Fíjate en el paso 4. Ese tipo de reglas («no toques nada hasta que yo diga») son las que más agradeces tener escritas en una Skill, porque así no dependes de acordarte de pedirlo cada vez.

## Cómo combinarlos

Lo bueno es que no tienes que elegir. Puedes crear un comando corto que active un workflow especializado:

```md
---
description: Prepara un release
---

Usa @git-release para preparar el release de $ARGUMENTS.
```

Después:

```text
/release 2.4.0
```

El comando pone el atajo y la versión; la Skill pone el conocimiento de cómo se hace.

## Regla práctica

- Si quieres escribir **«haz esto ahora»**, crea un **comando**.
- Si quieres enseñar **«así se hace siempre este tipo de tarea»**, crea una **Skill**.
- Si necesitas un botón o alias con argumentos, usa un **comando**.
- Si necesitas instrucciones largas, scripts auxiliares, plantillas o documentación, usa una **Skill**.

Si te sirve una imagen, los comandos se parecen a **macros o scripts de prompts**, y las Skills se parecen más a **manuales operativos especializados**. Yo suelo empezar por un comando y, cuando veo que el prompt crece y se llena de excepciones, lo paso a Skill.

Si quieres más ideas para configurar OpenCode, tienes también [10 trucos útiles de OpenCode V2](/posts/10trucos-opencode2).
